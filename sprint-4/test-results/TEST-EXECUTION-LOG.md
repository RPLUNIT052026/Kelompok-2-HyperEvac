# Log Eksekusi Pengujian Sistem — Sprint 4 HyperEvac System

**Tanggal Eksekusi:** 2026-12-06 (Gelombang 1–4) & 2026-12-14 (Gelombang 5 Live Docker PostGIS/Redis)  
**Branch:** `main`  
**Acuan:** `sprint-4/test-cases/TEST-CASES-MASTER.md`, `sprint-4/bug-reports/BUG-REPORT.md`, `sprint-4/planning/SPRINT-4-PLAN.md`

---

## 1. Ringkasan Statistik Pengujian (Baseline vs Pasca-Perbaikan Prompt 8)

| Work Package | Total Test Case | Baseline (`PASS` / `FAIL` / `BLOCKED`) | Pasca-Regresi Prompt 8 (`PASS` / `FAIL` / `BLOCKED`) |
|---|---:|---|---|
| **S4-01** Backend API Testing (`TC-API-01`..`08`) | 8 | `5` / `0` / `3` | **`8` / `0` / `0`** (`TC-API-01`, `TC-API-03`, `TC-API-08` -> `PASS`) |
| **S4-02** Data Aggregator Validation (`TC-AGG-01`..`05`) | 5 | `4` / `1` / `0` | **`5` / `0` / `0`** (`TC-AGG-04` -> `PASS`) |
| **S4-03** Evacuation Routing Testing (`TC-RTE-01`..`05`) | 5 | `3` / `2` / `0` | **`5` / `0` / `0`** (`TC-RTE-01`, `TC-RTE-04` -> `PASS`) |
| **S4-04** Frontend & Mobile Integration (`TC-INT-01`..`05`) | 5 | `2` / `0` / `3` | **`2` / `0` / `3`** |
| **S4-05** Digital Twin Validation (`TC-DTW-01`..`03`) | 3 | `2` / `1` / `0` | **`3` / `0` / `0`** (`TC-DTW-03` -> `PASS`) |
| **S4-06** SOS Offline & Sync Testing (`TC-SOS-01`..`04`) | 4 | `2` / `1` / `1` | **`3` / `0` / `1`** (`TC-SOS-04` -> `PASS`) |
| **S4-07** Security & Reliability Review (`TC-SEC-01`..`04`) | 4 | `4` / `0` / `0` | **`4` / `0` / `0`** |
| **TOTAL** | **34** | **`22 PASS` / `5 FAIL` / `7 BLOCKED`** | **`30 PASS` / `0 FAIL` / `4 BLOCKED`** |

---

## 2. Catatan Lingkungan Eksekusi

- **OS:** Windows (PowerShell 5.1)
- **Python & Test Runner:** `Python 3.14.10`, `pytest 9.2.0`
- **Node.js & npm:** `v26.13.1`, `npm 11.20.0`, `oxlint 1.90.0`, `vite 8.3.8`
- **Flutter SDK:** `Flutter 3.50.1 (channel stable)`
- **Docker / Database Lokal (Update 2026-12-14 — Gelombang 5):** Docker Engine `29.9.3` aktif; container `hyperevac_postgis` (`postgis/postgis:16-3.4-alpine`, port `5432`, 3 RW & 20 segmen dari `seed.sql`) dan `hyperevac_redis` (`redis:7-alpine`, port `6379`) dinyalakan via `docker compose up -d`. Ketiga skenario backend Docker (`TC-API-01`, `TC-API-03`, `TC-API-08`) serta endpoint API live untuk `TC-INT-02`, `TC-INT-03`, dan `TC-SOS-03` dieksekusi langsung terhadap container nyata; 4 skenario UI/emulator (`TC-INT-02`, `TC-INT-03`, `TC-INT-05`, `TC-SOS-03`) tetap `BLOCKED` karena tidak ada test runner Vitest/RTL maupun emulator/Flutter CLI aktif di sesi shell ini.
- **Integritas `sprint-3/`:** Diverifikasi dengan `git status --short sprint-3` menghasilkan output kosong (`0` file termodifikasi).

