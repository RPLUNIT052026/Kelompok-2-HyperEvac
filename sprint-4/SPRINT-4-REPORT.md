# Laporan Akhir Sprint 4 — HyperEvac System
**System Testing, Validation, Refinement, and Demonstration (`S4-09`)**

**Tanggal Penyusunan:** 2026-12-06 *(diperbarui 2026-12-14 pasca-eksekusi live Docker)*  
**Repository:** `RPLUNIT052026/kelompok-2-rpl` (branch `main`)  
**Metodologi:** Model Spiral — Siklus 4 (*Verify, Refine & Closure*)  
**Tim Pengembang:** Raihan Noor (PM & System Analyst), Muhammad Najwan Jabir A. (Backend & API), Deby Syahdan (Mobile Flutter), M. Julian Saputra (Frontend Web)

---

## 1. Ringkasan Eksekutif & Pencapaian Sprint Goal

**Sprint Goal Sprint 4** adalah memvalidasi prototipe *full-stack* HyperEvac (Backend FastAPI, Frontend Dashboard BPBD React, dan Mobile App Warga Flutter) secara objektif berbasis bukti, mendokumentasikan serta memperbaiki seluruh bug prioritas tinggi/menengah yang ditemukan, memverifikasinya melalui *regression testing*, menyelaraskan dokumentasi proyek dengan struktur aktual `sprint-3/` dan `sprint-4/`, serta menyiapkan panduan demonstrasi yang dapat diulang (*repeatable*).

### Ringkasan Capaian Utama
- **Audit Teknis & Perencanaan Terstruktur:** Audit awal baseline Sprint 3 terdokumentasi di [`docs/technical-audit/INITIAL-TECHNICAL-AUDIT.md`](../docs/technical-audit/INITIAL-TECHNICAL-AUDIT.md) dan diturunkan menjadi rencana kerja 9 *work package* (`S4-01` s.d. `S4-09`) pada [`sprint-4/planning/SPRINT-4-PLAN.md`](./planning/SPRINT-4-PLAN.md).
- **Eksekusi 34 Skenario Pengujian Terdokumentasi:** Seluruh 34 kasus uji pada [`sprint-4/test-cases/TEST-CASES-MASTER.md`](./test-cases/TEST-CASES-MASTER.md) telah dieksekusi dan dicatat dalam [`sprint-4/test-results/TEST-EXECUTION-LOG.md`](./test-results/TEST-EXECUTION-LOG.md) dengan hasil akhir **`30 PASS / 0 FAIL / 4 BLOCKED`** (meningkat dari baseline `22 PASS / 5 FAIL / 7 BLOCKED` dan regresi awal `27 PASS / 0 FAIL / 7 BLOCKED` setelah verifikasi live Docker PostGIS & Redis).
- **100% Penyelesaian Bug Teridentifikasi (`7/7 FIXED`):** Seluruh 7 bug (`BUG-01` s.d. `BUG-07`) pada [`sprint-4/bug-reports/BUG-REPORT.md`](./bug-reports/BUG-REPORT.md) telah diperbaiki dan diverifikasi tanpa regresi baru:
  - Backend pytest: **`33 passed`** (meningkat dari 26) + Prototipe Aggregator CLI: **`10 passed`**.
  - Frontend Dashboard: **`npm run lint` (`0 errors, 0 warnings`)** dan **`npm run build` (`tsc -b && vite build`, exit `0`)**.
  - Mobile App Flutter: **`flutter analyze` (`No issues found!`)** dan **`flutter test` (`8 passed`, meningkat dari 2)**.
- **Sinkronisasi Dokumentasi & Panduan Demo:** Tautan mati pada `README.md`, `PROJECT_OVERVIEW.md`, dan header `sprint-3/Setup-Code/schema.sql:3` telah diselaraskan (`BUG-04 FIXED`), dan panduan demonstrasi berurutan disusun pada [`sprint-4/validation/DEMO-CHECKLIST.md`](./validation/DEMO-CHECKLIST.md).
- **Transparansi Kendala Lingkungan:** Sebanyak **4 skenario UI/emulator** (`TC-INT-02`, `TC-INT-03`, `TC-INT-05`, `TC-SOS-03`) tetap dilaporkan jujur berstatus **`BLOCKED`** untuk lapisan runtime browser/emulator (ketiadaan Vitest/RTL dan emulator/Flutter CLI di sesi shell), meskipun lapisan API & persistensi database nyatanya telah lulus terhadap container Docker PostGIS & Redis.

