# DDBMS E-Commerce — Aplikasi E-Commerce Terdistribusi dengan 3 Shard PostgreSQL

Proyek Tugas mata kuliah **Database Terdistribusi (DDBMS)**. Aplikasi e-commerce berbasis
**Fastify (Node.js)** dengan **3 shard PostgreSQL 16** yang berjalan sebagai container Docker
Compose di satu laptop. Fokus proyek:

- **Fragmentasi & alokasi** data yang terjustifikasi (`customers`, `orders`, `order_items`, `stock`,
  `saga_log`, `idempotency_keys` di-shard; `products` direplikasi penuh di semua shard).
- **Query satu shard** (`GET /customers/:id`), **scatter-gather + merge-sort** (`GET /customers`),
  **agregasi lintas shard** (`GET /stats/customers-by-city`), dan **replicated read** (`GET /products`).
- **Transaksi lintas shard dengan pola Saga** (`POST /checkout`) + kompensasi + idempotency key +
  **recovery worker** untuk crash di tengah Saga.
- **Pengujian kegagalan node** (stop, pause/timeout, partisi jaringan, crash aplikasi) dan analisis
  **CAP/PACELC** per fitur.
- **Benchmark autocannon** `-c 20 -d 15` untuk 1, 2, dan 3 shard aktif.

> Video demo (YouTube): `https://youtu.be/______________` — *isi setelah merekam & mengunggah video*
> (lihat panduan di [`docs/script-video.md`](docs/script-video.md)).

---

## 1. Prasyarat

| Kebutuhan | Versi yang diuji |
|---|---|
| Docker Desktop | 29.8.0, Compose v5.5.1 (nyalakan manual tiap sesi) |
| Node.js | v25.0.0 (minimal v20; butuh `fetch` global) |
| OS | Windows 11 (PowerShell), 8 logical core, RAM 8 GB |

Karena RAM hanya 8 GB, setiap container dibatasi `cpus: 1.0` dan `mem_limit: 512m`
(3 PostgreSQL + 1 aplikasi = 4 container; `shared_buffers=128MB` per Postgres).
Tutup aplikasi berat lain sebelum menjalankan benchmark.

---

## 2. Cara Menjalankan (Quick Start)

```powershell
# 1) Nyalakan Docker Desktop bila belum jalan (tunggu sampai "docker info" merespons)
& "C:\Program Files\Docker\Docker\Docker Desktop.exe"
docker info

# 2) Dari folder proyek: build image & nyalakan 3 shard + aplikasi
docker compose up -d --build

# 3) Pasang dependensi host (seed, benchmark, chart, render tabel/grafik)
npm install

# 4) Isi data deterministik (30.000 customers, 1.000 products, 20.000 orders) ke semua shard
npm run seed

# 5) Cek kesehatan stack
curl.exe -s http://localhost:3000/health
```

Contoh respons `/health`:

```json
{"status":"ok","activeShards":3,"shards":[{"name":"shard1","healthy":true,"latencyMs":1},{"name":"shard2","healthy":true,"latencyMs":1},{"name":"shard3","healthy":true,"latencyMs":1}],"fault":{"mode":"none","triggered":0},"uptimeSec":12}
```

Perintah Docker lain: `npm run down` (stop, data tetap) dan `npm run down:clean` (stop + hapus volume).
Bila container dibuat ulang dari nol, jalankan `docker compose up -d --build` lalu `npm run seed`.

Port yang dipakai: aplikasi `http://localhost:3000`, shard1 `5433`, shard2 `5434`, shard3 `5435`
(user/password/database: `ddbms` / `ddbms` / `ddbms`).

---

## 3. Arsitektur & Fragmentasi Data

```
                Klien / curl / autocannon
                           |
                           v
          +--------------------------------------+
          |  ddbms-app :3000 (Fastify, 1 CPU)    |
          |  routing hash id % N, scatter-gather |
          |  orkestrator Saga, recovery worker   |
          +------+---------------+---------------+ 
                 |               |               |
                 v               v               v
          ddbms-shard1     ddbms-shard2     ddbms-shard3     (postgres:16-alpine)
          :5433            :5434            :5435
          - customers, orders, order_items, saga_log, idempotency_keys : id % N
          - stock, stock_ops                                             : product_id % N
          - products                                                     : replika penuh
```