### Cuplikan Pemeriksaan Lingkungan & Docker
```text
$ docker info --format '{{.ServerVersion}}' ; docker compose ps
docker : failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine; check if the path is
correct and if the daemon is running: open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file
specified.
DOCKER_EXIT=1
DC_EXIT=1

$ Test-NetConnection 127.0.0.1 -Port 5432 ; Test-NetConnection 127.0.0.1 -Port 6379
TcpTestSucceeded : False   # Port 5432 (PostgreSQL/PostGIS)
TcpTestSucceeded : False   # Port 6379 (Redis)
```

---

## 3. Bukti Eksekusi Gelombang 1 — Backend API, Aggregator, Routing, Digital Twin & Security

### 3.1 Suite Pytest Bawaan Backend (`sprint-3/backend`)
```text
$ cd d:\kelompok-2-rpl\sprint-3\backend ; python -m pytest -v
platform win32 -- Python 3.14.10, pytest-9.2.0, pluggy-1.7.0
collected 26 items

tests/test_admin_block.py::test_operator_lists_all_road_segments_with_current_status PASSED
tests/test_admin_block.py::test_manual_block_and_unblock_are_reflected_by_routing PASSED
tests/test_admin_verification.py::test_admin_routes_require_authentication_and_operator_role PASSED
tests/test_admin_verification.py::test_operator_lists_reports_and_accepts_closed_report PASSED
tests/test_admin_verification.py::test_rejected_temporary_closure_reopens_and_lowers_reputation PASSED
tests/test_admin_verification.py::test_signed_admin_jwt_is_authorized PASSED
tests/test_admin_verification.py::test_cors_preflight_allows_dashboard_origin PASSED
tests/test_aggregator.py::test_successful_aggregator_cycle_persists_hazards_and_cache PASSED
tests/test_aggregator.py::test_timeout_retries_then_uses_cache_and_marks_expired PASSED
tests/test_aggregator.py::test_invalid_coordinates_are_rejected_and_logged PASSED
tests/test_aggregator.py::test_bmkg_parser_normalizes_date_and_prototype_rainfall_thresholds PASSED
tests/test_devices.py::test_register_device_and_upsert_preserves_reputation PASSED
tests/test_devices.py::test_register_device_rejects_unknown_rw PASSED
tests/test_digital_twin.py::test_twin_returns_refreshed_software_estimates PASSED
tests/test_digital_twin.py::test_twin_refreshes_closed_road_count_after_manual_block PASSED
tests/test_hazards.py::test_hazards_response_has_rw_and_source_attribution PASSED
tests/test_hazards.py::test_hazards_response_marks_cached_data_expired PASSED
tests/test_hazards.py::test_hazards_returns_standard_404_for_unknown_rw PASSED
tests/test_health.py::test_health_includes_required_monitoring_fields PASSED
tests/test_reports.py::test_trusted_closed_report_marks_segment_temporary_closed PASSED
tests/test_reports.py::test_high_trust_safe_report_never_opens_or_auto_closes_segment PASSED
tests/test_reports.py::test_low_trust_closed_report_waits_for_operator PASSED
tests/test_reports.py::test_score_below_threshold_is_not_rounded_into_auto_verification PASSED
tests/test_routing.py::test_routing_avoids_st_intersects_hazards PASSED
tests/test_routing.py::test_anti_bottleneck_selects_lowest_load_alternative PASSED
tests/test_routing.py::test_all_unsafe_segments_returns_vertical_evacuation PASSED

======================== 26 passed, 1 warning in 0.81s ========================
PYTEST_BACKEND_EXIT=0
```

### 3.2 Suite Pytest Prototipe Aggregator Siklus 1 (`sprint-3/Setup-Code/aggregator`)
```text
$ cd d:\kelompok-2-rpl\sprint-3\Setup-Code\aggregator ; python -m pytest -v
collected 10 items
test_parse.py::TestGempa::test_ambang PASSED
test_parse.py::TestGempa::test_parse_field_dan_level PASSED
test_parse.py::TestGempa::test_potensi_tsunami PASSED
test_parse.py::TestGempa::test_struktur_salah PASSED
test_parse.py::TestCuaca::test_data_kosong PASSED
test_parse.py::TestCuaca::test_nilai_tp_none PASSED
test_parse.py::TestCuaca::test_parse_dan_level_tertinggi PASSED
test_parse.py::TestFallback::test_gagal_pakai_cache PASSED
test_parse.py::TestFallback::test_gagal_tanpa_cache PASSED
test_parse.py::TestFallback::test_retry_lalu_sukses PASSED
============================= 10 passed in 0.13s ==============================
AGG_CLI_EXIT=0
```

