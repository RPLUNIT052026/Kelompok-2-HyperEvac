# Testing & Design Verification Report — Sprint 2

**Tahap:** Sprint 2 — Verifikasi Desain UML & Uji Unit Prototipe Awal (*Product Release 1*)  
**Repository:** `RPLUNIT052026/kelompok-2-rpl`

---

## 1. Verifikasi & Validasi Artefak Desain (*Traceability Matrix* Sprint 1 ↔ Sprint 2)

Tabel berikut memverifikasi bahwa seluruh kebutuhan fungsional (`FR-01`–`FR-10`) dan *User Story* (`US-01`–`US-10`) dari Sprint 1 telah dimodelkan secara utuh pada diagram UML Sprint 2 dan skema tabel [`schema.sql`](../sprint-3/Setup-Code/schema.sql):

| FR | User Story | Use Case (`USE-CASE.md`) | Entitas / Tabel (`CLASS-DAN-DATABASE.md` & `schema.sql`) | Pemodelan Perilaku (`SEQUENCE-DIAGRAM.md` / `STATE-DIAGRAM.md`) | Status Desain |
|---|---|---|---|---|---|
| **FR-01** | `US-01` | `UC8` (Agregasi Data BMKG & USGS) | `RW`, `Hazard`, `DataAggregator` | Sequence §1 (*Agregasi Data, Peringatan Dini & Peta Bahaya*) | `Verified` |
| **FR-02** | `US-02` | `UC8` (Validasi & Normalisasi) | `Hazard` (`SRID 4326`, `terverifikasi`) | Sequence §1 (`normalizePayload`, penolakan koordinat invalid) | `Verified` |
| **FR-03** | `US-03` | `UC2` (Push Notification Darurat) | `PerangkatWarga` (`perangkat_warga`) | Sequence §1 (pemicu peringatan saat level `>= SIAGA`) | `Verified` |
| **FR-04** | `US-04` | `UC1` (Peta Bahaya & Titik Kumpul) | `RW` (`rw`), `Hazard` (`hazard`) | Sequence §1 (`GET /v1/hazards`) | `Verified` |
| **FR-05** | `US-05` | `UC3` (Navigasi Rute Evakuasi) | `RoadSegment` (`road_segment`), `EvacuationRoute` (`evacuation_route`) | Sequence §2 & State Diagram (`AMAN` → `TERTUTUP_SEMENTARA` / `TERTUTUP_MANUAL`) | `Verified` |
| **FR-06** | `US-07` | `UC4` (Pelaporan Warga / SOS) | `RoadReport` (`road_report`), `PerangkatWarga` | State Diagram (auto-verify `skor_kepercayaan >= 0.75` vs `MENUNGGU_TINJAUAN`) | `Verified` |
| **FR-07** | `US-08` | `UC5` (Verifikasi & Blokir Manual BPBD) | `RoadReport`, `RoadSegment` (`diblokir_manual`) | State Diagram (`TERTUTUP_MANUAL`, `diterima`/`ditolak`) | `Verified` |
| **FR-08** | `US-09` | `UC6` (Live Digital Twin) | `DigitalTwin` (`digital_twin`), `RW` | Context Diagram & Class Diagram (`DigitalTwin` relasi 1..* ke `RW`) | `Verified` |
| **FR-09** | `US-06` | `UC3` (Anti-Bottleneck Routing) | `RoadSegment` (`kapasitas_maks`, `pengguna_aktif`), `RoutingEngine` | Class Diagram (`applyAntiBottleneck()`) & Sequence §2 | `Verified` |
| **FR-10** | `US-10` | `UC7` (Health Check & Monitoring) | Layanan Backend, PostGIS, Redis | Context Diagram (`Tim Maintainer`) & [`API-SPEC.md`](../sprint-1/API-SPEC.md) | `Verified` |

---

## 2. Pengujian Unit Prototipe Data BMKG (`test_parse.py`)