Skema identik di ketiga shard (`db/init/001_schema.sql`). `ACTIVE_SHARDS` (1|2|3) menentukan
berapa shard aktif; kunci fragmen adalah `id % ACTIVE_SHARDS`. Pada konfigurasi default (3 shard):

| Tabel | Strategi | Kunci penempatan | Penempatan (N=3) | Justifikasi |
|---|---|---|---|---|
| `customers` | Fragmentasi horizontal (hash) | `id % 3` | 10.000 baris/shard | Beban baca user tersebar merata; akses selalu by `customer_id` → satu shard. |
| `products` | **Replikasi penuh** | — | 1.000 baris di **setiap** shard | Master data read-heavy (banyak baca, jarang tulis, kecil). Replika lokal menghilangkan hop jaringan saat checkout dan memberi failover baca. |
| `orders`, `order_items` | Fragmentasi horizontal (hash) | `customer_id % 3` | ±6.670 order/shard | **Co-located** dengan `customers`: riwayat & join order satu customer tetap satu shard (tanpa join lintas shard). |
| `stock`, `stock_ops` | Fragmentasi horizontal (hash) | `product_id % 3` | ±334 produk/shard | Menyebar beban update stok. Kunci shard **sengaja berbeda** dari order sehingga checkout adalah transaksi lintas shard yang sesungguhnya. `stock_ops` (ledger idempoten) ikut shard produk agar decrement + pencatatan terjadi dalam satu transaksi lokal. |
| `saga_log` | Co-located dengan order | `customer_id % 3` | shard customer | Recovery worker per saga cukup membaca shard order; status saga selalu satu shard. |
| `idempotency_keys` | Co-located dengan order | shard customer | shard customer | Klaim idempotency atomik (PK `key`) satu shard dengan pembuatan order. |

Karena 3 shard memiliki skema yang sama, data `stock` tetap terdistribusi by `product_id % 3`
(mis. produk `999` → shard1, `998` → shard3) dan `customer 7` → shard2, `orders`/`saga_log`-nya ikut shard2.
Saat `ACTIVE_SHARDS=1` semua data masuk shard1; saat `2` masuk shard1–2 (shard3 tidak disentuh).

---

## 4. Daftar Endpoint

| Method & Path | Pola | Shard yang disentuh | Keterangan |
|---|---|---|---|
| `GET /ui` | dashboard | — | Dashboard web interaktif **Ledger** (Ringkasan, Pelanggan, Produk, Checkout & Saga, Uji Kegagalan, Benchmark). |
| `GET /health` | lokal + probe | semua shard aktif | Status aplikasi & latensi tiap shard. |
| `GET /customers/:id` | **single-shard** | `id % N` saja | Header `X-Shard`, `X-Query-Type: single-shard`. 503 bila shard mati. |
| `GET /customers/:id/orders` | single-shard | `customer_id % N` | Riwayat order + item (co-located). |
| `GET /customers?limit=&offset=` | **scatter-gather** | semua shard paralel | Tiap shard mengembalikan `limit+offset` baris, digabung, merge-sort by `id`, dipotong. `meta.partial=true` bila ada shard gagal. `limit` 1..100 (default 20). |
| `GET /stats/customers-by-city` | **agregasi lintas shard** | semua shard paralel | `COUNT(*) GROUP BY city` per shard lalu di-SUM di aplikasi. `meta.partial`, `meta.grandTotal`. |
| `GET /products` | **replicated read** | 1 shard (round-robin) | Replika lokal shard1→2→3; bila gagal, failover ke replika sehat (`X-Failover-From`). |
| `POST /checkout` | **transaksi lintas shard (Saga)** | shard customer + shard produk | Body `{customer_id, items:[{product_id, qty}]}`; header opsional `Idempotency-Key`. 201 sukses, 409 stok kurang, 503 shard gagal, 200/201 replay. |
| `GET /sagas/:id` | scatter lookup | semua shard | Status saga (`RUNNING`/`COMMITTED`/`COMPENSATED`), `step`, `attempts`. |
| `GET /admin/sagas?limit=&status=` | scatter-gather | semua shard | Daftar saga terbaru. |
| `GET /admin/fault` | — | — | Lihat mode fault injection. |
| `POST /admin/fault` | — | — | `{mode}`: `none`, `crash_after_order`, `crash_after_first_stock` (satu kali). |

Contoh `curl.exe` (PowerShell):