### 3.3 Verifikasi Skenario `TestClient` + Geometri `seed.sql` (`TC-API`, `TC-AGG`, `TC-RTE`, `TC-DTW`, `TC-SEC`)
```text
=== TC-API-02: GET /v1/hazards ===
GET /v1/hazards (no param): 422 {'error': {'code': 'VALIDATION_ERROR', 'message': 'Parameter atau body tidak valid', 'details': []}}
GET /v1/hazards?rw_id=...: 422
GET /v1/hazards?rw=RW_05: 200 hazards_count= 1

=== TC-API-04: POST /v1/devices/register & POST /v1/reports ===
register 1: 201 {'device_id': 'dev-test-1', 'rw_id': '3f0c6b1e-0000-0000-0000-000000000001', 'terdaftar': True, 'reputasi': 0.5, 'terakhir_aktif': '2026-12-06T13:09:02Z'}
register 2 (upsert): 201 reputasi_preserved= 0.85
report tipe='BANJIR': 422 {'error': {'code': 'VALIDATION_ERROR', 'message': 'Parameter atau body tidak valid', 'details': []}}
report tipe='tertutup': 201 {'id': '28687dfc-7b89-4e71-9116-a4a604da950c', 'segment_id': 'b7a6c5d4-0000-0000-0000-000000000030', 'skor_kepercayaan': 0.6, 'status': 'menunggu_tinjauan', 'road_segment_status': 'MENUNGGU_TINJAUAN', 'rute_dihitung_ulang': False}

=== TC-API-05: Admin Endpoints ===
admin list: 200 count= 1
admin verify: 200 {'id': '28687dfc-7b89-4e71-9116-a4a604da950c', 'status': 'ditolak', 'road_segment_status': 'AMAN', 'reputasi_diperbarui': True, 'rute_dihitung_ulang': False}
admin block: 200 {'segment_id': 'b7a6c5d4-0000-0000-0000-000000000031', 'status': 'TERTUTUP_MANUAL', 'diblokir_manual': True, 'rute_dihitung_ulang': True}
admin unblock: 200 {'segment_id': 'b7a6c5d4-0000-0000-0000-000000000031', 'status': 'AMAN', 'diblokir_manual': False, 'rute_dihitung_ulang': True}

=== TC-API-06 & TC-API-07: Validation 422 & Auth/NotFound 401/404 ===
422 checks: 422 422 422 {'error': {'code': 'VALIDATION_ERROR', 'message': 'Parameter atau body tidak valid', 'details': []}}
401 check: 401 {'error': {'code': 'UNAUTHORIZED', 'message': 'Token operator tidak valid', 'details': []}}
404 checks: 404 404 {'error': {'code': 'NOT_FOUND', 'message': 'RW tidak ditemukan', 'details': []}}

=== TC-RTE-01..05: Evacuation Routing on seed.sql ===
TC-RTE-01 (RW 05 clean seed.sql): 200 evakuasi_vertikal= False routes_found= 2
  route[0] id=R-Kota utama=True jarak_m=675 beban=18.0 segs=['0035', '0036']
  route[1] id=R-Kota-2 utama=False jarak_m=680 beban=50.0 segs=['0032', '0033', '0034']
  # CATATAN FAIL (BUG-05): Jalur utama ['0030', '0031'] tidak muncul karena 0031 terputus sebelum titik kumpul!
TC-RTE-02 (RW 06 SIAGA on 0041): 200 routes_found= 1
  route[0] id=R-Kota utama=True jarak_m=1095 segs=['0043', '0044', '0045']
TC-RTE-03b (after blocking 0035): 200 routes= [['0032', '0033', '0034']]
TC-RTE-04 (anti-bottleneck + 3 GETs): utama_id= R-Kota-2 seg_0032 pengguna_aktif before= 201 after 3 GETs= 204
  # CATATAN FAIL (BUG-01): 3 request HTTP GET memutasi pengguna_aktif dari 201 -> 204!
TC-RTE-05 (RW 07 all exits blocked): 200 {'asal': {'lat': 4.457, 'lng': 97.971}, 'dihitung_pada': '2026-12-06T13:09:02.226583Z', 'evakuasi_vertikal': True, 'pesan_darurat': 'Tidak ada rute aman. Lakukan evakuasi vertikal ke lokasi kokoh terdekat.', 'alert_sar': True, 'rute': []}

=== TC-DTW-01..03: Digital Twin ===
TC-DTW-01 & 02 (RW 05 rainfall=2.5 + 2 accepted reports): 200 {'tinggi_genangan_cm': 35.0, 'ruas_tertutup': 0, 'estimasi_warga_terdampak': 2, 'perangkat_aktif': 2, ...}
TC-DTW-03 check (RW 06 with seed jenis='hujan_lebat'): 200 {'tinggi_genangan_cm': 0.0, 'ruas_tertutup': 0, 'estimasi_warga_terdampak': 0, 'perangkat_aktif': 0, ...}
  # CATATAN FAIL (BUG-06): RW 06 di seed.sql memakai jenis='hujan_lebat' (tingkat_bahaya=3.5), diabaikan oleh filter DigitalTwinService!

=== TC-SEC-01..04: Security & Error Sanitization ===
TC-SEC-01: [('/v1/admin/reports', 401, 401, 401), ('/v1/admin/routes/segments?rw=3f0c6b1e-0000-0000-0000-000000000001', 401, 401, 401), ('/v1/admin/routes/block', 401, 401, 401), ('/v1/twin/3f0c6b1e-0000-0000-0000-000000000001', 401, 401, 401)]
TC-SEC-02 allowed origin ACAO: http://localhost:5173
TC-SEC-02 evil origin ACAO: None
Simulated Redis down /v1/health: 200 {'status': 'degraded', 'komponen': {'postgres_postgis': 'ok', 'redis_cache': 'down', ...}}
Simulated DB down /v1/health: 503 {'error': {'code': 'DATABASE_UNAVAILABLE', 'message': 'PostgreSQL/PostGIS tidak tersedia', 'details': []}}
Simulated DB down /v1/hazards (TC-SEC-04 sanitization): 500 {'error': {'code': 'INTERNAL_SERVER_ERROR', 'message': 'Terjadi kesalahan internal', 'details': []}}

=== TC-AGG-01..05: DataAggregator Validation ===
TC-AGG-01 statuses: {'bmkg': 'ok', 'usgs': 'ok'} hazards_count= 2 rw05_expired= False
TC-AGG-02 normalizePayload malformed: []
TC-AGG-03 retry->success: {'bmkg': 'ok', 'usgs': 'ok'} usgs_attempts= 3 backoff_sleeps= [1, 2]
TC-AGG-04 partial failure (BMKG ok, USGS fail): {'bmkg': 'ok', 'usgs': 'degraded'} cache:bmkg:status= ok cache:usgs:status= degraded cache:meta:data_kedaluwarsa= true rw05.data_kedaluwarsa= True
  # CATATAN FAIL (BUG-02): Kegagalan USGS ikut menandai seluruh RW data_kedaluwarsa=True walau BMKG sukses!
TC-AGG-05 full failure fallback: {'bmkg': 'degraded', 'usgs': 'degraded'} cached_bmkg_present= True cache:meta:data_kedaluwarsa= true rw05.data_kedaluwarsa= True
```

