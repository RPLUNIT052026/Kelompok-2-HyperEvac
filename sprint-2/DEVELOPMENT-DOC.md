# Development Documentation — Sprint 2 HyperEvac System

**Tahap:** Sprint 2 — Arsitektur Sistem, Pemetaan Skema PostGIS, & Prototipe Awal (*Product Release 1*)  
**Repository:** `RPLUNIT052026/kelompok-2-rpl`

---

## 1. Ringkasan Arsitektur Sistem

HyperEvac dirancang menggunakan arsitektur **3-tier berorientasi layanan (REST API `/v1`)** dengan pendekatan **100% software-based** (mengagregasi data terbuka BMKG dan USGS tanpa ketergantungan sensor fisik/IoT):

1. **Lapisan Klien:**
   - **Mobile App Warga (Flutter):** Menampilkan zona bahaya, titik kumpul, navigasi rute evakuasi, instruksi *Evakuasi Vertikal*, dan pelaporan SOS dengan antrean lokal (*offline queue*).
   - **Web Dashboard BPBD (React + Leaflet):** Pusat komando untuk memantau *Live Digital Twin*, memverifikasi laporan warga, dan memblokir/membuka ruas jalan secara manual.
2. **Lapisan Aplikasi (Python FastAPI):**
   - Menyediakan endpoint REST `/v1` untuk warga, operator BPBD, dan pemantauan layanan (`GET /v1/health`).
   - Menjalankan layanan inti `DataAggregator`, `RoutingEngine`, `DigitalTwinService`, dan *report/verification service*.
3. **Lapisan Data & Cache:**
   - **PostgreSQL + PostGIS (`SRID 4326` / WGS 84):** Penyimpanan persisten data geospasial (poligon RW, poligon bahaya, graf ruas jalan, rute evakuasi, laporan warga, dan snapshot *Digital Twin*).
   - **Redis:** Penyimpanan *fallback cache* data BMKG/USGS beserta penanda metadata kedaluwarsa (`data_kedaluwarsa`).

---

## 2. Pemetaan `CLASS-DAN-DATABASE.md` ke Struktur Tabel PostgreSQL/PostGIS

Model entitas pada [`CLASS-DAN-DATABASE.md`](./CLASS-DAN-DATABASE.md) dipetakan ke dalam definisi DDL aktual pada [`sprint-3/Setup-Code/schema.sql`](../sprint-3/Setup-Code/schema.sql) (menggunakan `CREATE EXTENSION postgis` dan koordinat `WGS 84 / SRID 4326`):

| Entitas di `CLASS-DAN-DATABASE.md` | Tabel di `schema.sql` | Kolom Kunci & Tipe Geospasial | Keterangan Implementasi |
|---|---|---|---|
| `RW` | `rw` | `id (UUID PK)`, `nama_rw`, `batas_wilayah (GEOMETRY(Polygon, 4326))`, `titik_kumpul (GEOMETRY(Point, 4326))`, `data_diperbarui`, `data_kedaluwarsa` | Wilayah administratif pemantauan beserta poligon batas & titik kumpul aman. |
| `Hazard` | `hazard` | `id (UUID PK)`, `rw_id (FK -> rw.id)`, `sumber`, `jenis`, `level_bahaya`, `tingkat_bahaya`, `geometri (GEOMETRY(Polygon, 4326))`, `waktu_data`, `terverifikasi` | Data bahaya hasil agregasi BMKG/USGS dengan indeks spasial `GIST`. |
| `DigitalTwin` | `digital_twin` | `id (UUID PK)`, `rw_id (FK -> rw.id)`, `zona_bahaya (GEOMETRY(Polygon, 4326))`, `tinggi_genangan_cm`, `ruas_tertutup`, `estimasi_warga_terdampak`, `perangkat_aktif`, `diperbarui_pada` | Snapshot kondisi RW berbasis perangkat lunak (estimasi curah hujan & laporan warga). |
| `RoadSegment` | `road_segment` | `segment_id (UUID PK)`, `rw_id (FK -> rw.id)`, `geometri (GEOMETRY(LineString, 4326))`, `panjang_m`, `kecepatan_rata_rata_mps`, `kapasitas_maks`, `pengguna_aktif`, `status`, `diblokir_manual`, `alasan` | Segmen graf jalan untuk kalkulasi rute evakuasi & kontrol *anti-bottleneck*. |
| `EvacuationRoute` | `evacuation_route` | `id (TEXT PK)`, `rw_id (FK -> rw.id)`, `utama`, `jarak_m`, `estimasi_menit`, `beban_persen`, `status`, `geometri (GEOMETRY(LineString, 4326))`, `dihitung_pada` | Rute evakuasi hasil perhitungan *Routing Engine*; berelasi M:N dengan `road_segment` melalui tabel penghubung **`evacuation_route_segment`**. |
| `PerangkatWarga` | `perangkat_warga` | `device_id (TEXT PK)`, `rw_id (FK -> rw.id)`, `fcm_token`, `reputasi`, `terakhir_aktif` | Registrasi perangkat warga dan skor reputasi pelapor (*trust score*). |
| `RoadReport` | `road_report` | `id (UUID PK)`, `segment_id (FK -> road_segment.segment_id)`, `device_id (FK -> perangkat_warga.device_id)`, `tipe`, `lat`, `lng`, `catatan`, `skor_kepercayaan`, `status`, `dibuat_pada`, `diverifikasi_oleh` | Laporan warga (`tertutup` / `aman`) beserta status verifikasi (`menunggu_tinjauan`, `terverifikasi_otomatis`, `diterima`, `ditolak`). |

