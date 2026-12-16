# Panduan & Checklist Demonstrasi — HyperEvac System (Sprint 4)

**Tujuan:** Memberikan skenario demonstrasi yang terstruktur, jujur, dan dapat diulang (*repeatable*) untuk presentasi proyek HyperEvac di hadapan dosen penguji.  
**Dokumen Acuan:** [`sprint-4/SPRINT-4-REPORT.md`](../SPRINT-4-REPORT.md), [`sprint-4/bug-reports/BUG-REPORT.md`](../bug-reports/BUG-REPORT.md), [`sprint-3/Setup-Code/seed.sql`](../../sprint-3/Setup-Code/seed.sql)

---

## 1. Prasyarat Lingkungan Demo

Pastikan prasyarat berikut siap sebelum memulai sesi presentasi:
- [ ] **Docker Desktop** dalam keadaan aktif (untuk mode lokal penuh PostgreSQL/PostGIS + Redis), **atau** koneksi internet stabil jika menggunakan mode cloud staging (`https://hyperevac-api.vercel.app/v1` & `https://hyperevac-dashboard.vercel.app/`).
- [ ] **Python 3.11+** dengan dependensi `sprint-3/backend/requirements.txt` terpasang.
- [ ] **Node.js & npm** dengan dependensi `sprint-3/frontend-dashboard/` terpasang (`npm ci`).
- [ ] **Flutter SDK** terpasang dengan emulator Android / perangkat fisik / target web-desktop siap dijalankan.
- [ ] File `.env` lokal disiapkan dari `.env.example` di masing-masing folder (`Setup-Code/`, `backend/`, `frontend-dashboard/`).
- [ ] Token operator dev siap dipakai: `dev-operator-token` (sesuai `OPERATOR_API_TOKEN` di `sprint-3/backend/.env.example`).

---

## 2. Urutan Menyalakan Sistem (Mode Lokal Penuh)

Jalankan layanan **tepat sesuai urutan berikut** menggunakan 4 terminal terpisah:

### Langkah 1 — Database PostgreSQL/PostGIS & Redis
```powershell
cd d:\kelompok-2-rpl\sprint-3\Setup-Code
docker compose up -d
docker compose ps
```
- **Verifikasi:** Container `postgres` (`5432`) dan `redis` (`6379`) berstatus `healthy`. Pada *cold start* pertama, `schema.sql` dan `seed.sql` (termasuk segmen sambungan `0037` RW 05 hasil perbaikan `BUG-05`) otomatis dimuat.

### Langkah 2 — Backend API (FastAPI)
```powershell
cd d:\kelompok-2-rpl\sprint-3\backend
# Aktifkan virtual environment bila ada, lalu jalankan server:
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
- **Verifikasi:** Buka `http://localhost:8000/v1/health` (atau `http://localhost:8000/docs`). Pastikan respons HTTP `200 OK` dengan `komponen.postgres_postgis: "ok"` dan `komponen.redis_cache: "ok"`.

### Langkah 3 — Web Dashboard Operator BPBD (React + Vite)
```powershell
cd d:\kelompok-2-rpl\sprint-3\frontend-dashboard
npm run dev
```
- **Verifikasi:** Buka `http://localhost:5173`. Masukkan Bearer token operator (`dev-operator-token`) pada panel autentikasi. Pastikan peta Kota Langsa (RW 05, RW 06, RW 07), panel Digital Twin, daftar segmen jalan, dan antrean laporan SOS termuat tanpa error.

### Langkah 4 — Mobile App Warga (Flutter)
```powershell
cd d:\kelompok-2-rpl\sprint-3\mobile-app
# Untuk Android Emulator (10.0.2.2 mengarah ke localhost host):
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/v1

# Alternatif (Desktop/Chrome lokal):
# flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8000/v1
```
- **Verifikasi:** Layar `HazardMapScreen` terbuka, menampilkan peta OpenStreetMap wilayah Langsa dan poligon hazard dari `/v1/hazards`.

---

## 3. Skenario Demo Berurutan

### Skenario A — Jalur Evakuasi RW 05 & RW 06 (Routing, Anti-Bottleneck, & Digital Twin)

1. **Rute Normal RW 05 (Gampong Jawa → Lapangan Merdeka):**
   - Koordinat uji: `lat=4.4683, lng=97.9683` (`RW 05`, ID `3f0c6b1e-0000-0000-0000-000000000001`).
   - Panggil pencarian rute dari Mobile App atau Swagger (`GET /v1/routes/evacuation?lat=4.4683&lng=97.9683`).
   - **Poin yang ditunjukkan:**
     - Sistem mengembalikan **3 rute lengkap** menuju Lapangan Merdeka (`4.4708906, 97.9664134`), dengan rute terpendek utama `R-Kota` melalui segmen `0030 → 0031 → 0037` (`393 m`, hasil perbaikan `BUG-05`).
     - Polling periodik Dashboard BPBD memakai `track_load=false` (*read-only*) sehingga angka beban `pengguna_aktif` **tidak naik artifisial** saat dashboard dibiarkan terbuka (hasil perbaikan `BUG-01`). Hanya ketika warga menekan aktivasi navigasi (`track_load=true`), `pengguna_aktif` bertambah `+1`.
