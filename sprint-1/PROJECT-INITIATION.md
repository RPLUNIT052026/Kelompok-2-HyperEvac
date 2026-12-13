# Project Initiation — HyperEvac System

## 1. Project Overview

### Judul Proyek

**HyperEvac System — Sistem Peringatan Dini dan Navigasi Evakuasi Hyper-Lokal**

Proyek ini dikembangkan untuk mata kuliah Rekayasa Perangkat Lunak, Program Studi Informatika, Universitas Samudra.

### Latar Belakang

Informasi peringatan bencana yang berskala luas belum selalu membantu warga menentukan ruas jalan yang aman di lingkungan mereka. Peta evakuasi statis juga tidak dapat menyesuaikan diri ketika kondisi jalan berubah, sementara sensor fisik/IoT memerlukan perangkat dan perawatan di lapangan.

### Identifikasi Masalah

1. Informasi bahaya dapat terlambat atau terlalu umum untuk kebutuhan navigasi sampai tingkat RW dan ruas jalan.
2. Rute evakuasi statis tidak menyesuaikan kondisi jalan yang tertutup atau berbahaya dan dapat memusatkan warga pada satu jalur.
3. Pengumpulan kondisi lapangan melalui sensor fisik/IoT membutuhkan perangkat, biaya, dan pemeliharaan tambahan.
4. Laporan kondisi jalan warga perlu diverifikasi agar informasi yang dipakai untuk keputusan evakuasi lebih dapat dipercaya.

### Tujuan

1. Mengagregasi data bahaya publik BMKG dan USGS serta mempertahankan ketersediaan informasi melalui retry dan cache fallback.
2. Membantu warga melihat bahaya lokal dan memperoleh rute evakuasi dinamis, termasuk alternatif atau panduan evakuasi vertikal ketika rute aman tidak tersedia.
3. Membantu Operator BPBD/Tim SAR memantau kondisi wilayah, meninjau laporan warga, serta mengelola status ruas jalan melalui dashboard.
4. Menyediakan informasi status layanan dan kesegaran data agar batasan maupun sumber informasi dapat diketahui pengguna.

## 2. Team Roles

| Nama | NPM | Peran | Tanggung jawab |
|---|---:|---|---|
| Raihan Noor | `240504148` | Project Manager & System Analyst | Koordinasi siklus Spiral, kebutuhan fungsional/nonfungsional, user story, FPA, pemodelan, sinkronisasi kontrak, validasi requirement, dan dokumentasi. |
| Muhammad Najwan Jabir A. | `240504151` | Cloud Backend & API Engineer | PostgreSQL/PostGIS, Redis, FastAPI, aggregator BMKG/USGS, routing, Digital Twin, dan pengujian/keamanan backend. |
| Deby Syahdan | `240504124` | Mobile App Developer | Aplikasi warga Flutter, integrasi API mobile, navigasi/evakuasi vertikal, SOS, antrean offline Hive, dan pengujian mobile. |
| M. Julian Saputra | `240504092` | Frontend Web Developer | Dashboard BPBD React/TypeScript/Leaflet, integrasi API, tampilan peta dan laporan, serta pengujian frontend. |

## 3. Project Timeline dan Pembagian Pekerjaan