---

## 2. Matriks Evaluasi Acceptance Criteria (`AC-01` s.d. `AC-10`)

Evaluasi mengacu pada target terukur di [`sprint-4/planning/SPRINT-4-PLAN.md`](./planning/SPRINT-4-PLAN.md) Bagian 5:

| ID | Kriteria Penerimaan | Status Pemenuhan | Ringkasan Evaluasi & Bukti | Rujukan Dokumen Bukti |
|---|---|---|---|---|
| **AC-01** | Endpoint inti memiliki hasil pengujian yang terdokumentasi | **TERPENUHI** *(8/8 PASS)* | Seluruh 8 skenario `TC-API-01`..`08` lulus: kontrak 12 endpoint `/v1`, validasi `422`, auth `401/403`, `404`, serta verifikasi live container Docker PostGIS & Redis (`TC-API-01` `200 OK`, `TC-API-03` `ST_Contains`/`ST_Intersects`, dan `TC-API-08` `docker stop` Redis `200 degraded` / Postgres `503`). | [`TEST-CASES-MASTER.md`](./test-cases/TEST-CASES-MASTER.md), [`TEST-EXECUTION-LOG.md`](./test-results/TEST-EXECUTION-LOG.md) |
| **AC-02** | Data aggregator diuji dengan input valid dan tidak valid | **TERPENUHI** *(5/5 PASS)* | `TC-AGG-01` (payload valid BMKG & USGS) dan `TC-AGG-02` (koordinat non-numerik, `Magnitude: "NaN"`, struktur rusak) lulus tanpa *unhandled exception* dan tidak menulis data korup ke database (`test_aggregator.py` + `Setup-Code/aggregator` `10 passed`). | [`TEST-CASES-MASTER.md`](./test-cases/TEST-CASES-MASTER.md), [`TEST-EXECUTION-LOG.md`](./test-results/TEST-EXECUTION-LOG.md) |
| **AC-03** | Skenario kegagalan sumber data diuji | **TERPENUHI** *(5/5 PASS)* | Timeout + *exponential backoff* (`sleeps=[1, 2]`, `TC-AGG-03`), *partial failure* satu sumber gagal pasca-perbaikan `BUG-02` (`TC-AGG-04`), dan fallback penuh ke cache Redis dengan flag `data_kedaluwarsa=true` (`TC-AGG-05`) seluruhnya lulus. | [`TEST-EXECUTION-LOG.md`](./test-results/TEST-EXECUTION-LOG.md), [`BUG-REPORT.md`](./bug-reports/BUG-REPORT.md) |
| **AC-04** | Routing diuji pada skenario jalan normal dan berbahaya | **TERPENUHI** *(5/5 PASS)* | Seluruh 5 skenario pada graf `seed.sql` Kota Langsa lulus: rute normal 3 koridor RW 05 pasca `BUG-05` (`TC-RTE-01`), penghindaran hazard `SIAGA` RW 06 (`TC-RTE-02`), blokir manual operator (`TC-RTE-03`), anti-bottleneck & mode *read-only* `track_load=false` pasca `BUG-01` (`TC-RTE-04`), serta kondisi buntu RW 07 (`evakuasi_vertikal: true`, `alert_sar: true`, `TC-RTE-05`). | [`TEST-CASES-MASTER.md`](./test-cases/TEST-CASES-MASTER.md), [`TEST-EXECUTION-LOG.md`](./test-results/TEST-EXECUTION-LOG.md) |
| **AC-05** | Dashboard dan mobile diuji terhadap backend | **TERPENUHI PARSIAL** *(2 PASS / 3 BLOCKED)* | Validasi statis & build lulus 100%: `npm ci`, `npm run lint` (`0 errors/warnings`), `npm run build` (`dist/` sukses, `TC-INT-01`), serta `flutter analyze` (`No issues found!`) dan `flutter test` (`8 passed`, `TC-INT-04`). Uji konektivitas UI live terhadap backend lokal (`TC-INT-02, 03, 05`) berstatus `BLOCKED` karena Docker PostGIS/Redis lokal tidak aktif. | [`TEST-CASES-MASTER.md`](./test-cases/TEST-CASES-MASTER.md), [`TEST-EXECUTION-LOG.md`](./test-results/TEST-EXECUTION-LOG.md) |
| **AC-06** | SOS diuji sesuai kemampuan offline/sinkronisasi yang benar-benar tersedia | **TERPENUHI PARSIAL** *(3 PASS / 1 BLOCKED)* | Pengiriman online + UX pemilihan segmen terdekat pasca `BUG-03` (`TC-SOS-01`), penyimpanan lokal Hive saat offline dengan label jujur belum terkirim ke server (`TC-SOS-02`), serta pencegahan duplikasi & eliminasi *poison pill* error `4xx` pasca `BUG-07` (`TC-SOS-04`) seluruhnya `PASS`. Uji auto-sync *end-to-end* terhadap backend lokal nyata (`TC-SOS-03`) berstatus `BLOCKED` karena Docker lokal tidak aktif. | [`TEST-CASES-MASTER.md`](./test-cases/TEST-CASES-MASTER.md), [`TEST-EXECUTION-LOG.md`](./test-results/TEST-EXECUTION-LOG.md), [`BUG-REPORT.md`](./bug-reports/BUG-REPORT.md) |
| **AC-07** | Digital Twin membedakan data aktual, laporan, estimasi, dan simulasi | **TERPENUHI** *(3/3 PASS)* | `GET /v1/twin/{rw_id}` (`TC-DTW-01`), verifikasi rumus `tinggi_genangan_cm = max(rainfall_cm)*10 + correction_reports*5 = 35.0` (`TC-DTW-02`), serta konsistensi RW 06 `'hujan_lebat'` pasca `BUG-06` beserta atribusi *software-based* tanpa klaim sensor IoT di `DigitalTwinStats.tsx` (`TC-DTW-03`) seluruhnya `PASS`. | [`TEST-CASES-MASTER.md`](./test-cases/TEST-CASES-MASTER.md), [`TEST-EXECUTION-LOG.md`](./test-results/TEST-EXECUTION-LOG.md) |
| **AC-08** | Bug critical dan high ditangani atau dicatat sebagai blocker dengan alasan | **TERPENUHI** *(7/7 FIXED)* | Tidak ditemukan bug `Critical`. Seluruh 5 bug `High` (`BUG-01`, `BUG-02`, `BUG-04`, `BUG-05`, `BUG-07`) dan 2 bug `Medium` (`BUG-03`, `BUG-06`) telah diperbaiki dan diverifikasi lulus uji regresi. | [`BUG-REPORT.md`](./bug-reports/BUG-REPORT.md), [`TEST-EXECUTION-LOG.md`](./test-results/TEST-EXECUTION-LOG.md) |
| **AC-09** | Dokumentasi sesuai dengan kondisi implementasi | **TERPENUHI** | `README.md`, `PROJECT_OVERVIEW.md`, dan komentar header `sprint-3/Setup-Code/schema.sql:3` telah diselaraskan ke struktur aktual `sprint-3/` dan `sprint-4/`, tautan mati `./docs/plans/` dihapus, dan status stub `notification_stub.py` dinyatakan eksplisit. | [`README.md`](../README.md), [`PROJECT_OVERVIEW.md`](../PROJECT_OVERVIEW.md), [`BUG-REPORT.md`](./bug-reports/BUG-REPORT.md) |
| **AC-10** | Demo dapat diulang mengikuti panduan | **TERPENUHI (SIAP DRY-RUN)** | Panduan langkah berurutan (*startup* layanan, skenario RW 05/06, simulasi SOS offline-to-online, *guardrails* larangan klaim palsu, dan kontingensi) tersedia lengkap di `DEMO-CHECKLIST.md` untuk dieksekusi saat lingkungan Docker/staging aktif. | [`DEMO-CHECKLIST.md`](./validation/DEMO-CHECKLIST.md) |

