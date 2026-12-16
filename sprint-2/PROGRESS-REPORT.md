# Progress Report — Sprint 2 HyperEvac System

**Tahap:** Sprint 2 — Pemodelan Lanjutan, Kontrak Data, & Prototipe Awal  
**Metodologi:** Model Spiral (*Siklus 2*)  
**Repository:** `RPLUNIT052026/kelompok-2-rpl`

---

## 1. Perbandingan Target vs Realisasi Pekerjaan

| Area Pekerjaan | Target Sprint 2 | Realisasi Aktual | Tingkat Penyelesaian | Lokasi Bukti |
|---|---|---|---|---|
| **Pemodelan Sistem (UML)** | 5 diagram lengkap (*Context*, *Use Case*, *Class & DB*, *Sequence*, *State*) | Seluruh 5 diagram selesai dengan notasi Mermaid dan selaras terhadap `FR-01`–`FR-10` | **100%** | [`CONTEXT-DIAGRAM.md`](./CONTEXT-DIAGRAM.md), [`USE-CASE.md`](./USE-CASE.md), [`CLASS-DAN-DATABASE.md`](./CLASS-DAN-DATABASE.md), [`SEQUENCE-DIAGRAM.md`](./SEQUENCE-DIAGRAM.md), [`STATE-DIAGRAM.md`](./STATE-DIAGRAM.md) |
| **Skema Database & Infrastruktur Awal** | Rancangan tabel spasial PostGIS (`SRID 4326`) dan konfigurasi container lokal | DDL 8 tabel (`schema.sql`) + konfigurasi PostgreSQL/PostGIS & Redis (`docker-compose.yml`) tersedia | **100%** | [`sprint-3/Setup-Code/schema.sql`](../sprint-3/Setup-Code/schema.sql), [`sprint-3/Setup-Code/docker-compose.yml`](../sprint-3/Setup-Code/docker-compose.yml) |
| **Prototipe Awal (*Product Release 1*)** | Prototipe parser API BMKG dengan *retry* dan *fallback cache* | `fetch_bmkg.py` selesai dan teruji offline (`10 passed` pada `test_parse.py`) | **100%** | [`fetch_bmkg.py`](../sprint-3/Setup-Code/aggregator/fetch_bmkg.py), [`test_parse.py`](../sprint-3/Setup-Code/aggregator/test_parse.py) |
| **Dokumentasi Sprint 2** | Backlog, Development Doc, Testing Report, Progress Report, dan indeks navigasi | Seluruh artefak dokumentasi Sprint 2 telah dilengkapi dan ditautkan | **100%** | [`README.md`](./README.md) |

---

## 2. Penyelarasan Model Spiral dengan Panduan Pengumpulan Proyek

Tim mengembangkan **HyperEvac System** menggunakan **Model Spiral** (*risk-driven SDLC*), di mana fokus setiap siklus ditujukan untuk memitigasi risiko utama proyek *critical-safety*:
- **Siklus Spiral 1 (Sprint 1):** Eksplorasi kebutuhan (`USER-STORY.md`, `FUNCTION-POINT.md`), spesifikasi kontrak awal (`API-SPEC.md`), rancangan antarmuka (`UI-UX-WIREFRAME.md`), serta prototipe mitigasi risiko API eksternal (`fetch_bmkg.py`).
- **Siklus Spiral 2 (Sprint 2):** Pemodelan arsitektur & perilaku lengkap (5 diagram UML) sekaligus sinkronisasi skema database PostGIS (`schema.sql`) dan verifikasi unit parser BMKG (*Product Release 1*).
- **Penjelasan Lokasi Kode Prototipe:** Secara fisik di repository, folder `sprint-3/Setup-Code/` menghimpun infrastruktur lokal (`docker-compose.yml`, `schema.sql`, `seed.sql`) bersama prototipe `aggregator/fetch_bmkg.py` agar seluruh kode sumber dapat dieksekusi dari satu pohon direktori yang terintegrasi. Secara fungsional dalam alur panduan, artefak di `sprint-3/Setup-Code/` tersebut merupakan **Product Release 1** yang menjadi fondasi pengembangan *full-stack* pada Sprint 3.

---

## 3. Kesiapan Transisi Menuju Sprint 3 (*Core Development & Integration*)

Dengan selesainya seluruh target Sprint 2, prasyarat untuk memulai **Sprint 3** telah terpenuhi:
1. **Backend & Database:** DDL `schema.sql` siap dijalankan di atas PostgreSQL 16 + PostGIS 3.4, dan kontrak 10+ endpoint di `API-SPEC.md` siap diimplementasikan menggunakan FastAPI.
2. **Routing & Digital Twin:** Struktur entitas `RoadSegment`, `EvacuationRoute`, `Hazard`, dan `DigitalTwin` telah terkunci untuk implementasi algoritma jalur terpendek (*k-shortest paths*) dan perhitungan estimasi genangan berbasis perangkat lunak.
3. **Frontend & Mobile:** Kontrak JSON untuk Web Dashboard BPBD (React + Leaflet) dan Mobile App Warga (Flutter + Hive offline queue) telah disepakati, sehingga pengembangan paralel lintas anggota tim dapat langsung berjalan pada Sprint 3A dan 3B.