Prototipe awal *Product Release 1* pada [`sprint-3/Setup-Code/aggregator/fetch_bmkg.py`](../sprint-3/Setup-Code/aggregator/fetch_bmkg.py) diuji secara offline (tanpa ketergantungan jaringan internet) menggunakan suite [`sprint-3/Setup-Code/aggregator/test_parse.py`](../sprint-3/Setup-Code/aggregator/test_parse.py).

### Perintah Eksekusi & Hasil Aktual

```powershell
cd sprint-3\Setup-Code
python -m unittest aggregator.test_parse -v
```

**Hasil:** **`Ran 10 tests in 0.023s — OK` (`10 passed / 0 failed`)**

### Rincian Kasus Uji

| Kelas Uji | Nama Test | Skenario yang Diuji | Hasil |
|---|---|---|---|
| `TestGempa` | `test_parse_field_dan_level` | Parsing payload gempa BMKG valid (`Magnitude: 5.3`) dan penetapan level `WASPADA` | `PASS` |
| `TestGempa` | `test_struktur_salah` | Payload JSON tidak sesuai struktur `Infogempa.gempa` memicu `ValueError` | `PASS` |
| `TestGempa` | `test_ambang` | Evaluasi ambang magnitudo `4.0` (`AMAN`) vs `6.8` (`SIAGA`) | `PASS` |
| `TestGempa` | `test_potensi_tsunami` | Kehadiran string `"Berpotensi tsunami"` pada `M = 5.0` otomatis menaikkan level ke `SIAGA` | `PASS` |
| `TestCuaca` | `test_parse_dan_level_tertinggi` | Parsing 3 slot prakiraan cuaca dan penentuan `level_tertinggi = SIAGA` | `PASS` |
| `TestCuaca` | `test_data_kosong` | Payload cuaca dengan array `data: []` memicu `ValueError` | `PASS` |
| `TestCuaca` | `test_nilai_tp_none` | Nilai curah hujan `tp = None` pada kondisi `"Cerah"` ditangani aman (`AMAN`) | `PASS` |
| `TestFallback` | `test_retry_lalu_sukses` | Kegagalan 2 kali berturut-turut (`TimeoutError`) di-retry dan berhasil pada percobaan ke-3 (`dari_cache = False`) | `PASS` |
| `TestFallback` | `test_gagal_pakai_cache` | Semua retry gagal → membaca cache JSON lokal dengan `dari_cache = True` dan `usia_detik > 0` | `PASS` |
| `TestFallback` | `test_gagal_tanpa_cache` | Semua retry gagal dan cache lokal tidak tersedia → memicu `RuntimeError` secara terkendali | `PASS` |

---

## 3. Temuan Awal & Catatan untuk Sprint 3

1. **Sinkronisasi Enum & Penamaan:** Pada tahap prototipe, seluruh logika diuji terisolasi dari database. Pada Sprint 3, tipe enum status ruas (`AMAN`, `MENUNGGU_TINJAUAN`, `TERTUTUP_SEMENTARA`, `TERTUTUP`, `TERTUTUP_MANUAL`) dan status laporan (`menunggu_tinjauan`, `terverifikasi_otomatis`, `diterima`, `ditolak`) wajib diterapkan konsisten di SQLAlchemy model, Pydantic schema, dan PostgreSQL DDL.
2. **Kebutuhan Sumber Gempa Sekunder (USGS):** Prototipe Sprint 2 berfokus pada feed BMKG; integrasi feed GeoJSON USGS sebagai sumber sekunder beserta mekanisme *partial failure* dilanjutkan pada layanan `DataAggregator` di Sprint 3.
3. **Pengujian Database Spasial:** Karena prototipe berjalan tanpa container PostgreSQL/PostGIS aktif, verifikasi kueri spasial (`ST_Contains`, `ST_Intersects`, indeks `GIST`) dijadwalkan pada Sprint 3–4 menggunakan [`docker-compose.yml`](../sprint-3/Setup-Code/docker-compose.yml) dan `seed.sql`.