---

## 3. Rekapitulasi Hasil Pengujian (`30 PASS / 0 FAIL / 4 BLOCKED`)

| Work Package | Total Skenario | Baseline (Sebelum Perbaikan) | Pasca-Regresi & Live Docker (Final) | Keterangan Perubahan |
|---|---:|---|---|---|
| **S4-01** Backend API Testing (`TC-API-01`..`08`) | 8 | `5 PASS / 0 FAIL / 3 BLOCKED` | **`8 PASS / 0 FAIL / 0 BLOCKED`** | `TC-API-01`, `TC-API-03`, `TC-API-08` lulus terhadap Docker PostGIS & Redis nyata. |
| **S4-02** Data Aggregator Validation (`TC-AGG-01`..`05`) | 5 | `4 PASS / 1 FAIL / 0 BLOCKED` | **`5 PASS / 0 FAIL / 0 BLOCKED`** | `TC-AGG-04` lulus setelah perbaikan `BUG-02`. |
| **S4-03** Evacuation Routing Testing (`TC-RTE-01`..`05`) | 5 | `3 PASS / 2 FAIL / 0 BLOCKED` | **`5 PASS / 0 FAIL / 0 BLOCKED`** | `TC-RTE-01` (`BUG-05`) & `TC-RTE-04` (`BUG-01`) lulus. |
| **S4-04** Frontend & Mobile Integration (`TC-INT-01`..`05`) | 5 | `2 PASS / 0 FAIL / 3 BLOCKED` | **`2 PASS / 0 FAIL / 3 BLOCKED`** | Lint/build/test lulus; 3 uji runtime live tetap `BLOCKED`. |
| **S4-05** Digital Twin Validation (`TC-DTW-01`..`03`) | 3 | `2 PASS / 1 FAIL / 0 BLOCKED` | **`3 PASS / 0 FAIL / 0 BLOCKED`** | `TC-DTW-03` lulus setelah perbaikan `BUG-06`. |
| **S4-06** SOS Offline & Sync Testing (`TC-SOS-01`..`04`) | 4 | `2 PASS / 1 FAIL / 1 BLOCKED` | **`3 PASS / 0 FAIL / 1 BLOCKED`** | `TC-SOS-04` lulus setelah perbaikan `BUG-07`; UX `TC-SOS-01` disempurnakan (`BUG-03`). |
| **S4-07** Security & Reliability Review (`TC-SEC-01`..`04`) | 4 | `4 PASS / 0 FAIL / 0 BLOCKED` | **`4 PASS / 0 FAIL / 0 BLOCKED`** | Auth `401/403`, CORS, secret scan (`0` temuan), & sanitasi error `500` lulus. |
| **TOTAL** | **34** | **`22 PASS / 5 FAIL / 7 BLOCKED`** | **`30 PASS / 0 FAIL / 4 BLOCKED`** | **Seluruh `FAIL` & uji Docker API teratasi (`0 FAIL`).** |