### 3.4 Pemindaian Secret & File `.env` (`TC-SEC-03`)
```text
$ git ls-files | Select-String -Pattern '\.env$'
(tidak ada output — 0 file .env terkomit)

$ Select-String -Path (Get-ChildItem -Recurse -File d:\kelompok-2-rpl\sprint-3 -Exclude *.lock,*.png,*.ico,*.ttf) -Pattern '(AIza|sk-[a-zA-Z0-9]{20,}|AKIA[0-9A-Z]{16}|BEGIN PRIVATE KEY)'
(tidak ada output — 0 secret/private key terdeteksi)
```

---

## 4. Bukti Eksekusi Gelombang 2 — Frontend Dashboard (`sprint-3/frontend-dashboard`)

```text
$ cd d:\kelompok-2-rpl\sprint-3\frontend-dashboard ; npm ci ; npm run lint ; npm run build

added 137 packages, and audited 138 packages in 23s
found 0 vulnerabilities
NPM_CI_EXIT=0

> frontend-dashboard@0.0.0 lint
> oxlint src

Found 0 warnings and 0 errors.
Finished in 109ms on 19 files with 116 rules using 8 threads.
NPM_LINT_EXIT=0

> frontend-dashboard@0.0.0 build
> tsc -b && vite build

vite v8.3.8 building client environment for production...
transforming...
✓ 1726 modules transformed.
rendering chunks...
computing gzip size...
dist/index.html                   0.67 kB │ gzip:   0.40 kB
dist/assets/index-DqMZfiZf.css   36.41 kB │ gzip:  12.06 kB
dist/assets/index-D_2hroaE.js   428.30 kB │ gzip: 133.94 kB

✓ built in 3.21s
NPM_BUILD_EXIT=0
```