---

## 3. Kontrak API Awal (`/v1`)

Seluruh interaksi antar-klien dan backend disepakati pada [`sprint-1/API-SPEC.md`](../sprint-1/API-SPEC.md) dan dipetakan pada [`USE-CASE.md`](./USE-CASE.md) serta [`SEQUENCE-DIAGRAM.md`](./SEQUENCE-DIAGRAM.md):

| Kelompok | Endpoint Kontrak Awal | Peran | Fungsi Utama |
|---|---|---|---|
| **Publik / Warga** | `POST /v1/devices/register` | Warga | Registrasi `device_id`, wilayah `rw_id`, dan token push. |
| **Publik / Warga** | `GET /v1/hazards?rw={id}` | Warga, Operator | Mengambil poligon bahaya aktif, level bahaya, titik kumpul, dan flag `data_kedaluwarsa`. |
| **Publik / Warga** | `GET /v1/routes/evacuation?lat={lat}&lng={lng}` | Warga | Menghitung rute evakuasi utama/alternatif atau fallback *Evakuasi Vertikal*. |
| **Publik / Warga** | `POST /v1/reports` | Warga | Mengirim laporan kondisi ruas jalan (`tertutup`/`aman`) dari tombol SOS. |
| **Operator BPBD** | `GET /v1/admin/reports?status=menunggu_tinjauan` | Operator | Mengambil daftar antrean laporan warga untuk diverifikasi. |
| **Operator BPBD** | `PATCH /v1/admin/reports/{id}` | Operator | Menerima atau menolak laporan warga dan memperbarui reputasi pelapor. |
| **Operator BPBD** | `GET /v1/admin/routes/segments?rw={rw_id}` | Operator | Melihat daftar ruas jalan beserta status dan kapasitasnya. |
| **Operator BPBD** | `POST /v1/admin/routes/block` & `DELETE /v1/admin/routes/block/{segment_id}` | Operator | Memblokir atau membuka kembali ruas jalan secara manual dengan alasan. |
| **Operator BPBD** | `GET /v1/twin/{rw_id}` | Operator | Mengambil snapshot *Live Digital Twin* wilayah RW. |
| **Observabilitas** | `GET /v1/health` | Maintainer / Publik | Memeriksa status koneksi PostgreSQL/PostGIS, Redis Cache, dan usia cache BMKG/USGS. |

---

## 4. Keterkaitan dengan Prototipe Awal (*Product Release 1*)

Sebagai bagian dari **Siklus 1–2 Model Spiral** untuk memitigasi risiko ketergantungan API publik eksternal (`R1`), prototipe awal *aggregator* telah dikembangkan dan disimpan di [`sprint-3/Setup-Code/aggregator/fetch_bmkg.py`](../sprint-3/Setup-Code/aggregator/fetch_bmkg.py) (bersama DDL [`schema.sql`](../sprint-3/Setup-Code/schema.sql) dan [`docker-compose.yml`](../sprint-3/Setup-Code/docker-compose.yml)):

- **Endpoint Sumber Eksternal:** Mengambil JSON gempa terbaru dari `https://data.bmkg.go.id/DataMKG/TEWS/autogempa.json` (`BMKG_GEMPA_URL`) dan prakiraan cuaca dari `https://api.bmkg.go.id/publik/prakiraan-cuaca` (`BMKG_CUACA_URL`).
- **Normalisasi & Penilaian Heuristik:**
  - `parse_gempa()` mengekstrak koordinat, magnitudo, kedalaman, dan potensi tsunami, lalu menilai level (`AMAN`, `WASPADA` untuk `M >= 5.0`, `SIAGA` untuk `M >= 6.5` atau berpotensi tsunami) melalui `nilai_gempa()`.
  - `parse_cuaca()` mengekstrak prakiraan cuaca per slot waktu dan menilai `nilai_cuaca()` berdasarkan deskripsi (`hujan sedang`, `hujan lebat`, `hujan petir`) serta curah hujan (`tp` mm).
- **Mitigasi Kegagalan (`fetch_with_fallback()`):**
  - Menerapkan *retry* dengan *exponential backoff* (`retries` dapat dikonfigurasi).
  - Jika seluruh percobaan gagal, sistem membaca file cache JSON lokal dan mengembalikan objek sumber dengan `dari_cache = True` serta `usia_detik` terhitung, sesuai prinsip kontrak `data_kedaluwarsa` pada API Sprint 3.
- **Atribusi Sumber:** Menyertakan konstanta `ATTRIBUTION = "Sumber data: BMKG (Badan Meteorologi, Klimatologi, dan Geofisika)"` pada keluaran prototipe.