| Sprint | Tanggal | Durasi pada dokumen sumber | Fokus dan keluaran | Pembagian pekerjaan berdasarkan peran |
|---|---|---|---|---|
| **Sprint 1 — Analisis, desain awal & prototipe** | **1-30 September 2026** | ~4 minggu (estimasi) | Proposal dan kebutuhan, user story, FPA, flowchart/activity diagram, spesifikasi API, deployment, wireframe, serta prototipe CLI aggregator BMKG. Status: selesai menurut proposal. | **Raihan:** koordinasi, kebutuhan, user story, FPA, dan dokumentasi. **Najwan:** kontrak API/deployment dan prototipe aggregator. **Deby:** alur serta rancangan UI mobile. **Julian:** rancangan UI dashboard web. Pembagian UI mengikuti peran pengembangan dan artefak wireframe; PIC historis per dokumen tidak tercatat. |
| **Sprint 2 — Pemodelan lanjutan & sinkronisasi** | **2-24 Oktober 2026** | ~4 minggu (estimasi) | Context/use-case/class/data/sequence/state diagrams, model data PostGIS, dan sinkronisasi kontrak. Status: selesai menurut proposal. | **Raihan:** koordinasi kebutuhan dan konsistensi artefak. **Najwan:** model data/API dan rancangan backend. **Deby:** alur/use case aplikasi warga. **Julian:** alur/use case dashboard operator. Pembagian ini mengikuti peran tim; PIC historis tiap diagram tidak tercatat. |
| **Sprint 3 — Implementasi full-stack** | **3-30 November 2026** | ~5 minggu (estimasi) | Database PostGIS, Docker Compose, backend FastAPI, aggregator dan routing; endpoint SOS/Admin, Digital Twin, dashboard web, aplikasi mobile, pengujian offline, dan skrip Locust. Status: selesai dan tervalidasi lokal menurut README. | **Raihan:** koordinasi, validasi requirement, dan sinkronisasi dokumentasi. **Najwan:** database, Redis, backend, aggregator, routing, Digital Twin, serta tes backend. **Deby:** aplikasi mobile, navigasi, SOS/offline queue, dan tes mobile. **Julian:** dashboard BPBD, peta, antrean laporan, dan tes frontend. |
| **Sprint 4 — Pengujian, validasi & penyempurnaan** | **1-5 Desember 2026** | ~1 minggu (estimasi) | Pengujian sistem, validasi integrasi, perbaikan bug, dokumentasi hasil, dan persiapan demonstrasi. Status: selesai menurut README dan laporan Sprint 4. | **Raihan:** koordinasi, validasi, dokumentasi, dan demo. **Najwan:** pengujian/perbaikan backend, aggregator, routing, Digital Twin, dan keamanan. **Deby:** pengujian mobile, SOS offline-sync, dan UX. **Julian:** pengujian dashboard, integrasi web, dan state UI. |
| **Sprint 5 — Kesiapan pilot & validasi lanjutan (usulan)** | **5-14 Desember 2026** | ~2 minggu (estimasi) | Roadmap proposal dan pekerjaan lanjutan pada laporan Sprint 4: menyiapkan integrasi push FCM/APNs nyata; uji integrasi cloud dengan HTTPS, JWT/RBAC, dan backup; menjalankan load test; mengulang skenario yang terblokir karena dependensi lokal; menambah component test frontend; serta merencanakan validasi lapangan bersama BPBD. Semua pekerjaan ini masih rencana, bukan fitur yang sudah selesai atau siap produksi. | **Raihan:** koordinasi, validasi kebutuhan/persetujuan BPBD, rencana pilot, dan dokumentasi hasil. **Najwan:** integrasi backend/cloud, hardening API dan data, uji integrasi serta load test. **Deby:** integrasi dan pengujian notifikasi di mobile, verifikasi SOS/offline-sync pada perangkat. **Julian:** component test dashboard, validasi integrasi web, serta kejelasan status/sumber/kesegaran data. |

## 4. Rujukan

- [Proposal Proyek](../docs/PROPOSAL.md) — latar belakang, tujuan, roadmap, durasi estimasi Sprint 1–3, dan peran tim.
- [README Proyek](../README.md) — ringkasan status sprint dan navigasi artefak.
- [Rencana Proyek](../plan.md) — peran tim serta rencana dan durasi rekomendasi Sprint 4.
- [Rencana Eksekusi Sprint 4](../sprint-4/planning/SPRINT-4-PLAN.md) — pembagian PIC pengujian dan penyempurnaan Sprint 4.
- [UI/UX Wireframe](./UI-UX-WIREFRAME.md) — rancangan antarmuka mobile dan dashboard.