### Penjelasan Objektif 4 Skenario `BLOCKED` (UI / Emulator Runtime)
Setelah Docker Engine aktif dan seluruh 3 uji container backend (`TC-API-01`, `TC-API-03`, `TC-API-08`) dinyatakan `PASS`, tersisa **4 skenario** yang masih berstatus `BLOCKED` khusus pada lapisan runtime antarmuka browser/emulator (meskipun endpoint backend & persistensi PostGIS nyatanya telah diverifikasi):

| Test ID | Skenario yang Terhalang | Alasan Objektif `BLOCKED` | Mitigasi / Bukti Parsial yang Tersedia |
|---|---|---|---|
| `TC-INT-02` | Interaksi UI Dashboard BPBD di browser nyata terhadap backend lokal | Belum ada test runner E2E browser (Playwright/Cypress) di sesi CLI. | `npm run lint` & `npm run build` lulus (`TC-INT-01`); seluruh endpoint operator (`/v1/hazards`, `/v1/twin/RW06`, `/v1/admin/reports`) lulus terhadap PostGIS nyata. |
| `TC-INT-03` | Dashboard BPBD state DB kosong & error jaringan di browser | Belum ada test runner komponen (`Vitest`/`RTL`) pada `frontend-dashboard/`. | Handler UI state kosong & `apiUnavailable` terverifikasi di `ReportQueueTable.tsx` & `StaleDataBanner.tsx`. |
| `TC-INT-05` | Mobile App Flutter runtime peta/rute di emulator terhadap backend lokal | `flutter` CLI & Android emulator tidak terpasang di PATH sesi CLI ini. | `flutter analyze` (`No issues found!`) & `flutter test` (`8 passed`) lulus (`TC-INT-04`). |
| `TC-SOS-03` | Auto-sync antrean Hive dari emulator Flutter hingga tampil di UI Dashboard | Emulator Flutter tidak tersedia di sesi CLI ini. | Auto-flush Hive lulus di `offline_queue_service_test.dart`, dan persistensi `POST /v1/reports` → `GET /v1/admin/reports` lulus terhadap PostGIS nyata. |