```powershell
# query satu shard: customer 7 ada di shard2 (7 % 3 = 1)
curl.exe -s -i http://localhost:3000/customers/7

# scatter-gather + merge-sort
curl.exe -s "http://localhost:3000/customers?limit=5"

# agregasi lintas shard
curl.exe -s http://localhost:3000/stats/customers-by-city

# replika produk (perhatikan header X-Shard berganti tiap panggilan)
curl.exe -s -D - -o NUL http://localhost:3000/products

# checkout lintas shard: produk 999 (shard1) + 998 (shard3), customer 7 (shard2)
curl.exe -s -i -X POST http://localhost:3000/checkout `
  -H "content-type: application/json" -H "Idempotency-Key: contoh-1" `
  -d "{\"customer_id\":7,\"items\":[{\"product_id\":999,\"qty\":2},{\"product_id\":998,\"qty\":1}]}"
```

Header penting pada respons: `X-Shard` (shard yang melayani), `X-Query-Type`
(`single-shard`, `scatter-gather`, `scatter-gather-aggregation`, `replicated-read`, `cross-shard-saga`),
`X-Failover-From` (bila replika produk failover), `Idempotency-Replayed: true` (replay).

---

## 5. Transaksi Lintas Shard: Saga, Kompensasi, Recovery

`POST /checkout` diimplementasikan sebagai **Saga orkestrasi** di `src/saga.js`:

1. **Klaim Idempotency-Key** (bila ada) secara atomik: `INSERT ... ON CONFLICT DO NOTHING` ke
   `idempotency_keys` di shard customer (`status_code=0` berarti sedang diproses).
2. **Order PENDING** + `order_items` + `saga_log` (`RUNNING`, `step=order_created`) dalam satu
   transaksi lokal di shard customer.
3. **Reservasi stok** tiap produk di shard `product_id % N` masing-masing. Setiap langkah idempoten
   lewat ledger `stock_ops` (PK `(saga_id, product_id)`, state `RESERVED` → `COMPENSATED`):
   `INSERT stock_ops ... ON CONFLICT DO NOTHING`, baru `UPDATE stock SET qty = qty - $qty WHERE qty >= $qty`
   dalam satu transaksi lokal. Step berubah menjadi `stock_partial` setelah item pertama.
4. **Konfirmasi**: order `CONFIRMED`, saga `COMMITTED` (`step=confirmed`), dan respons idempotency
   difinalisasi.

Kegagalan & pemulihan:

- **Stok kurang (409)** atau **shard mati/timeout** di tengah reservasi → **kompensasi**: order
  `CANCELLED`, lalu `releaseStock` idempoten (`stock_ops` `RESERVED` → `COMPENSATED` + `qty` dikembalikan)
  untuk semua item. Bila shard produk yang mati belum bisa di-restock, saga tetap `RUNNING`
  (`step=compensating`) dan respons berisi `compensation: "pending"`; recovery worker menuntaskannya
  setelah shard hidup (`COMPENSATED`).
- **Aplikasi crash di tengah Saga** (`crash_after_order` / `crash_after_first_stock` → `process.exit(1)`;
  Docker `restart: unless-stopped` menghidupkan ulang container) → **recovery worker** (interval 5 dtk,
  saga dianggap basi setelah 8 dtk, maks 8 percobaan) membaca `saga_log` `RUNNING` di semua shard,
  lalu melanjutkan reservasi yang belum ada di `stock_ops` dan mengonfirmasi order (atau mengompensasi
  bila sudah melewati batas percobaan). Rebuild respons juga memfinalisasi `idempotency_keys` sehingga
  replay klien mendapat hasil akhir yang sama.
- **Retry klien**: `Idempotency-Key` yang sama mengembalikan respons tersimpan dengan header
  `Idempotency-Replayed: true`, tanpa order/stok ganda. Key yang masih diproses → `409 in_progress`.

Timeout & retry (`src/config.js`, `docker-compose.yml`):

| Env | Default | Arti |
|---|---|---|
| `ACTIVE_SHARDS` | `3` | Jumlah shard aktif (1/2/3) — dipakai benchmark. |
| `SHARD_CONNECT_TIMEOUT_MS` | `1000` | Batas waktu membuka koneksi ke shard (fail-fast). |
| `SHARD_QUERY_TIMEOUT_MS` | `1500` | Batas waktu query (node hang → 503, tidak menggantung). |
| `RECOVERY_INTERVAL_MS` | `5000` | Interval scan recovery worker. |
| `RECOVERY_STALE_MS` | `8000` | Umur minimum saga `RUNNING` sebelum diambil alih. |
| `MAX_RECOVERY_ATTEMPTS` | `8` | Setelah itu saga dikompensasi. |