2. **Kendali Manual Operator BPBD (Blokir Ruas):**
   - Pada Dashboard BPBD, pilih **RW 05**, lalu blokir manual segmen jalur utama (`b7a6c5d4-0000-0000-0000-000000000030` atau `0031`).
   - Minta rute ulang di RW 05.
   - **Poin yang ditunjukkan:** Segmen yang berstatus `TERTUTUP_MANUAL` langsung disingkirkan dari graf dan sistem otomatis mengalihkan warga ke jalur alternatif (`R-Kota-2` / `R-Kota-3`). Setelah demo selesai, buka kembali blokir (*unblock*) agar state kembali bersih.
3. **Penghindaran Hazard `SIAGA` & Konsistensi Digital Twin RW 06 (Peukan Langsa → Masjid Raya):**
   - Pilih **RW 06** (`3f0c6b1e-0000-0000-0000-000000000002`, koordinat `lat=4.4690, lng=97.9760`) di Dashboard BPBD.
   - **Poin yang ditunjukkan:**
     - Pada panel **Digital Twin**, `tinggi_genangan_cm` terbaca konsisten **`35.0 cm`** dari hazard `seed.sql` `jenis='hujan_lebat'` (`tingkat_bahaya=3.5`, hasil perbaikan `BUG-06`), lengkap dengan timestamp UTC dan keterangan estimasi *software-based*.
     - Jika terdapat hazard `SIAGA`/`AWAS` memotong segmen utama `0041`, `RoutingEngine` otomatis menyaring segmen tersebut dan mengarahkan rute melalui koridor alternatif sisi timur (`0043 → 0044 → 0045`) menuju Masjid Raya Kota Langsa (`4.4697705, 97.9712979`).
4. *(Opsional Singkat)* **Fallback Evakuasi Vertikal (RW 07 — Meurandeh Dayah):**
   - Jika seluruh jalur keluar RW 07 (`0050`, `0052`, `0055`) diblokir, sistem tidak memaksakan rute palsu, melainkan menampilkan layar **Evakuasi Vertikal** (`evakuasi_vertikal: true`, `alert_sar: true`).

---

### Skenario B — Simulasi SOS Offline-to-Online & Verifikasi BPBD

1. **Uji UX Pemilihan Segmen Tanpa Pencarian Rute (`BUG-03`):**
   - Dari kondisi awal Mobile App (tanpa menekan tombol cari rute terlebih dahulu), langsung tekan tombol **Lapor SOS**.
   - **Poin yang ditunjukkan:** `SosReportModal` otomatis memuat daftar segmen jalan terdekat berbasis GPS atau menyediakan daftar *quick-pick* ruas wilayah lokal—warga tidak lagi dipaksa mengetik UUID 36 karakter secara manual.
2. **Simulasi Pengiriman Saat Offline (Hive Local Queue):**
   - Putuskan koneksi jaringan perangkat/emulator (aktifkan *Airplane Mode* / matikan Wi-Fi).
   - Pilih satu ruas jalan (mis. `Jl. Gampong Jawa — jalur utama`), pilih tipe **`tertutup`**, isi deskripsi singkat, lalu tekan **Kirim Laporan**.
   - **Poin yang ditunjukkan:** Aplikasi menampilkan indikator amber **"SOS disimpan. Laporan akan dikirim saat koneksi pulih."** dan penghitung antrean offline bertambah (`1`). Tegaskan bahwa aplikasi **tidak mengklaim** laporan sudah diterima server saat masih offline.
3. **Auto-Sync Saat Koneksi Pulih:**
   - Aktifkan kembali koneksi jaringan perangkat/emulator.
   - **Poin yang ditunjukkan:** `connectivity_plus` otomatis memicu `OfflineQueueService.flush()`, laporan dikirim ke `POST /v1/reports`, dan antrean lokal kembali menjadi `0`. (Jika ada item rusak/error `4xx` di antrean, sistem otomatis membuang item rusak tersebut agar tidak memblokir laporan valid berikutnya — hasil perbaikan `BUG-07`).
4. **Verifikasi di Dashboard BPBD:**
   - Refresh / tunggu polling panel **Antrean Laporan Warga** di Dashboard BPBD (`GET /v1/admin/reports`).
   - Tunjukkan laporan SOS yang baru masuk beserta `skor_kepercayaan`, lalu klik **Terima** atau **Tolak** (`PATCH /v1/admin/reports/{id}`) untuk menunjukkan perubahan status ruas jalan dan pembaruan reputasi perangkat pelapor.