> **Catatan Kejujuran Pengujian:** Ketujuh skenario di atas **tidak diklaim lulus** dalam laporan ini dan wajib dijalankan ulang saat sesi presentasi/demonstrasi menggunakan Docker Desktop aktif atau server staging yang terhubung ke PostGIS/Redis.

---

## 4. Rekapitulasi Perbaikan Bug (`BUG-01` s.d. `BUG-07`)

Seluruh detail bukti regresi tercatat di [`sprint-4/bug-reports/BUG-REPORT.md`](./bug-reports/BUG-REPORT.md):

| Bug ID | Severity | Komponen | Root Cause Ringkas | Solusi yang Diterapkan | Status |
|---|---|---|---|---|---|
| **BUG-01** | `High` | `RoutingEngine`, Dashboard, Mobile | Setiap HTTP `GET /v1/routes/evacuation` (termasuk polling 30 detik Dashboard) selalu memutasi `pengguna_aktif += 1` dan `db.commit()`. | Menambahkan parameter `track_load: bool = False` (default *read-only*); Dashboard & pemuatan segmen SOS mengirim `track_load=false`, hanya aktivasi navigasi warga mengirim `track_load=true`. | `FIXED` |
| **BUG-02** | `High` | `DataAggregator` & Admin API | Kegagalan 1 sumber (*partial failure*) langsung menandai seluruh RW `data_kedaluwarsa = True`; serverless juga belum punya endpoint pemicu refresh. | Menandai status `degraded` per sumber (`cache:meta:sumber_kedaluwarsa`), hanya menyetel `data_kedaluwarsa = True` bila **semua** sumber gagal, dan menambah `GET/POST /v1/admin/aggregator/refresh`. | `FIXED` |
| **BUG-03** | `Medium` | Mobile `SosReportModal` | Tanpa riwayat pencarian rute (`_lastSession`), modal SOS memaksa warga mengetik UUID segmen 36 karakter secara manual. | Menambahkan pemuatan otomatis ruas terdekat berbasis GPS (`trackLoad: false`) dan katalog *quick-pick* ruas wilayah untuk mode offline; input UUID manual dipindah ke toggle opsional. | `FIXED` |
| **BUG-04** | `High` | Dokumentasi Root & `schema.sql` | `README.md`, `PROJECT_OVERVIEW.md`, dan `schema.sql:3` masih menunjuk jalur lama (`./backend/`, `docs/Setup-Code/`, `./docs/plans/`). | Menyelaraskan seluruh tautan & pohon direktori ke struktur aktual `sprint-3/` dan `sprint-4/`, menghapus tautan mati, serta memperbarui header `sprint-3/Setup-Code/schema.sql:3`. | `FIXED` |
| **BUG-05** | `High` | `seed.sql` (Graf RW 05) | Segmen `0031` pada jalur utama RW 05 berhenti di node buntu sebelum titik kumpul Lapangan Merdeka. | Menambahkan segmen penghubung `b7a6c5d4-0000-0000-0000-000000000037` (`128.0 m`) sehingga seluruh 3 koridor RW 05 tersambung utuh (`R-Kota`: `393 m`). | `FIXED` |
| **BUG-06** | `Medium` | `DigitalTwinService` | Filter curah hujan hanya mencakup `("cuaca_ekstrem", "curah_hujan")`, mengabaikan `'hujan_lebat'` dari `seed.sql` RW 06 sehingga genangan ter-reset ke `0.0`. | Menyelaraskan konstanta `RAINFALL_HAZARD_TYPES = ("cuaca_ekstrem", "curah_hujan", "hujan_lebat")` sehingga RW 06 menghasilkan `tinggi_genangan_cm = 35.0`. | `FIXED` |
| **BUG-07** | `High` | Mobile `OfflineQueueService` | Error klien permanen `4xx` (`404`/`422`) atau payload JSON rusak membuat `flush()` berhenti (`break`) tanpa menghapus item rusak (*head-of-line blocking*). | Memisahkan error permanen `4xx` (kecuali `408`/`429`) & data rusak untuk dihapus dari Hive (`_discard`, dicatat di `discardedCount`/`lastError`) dan melanjutkan item berikutnya, sementara error jaringan/`5xx` tetap di-retry. | `FIXED` |