Retry dengan exponential backoff hanya dilakukan untuk **error koneksi** (`withRetry` di `src/shards.js`),
bukan error SQL/logika (mis. stok kurang).

---

## 6. Mengganti Jumlah Shard Aktif (1 / 2 / 3)

`ACTIVE_SHARDS` dibaca container `app` saat start, lalu data perlu di-seed ulang agar konsisten
dengan `id % N`:

```powershell
# contoh: 2 shard aktif
$env:ACTIVE_SHARDS="2"
docker compose up -d --force-recreate app
node scripts/seed.js          # env ACTIVE_SHARDS ikut terbaca di host

# kembalikan ke 3 shard
$env:ACTIVE_SHARDS="3"
docker compose up -d --force-recreate app
node scripts/seed.js
```

Di PowerShell, `$env:ACTIVE_SHARDS` hanya berlaku untuk sesi itu; tutup terminal atau set kembali `3`.
Script `npm run bench` dan `npm run demo:failure` selalu mengatur `ACTIVE_SHARDS=3` untuk dirinya
sendiri dan meninggalkan stack pada konfigurasi 3 shard dengan data ter-seed.

---

## 7. Uji Kegagalan Otomatis (`npm run demo:failure`)

Script `scripts/failure-demo.js` menjalankan 30 pemeriksaan nyata terhadap stack Docker (recreate app
3 shard + seed + fault injection), lalu menulis:

- `docs/failure-transcript.md` — tabel skenario, harapan, hasil observasi, status, detail timing,
  langkah reproduksi manual.
- `bench/results/failure-results.json` — data mentah untuk grafik/laporan.

Skenario yang diuji: baseline; `docker stop shard2` (fail-fast 503 untuk single-shard read, 200 parsial
untuk scatter-gather & agregasi, failover replika `/products`); `docker pause shard2` (timeout ±1,5 dtk);
pemulihan `docker start`; Saga gagal karena shard3 mati + kompensasi + recovery + checkout ulang;
idempotency replay; crash aplikasi di tengah Saga (`crash_after_first_stock`) + restart otomatis +
recovery worker + replay; partisi jaringan (`docker network disconnect/connect` shard1).

Hasil terakhir: **30/30 PASS** (lihat `docs/failure-transcript.md`). Reproduksi manual ada di bagian
akhir transkrip. Catatan: reconnect jaringan manual harus memakai `--alias shard1`
(`docker network connect --alias shard1 ddbms_net ddbms-shard1`) karena alias DNS dari Compose hilang
saat disconnect.

---

## 8. Benchmark Autocannon (1 vs 2 vs 3 Shard)

Pola wajib: `npx autocannon -c 20 -d 15 <url>` pada tiga URL: `/customers/7`, `/customers`, `/products`.

### Otomatis

```powershell
npm run bench      # ±8–9 menit: N=1,2,3 → recreate app, seed ulang, warmup, 3 run × 15 dtk per skenario
npm run charts     # grafik SVG dari bench/results/summary.json
```

Yang dilakukan `scripts/bench.js` untuk setiap N ∈ {1, 2, 3}:

1. `docker compose up -d --force-recreate app` dengan `ACTIVE_SHARDS=N`, tunggu `/health` sehat.
2. `node scripts/seed.js` dengan `ACTIVE_SHARDS=N` (data identik, terdistribusi ke N shard).
3. Warmup 3 detik per skenario, lalu **3 run** (`connections=20`, `duration=15`, `pipelining=1`) per skenario.
4. Ambil **median** dari 3 run untuk `requestsPerSecond`, `latencyAvgMs`, `latencyP50Ms`, `latencyP99Ms`.

Output di `bench/results/`: `summary.json`, `summary.csv`, `summary.md`, `bench-1.json`, `bench-2.json`,
`bench-3.json`, serta grafik `chart-rps.svg`, `chart-avg.svg`, `chart-p99.svg`, dan
`failure-results.json` (dari demo kegagalan).

### Manual (satu perintah, untuk screenshot / verifikasi)