---

### Skenario C — Verifikasi Keamanan & Pengujian Otomatis (Opsional / Sesi Tanya Jawab)

Jika dosen meminta bukti pengujian otomatis atau keamanan:
- **Backend pytest:** `cd sprint-3/backend ; python -m pytest -v` → **`33 passed`**.
- **Frontend lint & build:** `cd sprint-3/frontend-dashboard ; npm run lint ; npm run build` → **`0 errors, 0 warnings`**.
- **Mobile analyze & test:** `cd sprint-3/mobile-app ; flutter analyze ; flutter test` → **`No issues found!`, `8 passed`**.
- **Keamanan Auth:** Akses `GET http://localhost:8000/v1/admin/reports` tanpa header `Authorization` → ditolak **`401 Unauthorized`**.

---

## 4. Hal-Hal yang TIDAK BOLEH Diklaim Saat Demo (Guardrails)

Presenter **wajib mematuhi** batas kejujuran teknis berikut selama presentasi dan sesi tanya jawab:

1. **JANGAN mengklaim Push Notification (FCM/APNs) aktif ke HP warga saat aplikasi tertutup.**  
   Jelaskan jujur bahwa `notification_stub.py` masih berstatus **stub/mock** (hanya mencatat log server) dan `FCM_TOKEN` mobile masih default `'fcm-not-configured'`.
2. **JANGAN mengklaim Digital Twin membaca sensor banjir / perangkat IoT fisik.**  
   Tegaskan bahwa Digital Twin 100% **software-based**; `tinggi_genangan_cm` dihitung dari estimasi curah hujan BMKG + laporan warga terverifikasi, `estimasi_warga_terdampak == perangkat_aktif` (24 jam terakhir), dan input manual `manual_override_cm` belum diekspos ke endpoint API/UI.
3. **JANGAN mengklaim rute evakuasi siap digunakan untuk bencana nyata di lapangan.**  
   Tegaskan bahwa poligon RW dan segmen jalan Kota Langsa di `seed.sql` adalah **geometri ilustratif akademik** yang memerlukan survei lapangan dan otorisasi resmi BPBD sebelum penggunaan operasional.
4. **JANGAN mengklaim 4 skenario `BLOCKED` (UI/Emulator) pada log pengujian Sprint 4 telah lulus sebelum dijalankan di browser/emulator nyata.**  
   Sampaikan secara transparan hasil pengujian tercatat adalah **`30 PASS / 0 FAIL / 4 BLOCKED`** (seluruh uji backend & Docker PostGIS/Redis `PASS`, tersisa 4 skenario runtime browser/emulator yang dibuktikan langsung saat live demo).
5. **JANGAN mengklaim hasil uji beban skala kota.**  
   Jelaskan bahwa `locustfile.py` adalah skrip uji beban dasar dengan data statis `seed.sql` dan belum menjadi bukti SLA produksi.

---

## 5. Rencana Kontingensi (Fallback Saat Presentasi)

- **Jika Docker lokal bermasalah saat presentasi:** Arahkan Dashboard (`https://hyperevac-dashboard.vercel.app/`) dan Mobile APK / Flutter (`--dart-define=API_BASE_URL=https://hyperevac-api.vercel.app/v1`) ke deployment cloud, serta tunjukkan bukti pengujian otomatis lokal (`pytest` 33 passed, `flutter test` 8 passed, `npm run build` sukses) dari terminal.
- **Jika internet ruang kelas terputus:** Jalankan mode lokal penuh (Docker + Backend + Dashboard + Mobile) dan gunakan skenario Skenario B (SOS offline) untuk mendemonstrasikan ketahanan antrean Hive.

---

## 6. Checklist Pra-Demo (Siap Centang)

- [ ] Docker Desktop aktif & `docker compose ps` menunjukkan `postgres` + `redis` `healthy` (atau server staging terverifikasi `200 OK` di `/v1/health`).
- [ ] Backend FastAPI berjalan di port `8000` dan Swagger `/docs` dapat dibuka.
- [ ] Dashboard BPBD berjalan di port `5173` dan berhasil login dengan token operator.
- [ ] Mobile App Flutter berjalan dan menampilkan peta Kota Langsa (RW 05/06/07).
- [ ] Skenario A (RW 05 rute normal 3 koridor, blokir manual, RW 06 Digital Twin `35.0 cm`) berjalan lancar.
- [ ] Skenario B (SOS modal tanpa rute → offline antre Hive → online auto-sync → verifikasi di Dashboard) berjalan lancar.
- [ ] Seluruh *guardrails* larangan klaim palsu (Bagian 4) dipahami seluruh anggota tim presenter.