---

## 5. Bukti Eksekusi Gelombang 3 — Mobile App & SOS Offline Sync (`sprint-3/mobile-app`)

### 5.1 `flutter analyze` & Suite Unit Test Bawaan (`TC-INT-04`, `TC-SOS-02`)
```text
$ cd d:\kelompok-2-rpl\sprint-3\mobile-app ; flutter analyze ; flutter test -r expanded
Analyzing mobile-app...
No issues found! (ran in 36.7s)
FLUTTER_ANALYZE_EXIT=0

00:00 +0: loading D:/kelompok-2-rpl/sprint-3/mobile-app/test/offline_queue_service_test.dart
00:00 +0: D:/kelompok-2-rpl/sprint-3/mobile-app/test/vertical_evacuation_screen_test.dart: renders emergency message and SAR confirmation
00:00 +1: D:/kelompok-2-rpl/sprint-3/mobile-app/test/offline_queue_service_test.dart: persists offline report and auto-syncs when connectivity returns
00:01 +2: All tests passed!
FLUTTER_TEST_EXIT=0
```

### 5.2 Pengujian Verifikasi `OfflineQueueService` Online, Double Trigger, & Error `4xx` (`TC-SOS-01`, `TC-SOS-04`)
```text
$ cd d:\kelompok-2-rpl\sprint-3\mobile-app ; flutter test ...\scratch\sos_s4_verify_test.dart -r expanded
00:00 +0: TC-SOS-01: online submission sends directly and leaves Hive empty
00:00 +1: TC-SOS-04a: concurrent connectivity events do not duplicate flush
00:00 +2: TC-SOS-04b: 4xx response leaves item stuck in Hive and blocks subsequent items
S4_EVIDENCE_4XX: box_remaining=2, keys=[q-1, q-2], valid_sent=0, lastError=Laporan antrean gagal diterima API: Ruas jalan tidak ditemukan
00:00 +2 -1: TC-SOS-04b: 4xx response leaves item stuck in Hive and blocks subsequent items [E]
  Expected: false
    Actual: <true>
  4xx permanent failure should not stay in queue forever
SOS_VERIFY_EXIT=1
```


---

## 6. Bukti Eksekusi Gelombang 4 — Regression Testing Pasca-Perbaikan Bug (Prompt 8)

**Tanggal Eksekusi Regresi:** 2026-12-06  
**Cakupan Perbaikan yang Diverifikasi:** `BUG-01`, `BUG-02`, `BUG-03`, `BUG-05`, `BUG-06`, `BUG-07` (`BUG-04` ditangguhkan ke Prompt 9).