```powershell
npx autocannon -c 20 -d 15 http://localhost:3000/customers/7
npx autocannon -c 20 -d 15 http://localhost:3000/customers
npx autocannon -c 20 -d 15 http://localhost:3000/products
```

<!-- BENCH_RESULTS_START -->
### Hasil (median 3 run)

Dijalankan 17 Desember 2026 pukul 00.36–00.44 WIB (3 run × 15 detik per skenario, 20 koneksi, warmup 3 detik; **0 error / non-2xx / timeout** di semua run).

**Requests per second (median):**

| Skenario | 1 shard | 2 shard | 3 shard |
|---|---:|---:|---:|
| `GET /customers/7` | 2.867,54 | 2.853,80 | 2.935,80 |
| `GET /customers` | 50,94 | 120,47 | 171,54 |
| `GET /products` | 302,27 | 296,47 | 298,67 |

**Latensi rata-rata ms (median):**

| Skenario | 1 shard | 2 shard | 3 shard |
|---|---:|---:|---:|
| `GET /customers/7` | 6,48 | 6,51 | 6,32 |
| `GET /customers` | 389,95 | 165,28 | 116,09 |
| `GET /products` | 65,58 | 67,02 | 66,52 |

**Latensi p99 ms (median):**

| Skenario | 1 shard | 2 shard | 3 shard |
|---|---:|---:|---:|
| `GET /customers/7` | 20 | 20 | 19 |
| `GET /customers` | 761 | 328 | 223 |
| `GET /products` | 120 | 129 | 123 |

Ringkasan singkat:

- `GET /customers` (scatter-gather + `COUNT(*) OVER()` + merge-sort) naik **×3,37** dari 1 ke 3 shard
  (50,94 → 171,54 req/s); latensi rata-rata turun 70% (389,95 → 116,09 ms) dan p99 turun 71%
  (761 → 223 ms) karena setiap shard memindai 10.000 baris alih-alih 30.000 dan ketiganya bekerja paralel.
- `GET /customers/7` dan `GET /products` relatif **datar** (±2–3%) di semua konfigurasi karena dibatasi
  CPU 1 core container aplikasi (Fastify + serialisasi JSON), bukan oleh jumlah shard.
- Grafik: `bench/results/chart-rps.svg`, `chart-avg.svg`, `chart-p99.svg`. Detail per run:
  `bench/results/summary.md`, `summary.csv`, `summary.json`, `bench-{1,2,3}.json`.
- Analisis lengkap ada di `docs/laporan.md` (Tahap 14 — Benchmark).

<!-- BENCH_RESULTS_END -->

**Catatan metodologi (single host):** load generator (autocannon) berjalan di laptop yang sama
dengan 4 container (total 4 core teralokasi dari 8 logical core). Angka ini membandingkan
konfigurasi secara relatif pada mesin yang sama, bukan throughput produksi.

---

## 9. Laporan, Slide, Video, dan Screenshot

| Berkas | Isi |
|---|---|
| `docs/laporan.md` | Laporan praktikum (Bahasa Indonesia, format Markdown) — sumber utama, Tahap 1–15 lengkap dengan 27 gambar. |
| `docs/laporan.docx` | **Versi Word** dari laporan (dibuat dari `docs/laporan.md` dengan `npm run report:docx`): A4, halaman judul, header/footer nomor halaman, tabel dan screenshot tertata. |
| `docs/failure-transcript.md` | Transkrip 30 pemeriksaan kegagalan dari `npm run demo:failure`. |
| `docs/script-video.md` | Script & storyboard video YouTube (9–10 menit) dengan narasi dan perintah demo. |
| `docs/slides-outline.md` | Outline slide presentasi. |
| `bench/results/*` | Data benchmark, grafik SVG, data kegagalan. |
| `docs/screenshots/*.png` | Screenshot untuk laporan (lihat di bawah). |

### Cara membuat screenshot untuk laporan

Screenshot di laporan ini direkam dari **eksekusi nyata** (bukan mockup) dan terdiri dari tiga kelompok:

**1. Screenshot asli Windows Terminal dan Docker Desktop (16 file):**
`01-health`, `01b-docker-desktop`, `02-single-shard`, `03-scatter-gather`, `04-agregasi`,
`05-produk-replika`, `06a-node-stop-single`, `06b-node-stop-partial-failover`, `07-node-pause`,
`08a-saga-kompensasi`, `08b-saga-recovery`, `08c-saga-checkout-ulang`, `09a-crash-recovery`,
`09b-replay-idempoten`, `14-autocannon-cli`, `15-ringkasan-uji-kegagalan`.