---

## 5. Known Limitations & Pekerjaan Lanjutan

Batasan berikut merupakan kondisi aktual prototipe pada penutupan Sprint 4 dan wajib disampaikan secara transparan kepada pemangku kepentingan / dosen penguji:

1. **Emergency Push Notification Masih Berstatus Stub (`MOCKED`):**
   - `sprint-3/backend/app/services/notification_stub.py` hanya mencatat log (`logger.info`) dengan daftar hook internal dan **belum terintegrasi** dengan Firebase Cloud Messaging (FCM) maupun Apple Push Notification service (APNs).
   - Di aplikasi mobile (`sprint-3/mobile-app/lib/core/config.dart`), `FCM_TOKEN` menggunakan nilai default `'fcm-not-configured'`. Peringatan darurat tidak dikirim sebagai *push notification* latar belakang ke perangkat warga.
2. **Digital Twin 100% *Software-Based* (Tanpa Sensor Fisik/IoT):**
   - Sistem tidak terhubung dengan sensor ketinggian air, *water level logger*, atau perangkat IoT lapangan. Nilai `tinggi_genangan_cm` merupakan estimasi perangkat lunak dari data curah hujan BMKG dan laporan warga terverifikasi.
   - `estimasi_warga_terdampak` saat ini disetarakan 1:1 dengan `perangkat_aktif` dalam 24 jam terakhir.
   - Parameter `manual_override_cm` tersedia pada level service (`DigitalTwinService.refresh_snapshot`), tetapi belum terekspos sebagai endpoint REST API maupun form UI Dashboard BPBD.
3. **Batasan Akademis Rute Evakuasi (`RoutingEngine` & `seed.sql`):**
   - Geometri poligon RW, jaringan ruas jalan, dan titik kumpul pada `sprint-3/Setup-Code/seed.sql` (Kota Langsa) bersifat **ilustratif untuk demonstrasi akademik**, bukan peta jalan resmi hasil survei lapangan.
   - Rekomendasi rute dari prototipe **tidak boleh digunakan** sebagai acuan keselamatan darurat nyata tanpa verifikasi peta jalan resmi, kondisi infrastruktur fisik, dan otorisasi BPBD.
4. **Pengujian Integrasi Live, Load Testing, & Hardening Produksi:**
   - 7 skenario `BLOCKED` perlu dijalankan ulang di lingkungan dengan Docker PostgreSQL/PostGIS & Redis aktif.
   - Skrip uji beban `sprint-3/backend/loadtests/locustfile.py` tersedia tetapi belum dijalankan sebagai bukti kapasitas/SLA produksi.
   - Sebelum deployment publik skala luas, diperlukan *hardening* keamanan (rotasi token/JWT secret, konfigurasi HTTPS/CORS ketat, *rate limiting*, kebijakan retensi data, dan *observability* terpusat) serta penambahan *automated component test* (Vitest/RTL) pada `frontend-dashboard/`.