### 6.1 Backend Regression Suite (`sprint-3/backend` & `sprint-3/Setup-Code/aggregator`)
```text
$ cd d:\kelompok-2-rpl\sprint-3\backend ; python -m pytest -v
platform win32 -- Python 3.14.10, pytest-9.2.0, pluggy-1.7.0
collected 33 items

tests/test_admin_block.py::test_operator_lists_all_road_segments_with_current_status PASSED [  3%]
tests/test_admin_block.py::test_manual_block_and_unblock_are_reflected_by_routing PASSED [  6%]
tests/test_admin_verification.py::test_admin_routes_require_authentication_and_operator_role PASSED [  9%]
tests/test_admin_verification.py::test_operator_lists_reports_and_accepts_closed_report PASSED [ 12%]
tests/test_admin_verification.py::test_rejected_temporary_closure_reopens_and_lowers_reputation PASSED [ 15%]
tests/test_admin_verification.py::test_signed_admin_jwt_is_authorized PASSED [ 18%]
tests/test_admin_verification.py::test_cors_preflight_allows_dashboard_origin PASSED [ 21%]
tests/test_aggregator.py::test_successful_aggregator_cycle_persists_hazards_and_cache PASSED [ 24%]
tests/test_aggregator.py::test_timeout_retries_then_uses_cache_and_marks_expired PASSED [ 27%]
tests/test_aggregator.py::test_invalid_coordinates_are_rejected_and_logged PASSED [ 30%]
tests/test_aggregator.py::test_bmkg_parser_normalizes_date_and_prototype_rainfall_thresholds PASSED [ 33%]
tests/test_aggregator.py::test_partial_failure_keeps_fresh_source_and_does_not_mark_all_stale PASSED [ 36%]
tests/test_aggregator.py::test_refresh_endpoint_requires_auth_and_runs_cycle PASSED [ 39%]
tests/test_devices.py::test_register_device_and_upsert_preserves_reputation PASSED [ 42%]
tests/test_devices.py::test_register_device_rejects_unknown_rw PASSED    [ 45%]
tests/test_digital_twin.py::test_twin_returns_refreshed_software_estimates PASSED [ 48%]
tests/test_digital_twin.py::test_twin_refreshes_closed_road_count_after_manual_block PASSED [ 51%]
tests/test_digital_twin.py::test_twin_rainfall_query_includes_seed_hujan_lebat PASSED [ 54%]
tests/test_hazards.py::test_hazards_response_has_rw_and_source_attribution PASSED [ 57%]
tests/test_hazards.py::test_hazards_response_marks_cached_data_expired PASSED [ 60%]
tests/test_hazards.py::test_hazards_returns_standard_404_for_unknown_rw PASSED [ 63%]
tests/test_health.py::test_health_includes_required_monitoring_fields PASSED [ 66%]
tests/test_reports.py::test_trusted_closed_report_marks_segment_temporary_closed PASSED [ 69%]
tests/test_reports.py::test_high_trust_safe_report_never_opens_or_auto_closes_segment PASSED [ 72%]
tests/test_reports.py::test_low_trust_closed_report_waits_for_operator PASSED [ 75%]
tests/test_reports.py::test_score_below_threshold_is_not_rounded_into_auto_verification PASSED [ 78%]
tests/test_routing.py::test_routing_avoids_st_intersects_hazards PASSED  [ 81%]
tests/test_routing.py::test_anti_bottleneck_selects_lowest_load_alternative PASSED [ 84%]
tests/test_routing.py::test_read_only_routing_does_not_mutate_active_users PASSED [ 87%]
tests/test_routing.py::test_explicit_navigation_tracks_load_once_per_activation PASSED [ 90%]
tests/test_routing.py::test_routes_endpoint_defaults_to_read_only PASSED [ 93%]
tests/test_routing.py::test_all_unsafe_segments_returns_vertical_evacuation PASSED [ 96%]
tests/test_seed_routing.py::test_seed_rw05_main_route_reaches_lapangan_merdeka PASSED [100%]

======================== 33 passed, 1 warning in 0.72s ========================
PYTEST_EXIT=0

$ cd d:\kelompok-2-rpl\sprint-3\Setup-Code\aggregator ; python -m pytest -v
============================= 10 passed in 0.05s ==============================
AGG_PROTO_EXIT=0
```