- Jendela **Windows Terminal** (PowerShell 5.1) dibersihkan dengan `cls`, lalu perintah `docker compose`,
  `curl.exe`, `psql`, `npx autocannon`, dan `npm run demo:failure` dijalankan langsung seperti pada
  Tahap 3–12 & 14 di laporan; outputnya ditangkap dengan `Win+Shift+S` (mode jendela) atau
  `Graphics.CopyFromScreen` terhadap kotak jendela, dipangkas tepinya, lalu disimpan ke
  `docs/screenshots/NN-nama.png` tanpa mengedit isi output.
- **Docker Desktop** (menu Containers, filter `ddbms`, group `ddbms-ecommerce` diperluas) untuk
  `01b-docker-desktop.png`.
- Di PowerShell 5.1, body JSON untuk `curl.exe` dikirim lewat stdin:
  `$body = '{"customer_id":7,...}'; $body | curl.exe ... --data-binary "@-"` (bentuk `-d "{\"key\":...}"`
  tidak diteruskan dengan benar oleh PowerShell 5.1).

**2. Tangkapan layar halaman web `/ui` (6 file):**
`16-web-overview`, `17-web-customers`, `18-web-products`, `19-web-saga`, `20-web-fault`, `21-web-bench`.

```powershell
docker compose up -d       # aplikasi di http://localhost:3000
npm run ss:ui              # 6 tampilan utama -> docs/screenshots/16..21-web-*.png
```

- `scripts/capture-ss-ui.js` membuka `http://localhost:3000/ui` dengan Edge/Chrome sistem
  (`playwright-core`) pada viewport 1440×900, menunggu data termuat, lalu menangkap tiap tampilan.
- URL alternatif bisa lewat `UI_URL` bila port berbeda.

**3. Diagram, tabel, dan grafik hasil render data (5 file):**
`00-arsitektur` (diagram), `10-benchmark-tabel`, `11-benchmark-rps`, `12-benchmark-avg`,
`13-benchmark-p99` (tabel & grafik benchmark).

```powershell
# hanya untuk diagram/tabel/grafik (butuh `npm run bench` dan `npm run charts` sudah dijalankan)
npm run ss:bench          # render HTML tabel benchmark + 3 grafik -> docs/screenshots-src/10..13-*.html
npm run ss:render         # render docs/screenshots-src/*.html (00, 10..13) -> docs/screenshots/*.png 2x
```

- `scripts/capture-ss-bench.js` membaca `bench/results/summary.json` dan `chart-*.svg` untuk membuat
  halaman `10-benchmark-tabel` s.d. `13-benchmark-p99`.
- `scripts/render-ss.js` memakai `playwright-core` dengan browser sistem Edge/Chrome (**tanpa mengunduh
  Chromium**) untuk PNG full-page `deviceScaleFactor: 2`; sumber HTML-nya `docs/screenshots-src/`
  (`00-arsitektur.html` dan `10..13-*.html`).

Catatan: angka waktu/latensi pada screenshot terminal adalah snapshot saat perekaman manual, sehingga
bisa sedikit berbeda dari tabel benchmark (median 3 run) dan ringkasan uji kegagalan otomatis
(`docs/failure-transcript.md`). Data acuan laporan tetap `bench/results/summary.md` dan
`docs/failure-transcript.md`.

---

## 10. Struktur Proyek