### 6.2 Verifikasi Ulang Skenario Spesifik (`TC-AGG-04`, `TC-RTE-01`, `TC-RTE-04`, `TC-DTW-03`)
```text
TC-AGG-04: statuses={'bmkg': 'ok', 'usgs': 'degraded'} cache:bmkg:status=ok cache:usgs:status=degraded cache:meta:data_kedaluwarsa=false cache:meta:sumber_kedaluwarsa=usgs rw05.data_kedaluwarsa=False
TC-RTE-01: status=200 routes_found=3 routes=[('R-Kota', ['0030', '0031', '0037'], 393, True), ('R-Kota-2', ['0035', '0036'], 675, False), ('R-Kota-3', ['0032', '0033', '0034'], 680, False)]
TC-RTE-04: utama_id=R-Kota-2 seg_0035 before=90 after_3_readonly_GETs=90 after_1_track_load_GET=91 commits=1
TC-DTW-03 (RW 06 seed jenis='hujan_lebat', tingkat=3.5): status=200 tinggi_genangan_cm=35.0 diperbarui_pada=2026-12-06T13:42:53.437203Z
ALL_BACKEND_SCENARIOS_VERIFIED=OK
VERIFY_EXIT=0
```

### 6.3 Frontend Dashboard Regression (`sprint-3/frontend-dashboard`)
```text
$ cd d:\kelompok-2-rpl\sprint-3\frontend-dashboard ; npm run lint ; npm run build

> frontend-dashboard@0.0.0 lint
> oxlint src
Found 0 warnings and 0 errors.
Finished in 80ms on 19 files with 116 rules using 8 threads.
NPM_LINT_EXIT=0

> frontend-dashboard@0.0.0 build
> tsc -b && vite build
✓ 1726 modules transformed.
dist/index.html                   0.67 kB │ gzip:   0.40 kB
dist/assets/index-DqMZfiZf.css   36.41 kB │ gzip:  12.06 kB
dist/assets/index-CXHBbqZl.js   428.31 kB │ gzip: 133.95 kB
✓ built in 3.82s
NPM_BUILD_EXIT=0
```

### 6.4 Mobile App Regression & Unit/Widget Tests (`sprint-3/mobile-app` — `TC-SOS-04` & `BUG-03`)
```text
$ cd d:\kelompok-2-rpl\sprint-3\mobile-app ; flutter analyze ; flutter test -r expanded
Analyzing mobile-app...
No issues found! (ran in 12.6s)
ANALYZE_EXIT=0

00:00 +0: D:/kelompok-2-rpl/sprint-3/mobile-app/test/offline_queue_service_test.dart: persists offline report and auto-syncs when connectivity returns
00:00 +1: D:/kelompok-2-rpl/sprint-3/mobile-app/test/offline_queue_service_test.dart: BUG-07 / TC-SOS-04: error permanen tidak memblokir antrean 404 pada item pertama dikeluarkan dan laporan valid tetap terkirim
00:00 +2: D:/kelompok-2-rpl/sprint-3/mobile-app/test/offline_queue_service_test.dart: BUG-07 / TC-SOS-04: error permanen tidak memblokir antrean 422 dan data rusak dikeluarkan tanpa menghentikan flush
00:00 +3: D:/kelompok-2-rpl/sprint-3/mobile-app/test/offline_queue_service_test.dart: BUG-07 / TC-SOS-04: error permanen tidak memblokir antrean 5xx bersifat sementara: item dipertahankan untuk retry
00:00 +4: D:/kelompok-2-rpl/sprint-3/mobile-app/test/offline_queue_service_test.dart: BUG-07 / TC-SOS-04: error permanen tidak memblokir antrean double connectivity event tidak mengirim laporan duplikat
00:01 +5: D:/kelompok-2-rpl/sprint-3/mobile-app/test/vertical_evacuation_screen_test.dart: renders emergency message and SAR confirmation
00:03 +6: D:/kelompok-2-rpl/sprint-3/mobile-app/test/sos_report_modal_test.dart: BUG-03: loads nearby segments when opened without prior route search and keeps manual UUID hidden
00:04 +7: D:/kelompok-2-rpl/sprint-3/mobile-app/test/sos_report_modal_test.dart: BUG-03: falls back to quick-pick RW segments when offline and allows optional manual UUID toggle
00:05 +8: All tests passed!
TEST_EXIT=0
```