```
.
├── docker-compose.yml        # 3× postgres:16-alpine + app Fastify (limit CPU 1 core, RAM 512 MB)
├── Dockerfile                # node:22-alpine untuk container app
├── db/init/001_schema.sql    # skema identik di tiap shard + index + komentar justifikasi
├── src/
│   ├── config.js             # env: ACTIVE_SHARDS, URL shard, timeout, parameter recovery
│   ├── shards.js             # pool per shard, hash routing, withRetry, isConnError, probeShards
│   ├── ids.js                # generator order id Snowflake-like (BigInt)
│   ├── faults.js             # fault injection in-memory (one-shot crash)
│   ├── products.js           # baca replika produk round-robin + failover (single & batch)
│   ├── saga.js               # inti Saga checkout, reserveStock/releaseStock, recovery worker
│   ├── app.js                # route Fastify
│   └── server.js             # entrypoint (listen + start recovery worker + graceful shutdown)
├── scripts/
│   ├── seed.js               # seed deterministik 30k customers / 1k products / 20k orders
│   ├── bench.js              # benchmark autocannon 1/2/3 shard → bench/results/*
│   ├── charts.js             # grafik SVG (rps, avg, p99)
│   ├── failure-demo.js       # 30 pemeriksaan kegagalan → docs/failure-transcript.md
│   ├── capture-ss-bench.js   # tabel benchmark + grafik → docs/screenshots-src/10..13-*.html
│   ├── capture-ss-ui.js      # 6 tampilan web /ui → docs/screenshots/16..21-web-*.png
│   ├── render-ss.js          # HTML (00, 10..13) → PNG full-page (Edge/Chrome via playwright-core)
│   └── build-docx.js         # docs/laporan.md + screenshot → docs/laporan.docx (Word)
├── bench/results/            # summary.{json,csv,md}, bench-N.json, chart-*.svg, failure-results.json
├── docs/                     # laporan, transkrip kegagalan, script video, outline slide, screenshot
└── package.json              # npm scripts
```

### Ringkasan npm scripts

| Script | Fungsi |
|---|---|
| `npm run up` / `down` / `down:clean` | `docker compose up -d --build` / `down` / `down -v` |
| `npm run seed` | Isi ulang data deterministik sesuai `ACTIVE_SHARDS` (default 3). |
| `npm run demo:failure` | Jalankan 30 pengujian kegagalan + tulis transkrip. |
| `npm run bench` | Benchmark autocannon 1/2/3 shard (3 run, median) → `bench/results/`. |
| `npm run charts` | Buat grafik SVG dari `summary.json`. |
| `npm run report:docx` | Ubah `docs/laporan.md` + screenshot menjadi dokumen Word `docs/laporan.docx`. |
| `npm run ss:bench` | Render HTML tabel benchmark + 3 grafik (`10..13`) → `docs/screenshots-src/`. |
| `npm run ss:render` | Render `docs/screenshots-src/*.html` (00, 10..13) → `docs/screenshots/*.png`. |
| `npm run ss:ui` | Tangkap 6 tampilan halaman `/ui` (aplikasi harus berjalan) → `docs/screenshots/16..21-web-*.png`. |

> Screenshot terminal dan Docker (`01`–`09c`, `14`, `15`) diambil langsung dari jendela Windows Terminal dan Docker Desktop yang asli, screenshot web (`16`–`21`) dari halaman `/ui` yang berjalan, dan diagram/tabel/grafik (`00`, `10`–`13`) dirender dari HTML; lihat bagian 9.

---

## 11. Keterbatasan & Catatan

- **Single host**: semua node dan load generator berada di satu laptop; kegagalan disimulasikan
  dengan perintah Docker (`stop`, `pause`, `network disconnect`) dan fault injection di aplikasi.
  Tidak ada kegagalan mesin fisik/jaringan nyata.
- **Replikasi `products` satu arah**: seed/recreate yang menulis ulang replika; tidak ada protokol
  replikasi multi-master atau konsistensi eventual untuk update produk.
- **Satu instance aplikasi**: orkestrator Saga dan recovery worker tidak di-replikasi; bila aplikasi
  mati, Docker `restart: unless-stopped` menghidupkannya kembali dan recovery berjalan saat startup.
- **Batas RAM 8 GB**: container dibatasi 1 CPU/512 MB; angka benchmark relatif terhadap mesin ini.
- **PowerShell & Docker Compose**: output `docker compose` kadang ditulis ke stderr sehingga
  `2>&1 | Select-Object` bisa memberi `$LASTEXITCODE` 1 walau sukses — verifikasi lewat
  `docker compose ps` atau `GET /health`.

---

## 12. Video Demo

Script narasi lengkap, daftar perintah, dan timing ada di [`docs/script-video.md`](docs/script-video.md).
Urutan singkat: (1) arsitektur & fragmentasi, (2) query satu shard vs scatter-gather vs agregasi vs
replika, (3) Saga sukses + idempotency replay, (4) kegagalan node: stop/pause/partisi, (5) Saga gagal →
kompensasi → recovery; crash aplikasi → recovery worker, (6) benchmark 1 vs 2 vs 3 shard, (7) analisis
CAP/PACELC & kesimpulan.

Link YouTube: `https://youtu.be/______________`