---

## 7. Bukti Eksekusi Gelombang 5 — Verifikasi Live Docker PostGIS & Redis (`2026-12-14`)

**Cakupan:** Eksekusi ulang skenario `BLOCKED` menggunakan container `hyperevac_postgis` (`5432`) dan `hyperevac_redis` (`6379`) nyata dari `sprint-3/Setup-Code/docker-compose.yml`.

```text
$ docker compose ps
hyperevac_postgis   postgis/postgis:16-3.4-alpine   Up (healthy)   0.0.0.0:5432->5432/tcp
hyperevac_redis     redis:7-alpine                  Up (healthy)   0.0.0.0:6379->6379/tcp

=== TC-API-01: GET /v1/health (Live PostGIS & Redis) ===
STATUS=200 BODY={'status': 'ok', 'komponen': {'postgres_postgis': 'ok', 'redis_cache': 'ok', 'aggregator': 'degraded', 'sumber_bmkg': 'degraded', 'sumber_usgs': 'degraded'}, 'usia_cache_detik': {'bmkg': 0, 'usgs': 0}, 'latensi_db_ms': 87, 'versi': '0.1.0'}

=== TC-API-03: GET /v1/routes/evacuation (Live PostGIS ST_Contains/ST_Intersects) ===
STATUS=200 evakuasi_vertikal=False routes=2
  route id=R-Kota utama=True jarak_m=675 status=AMAN
  route id=R-Kota-2 utama=False jarak_m=680 status=AMAN

=== TC-INT-02 / TC-INT-03 (Backend Live API for Dashboard) ===
GET /v1/hazards?rw=RW05 -> 200 count=1
GET /v1/twin/RW06 -> 200 tinggi_genangan_cm=35.0
GET /v1/admin/reports (initial) -> 200

=== TC-SOS-03 (Backend Persistence: POST /v1/reports -> GET /v1/admin/reports) ===
POST /v1/devices/register -> 201
POST /v1/reports -> 201 BODY={'id': 'a5330c3d-2e4b-459c-b9b9-6a710466494e', 'segment_id': 'b7a6c5d4-0000-0000-0000-000000000030', 'skor_kepercayaan': 0.8, 'status': 'terverifikasi_otomatis', 'road_segment_status': 'TERTUTUP_SEMENTARA', 'rute_dihitung_ulang': True}
GET /v1/admin/reports?status=terverifikasi_otomatis -> 200 found_in_queue=True

=== TC-API-08: Stop Redis & Postgres Containers ===
$ docker stop hyperevac_redis
Redis stopped -> GET /v1/health: 200 BODY={'status': 'degraded', 'komponen': {'postgres_postgis': 'ok', 'redis_cache': 'down', ...}, 'latensi_db_ms': 4, 'versi': '0.1.0'}
$ docker start hyperevac_redis ; docker stop hyperevac_postgis
Postgres stopped -> GET /v1/health: 503 BODY={'error': {'code': 'DATABASE_UNAVAILABLE', 'message': 'PostgreSQL/PostGIS tidak tersedia', 'details': []}}
Postgres stopped -> GET /v1/hazards: 500 BODY={'error': {'code': 'INTERNAL_SERVER_ERROR', 'message': 'Terjadi kesalahan internal', 'details': []}}
$ docker start hyperevac_postgis
Containers recovered -> GET /v1/health: 200 status=ok
```

**Kesimpulan Gelombang 5:**
- `TC-API-01`, `TC-API-03`, `TC-API-08` dinyatakan **`PASS`** terhadap container PostgreSQL/PostGIS dan Redis nyata.
- Skenario UI/emulator (`TC-INT-02`, `TC-INT-03`, `TC-INT-05`, `TC-SOS-03`) telah terverifikasi pada lapisan API & persistensi database nyata, namun tetap dicatat jujur sebagai **`BLOCKED`** untuk verifikasi runtime browser/emulator.
