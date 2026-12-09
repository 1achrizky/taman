# Work Items — Backend — Sprint 1 (Project Overview)

- Source ticket: `PRD v1.0` (prd.md)
- Sprint path: `MN1-Project-Overview/Sprints/Sprint_1`
- ID prefix: WI-BE-
- Sumber: `Technical/API_Contract.md`, `Technical/Data_Model.md`
- Status awal semua item: `TODO`

## Summary

| ID | Title | Related API | Status |
|---|---|---|---|
| WI-BE-1 | Create project | `POST /api/v1/projects` | DONE |
| WI-BE-2 | List projects | `GET /api/v1/projects` | DONE |
| WI-BE-3 | Get project detail | `GET /api/v1/projects/:projectId` | DONE |
| WI-BE-4 | Update project | `PUT /api/v1/projects/:projectId` | DONE |
| WI-BE-5 | Delete project | `DELETE /api/v1/projects/:projectId` | DONE |
| WI-BE-6 | Project overview (counter + progress) | `GET /api/v1/projects/:projectId/overview` | DONE |

## Detail

### WI-BE-1 — Create project

- **Status:** DONE
- **Related API:** `POST /api/v1/projects`
- **Depends on:** -
- **Description:** Membuat entitas `Project` (skema awal greenfield: `id`, `name`, `description`, `start_date`, `deadline`, `status`, `created_by`, `created_at`, `updated_at`) beserta handler, validasi field, dan constraint `deadline >= start_date`. Endpoint pertama sehingga migrasi/tabel Project menjadi fondasi item backend lain.
- **Acceptance Criteria:**
  - [x] Request valid mengembalikan `201 Created` dengan `data` berisi `id` (uuid), `name`, `description`, `start_date`, `deadline`, `status`, `created_at`, `updated_at`.
  - [x] `name` wajib, string, maks 120 karakter, tidak kosong; `start_date` dan `deadline` wajib berformat `YYYY-MM-DD`; `description` opsional maks 2000 karakter; `status` opsional default `active`.
  - [x] `deadline < start_date` mengembalikan `400 Bad Request` dengan `error: validation_failed` dan `fields.deadline: must_be_on_or_after_start_date`.
  - [x] Field wajib yang hilang mengembalikan `400 Bad Request` dengan `error: validation_failed` dan entri per-field pada `fields`.
  - [x] Record benar-benar tersimpan dan dapat dibaca ulang oleh `GET /api/v1/projects/:projectId` (WI-BE-3).
  - [x] Nilai `status` yang diizinkan mengikuti keputusan D2 (catatan: enum final TBD — lihat Open decisions).

### WI-BE-2 — List projects

- **Status:** DONE
- **Related API:** `GET /api/v1/projects`
- **Depends on:** WI-BE-1
- **Description:** Mengembalikan daftar proyek dengan pagination (`page` default 1, `page_size` default 20 max 100) dan pencarian nama (`q`). Untuk MVP single-project (D4) endpoint tetap mengembalikan 0..N item.
- **Acceptance Criteria:**
  - [x] Request valid mengembalikan `200 OK` dengan `data` (array) dan `meta: { page, page_size, total }`.
  - [x] Default pagination `page=1`, `page_size=20`; `page_size > 100` dikembalikan `400 Bad Request` atau dibatasi ke 100 (dipilih satu dan diuji).
  - [x] `q` menyaring berdasarkan nama proyek (case-insensitive); item tanpa cocok menghasilkan `data: []` dan `meta.total: 0`.
  - [x] Setiap item pada `data` memuat `id`, `name`, `description`, `start_date`, `deadline`, `status`.
  - [x] Jumlah item pada halaman tidak melebihi `page_size`, dan `meta.total` sama dengan total seluruh proyek yang cocok.

### WI-BE-3 — Get project detail

- **Status:** DONE
- **Related API:** `GET /api/v1/projects/:projectId`
- **Depends on:** WI-BE-1
- **Description:** Mengembalikan identitas satu proyek (dipakai form edit dan halaman Overview).
- **Acceptance Criteria:**
  - [x] `projectId` yang ada mengembalikan `200 OK` dengan `data` berisi `id`, `name`, `description`, `start_date`, `deadline`, `status`, `created_at`, `updated_at`.
  - [x] `projectId` tidak dikenal atau bukan uuid valid mengembalikan `404 Not Found` dengan `error: not_found` dan `message: Project not found`.
  - [x] Nilai yang dikembalikan identik dengan yang tersimpan (round-trip setelah WI-BE-1/WI-BE-4).

### WI-BE-4 — Update project

- **Status:** DONE
- **Related API:** `PUT /api/v1/projects/:projectId`
- **Depends on:** WI-BE-1, WI-BE-3
- **Description:** Mengubah data proyek; perubahan langsung tercermin di respons overview berikutnya. Field rules sama dengan create (`name`, `start_date`, `deadline` wajib; `description`, `status` opsional) plus `deadline >= start_date`.
- **Acceptance Criteria:**
  - [x] Request valid mengembalikan `200 OK` dengan `data` berisi nilai terbaru (termasuk `updated_at` yang berubah).
  - [x] `name` kosong/hilang mengembalikan `400 Bad Request` dengan `fields.name: required`.
  - [x] `deadline < start_date` mengembalikan `400 Bad Request` dengan `fields.deadline: must_be_on_or_after_start_date`.
  - [x] Setelah update, `GET /api/v1/projects/:projectId` dan `GET /api/v1/projects/:projectId/overview` mengembalikan nilai terbaru tanpa cache basi.
  - [x] `projectId` tidak dikenal mengembalikan `404 Not Found`.

### WI-BE-5 — Delete project

- **Status:** DONE
- **Related API:** `DELETE /api/v1/projects/:projectId`
- **Depends on:** WI-BE-1
- **Description:** Menghapus proyek. Perilaku hard/soft delete mengikuti D2; setelah penghapusan proyek tidak lagi muncul di daftar.
- **Acceptance Criteria:**
  - [x] `projectId` yang ada mengembalikan `204 No Content` tanpa body.
  - [x] Setelah penghapusan, `GET /api/v1/projects/:projectId` mengembalikan `404 Not Found` dan `GET /api/v1/projects` tidak lagi memuat item tersebut.
  - [x] `projectId` tidak dikenal mengembalikan `404 Not Found` dengan `error: not_found`.
  - [x] Kebijakan hard vs soft delete (dan dampaknya ke task terkait) mengikuti D2 — dicatat saat implementasi, tidak diputuskan sepihak.

### WI-BE-6 — Project overview (counter + progress)

- **Status:** DONE
- **Related API:** `GET /api/v1/projects/:projectId/overview`
- **Depends on:** WI-BE-1, WI-BE-3, skema entitas Task dari MN2 (kontrak data task harus disepakati lebih dulu — lihat risiko sprint)
- **Description:** Mengembalikan identitas proyek (`data.project`) + ringkasan task teragregasi (`data.summary`): `total_tasks`, `completed_tasks`, `in_progress_tasks`, `todo_tasks`, `overdue_tasks`, `overall_progress`, `project_health`. Counter dihitung dari data task (sumber yang sama dengan MN2/MN4), bukan hardcode. `project_health` dari aturan MN4 dan boleh `null`.
- **Acceptance Criteria:**
  - [x] Proyek ada dan ber-TASK mengembalikan `200 OK` dengan `data.project` (field identitas) dan `data.summary` (7 field wajib di atas).
  - [x] Proyek tanpa task mengembalikan `200 OK` dengan `summary` berisi seluruh counter `0`, `overall_progress: 0`, dan `project_health: null` (empty state).
  - [x] `total_tasks` = jumlah task aktif proyek; `completed_tasks` = status `done`; `in_progress_tasks` = status `in_progress` (default, lihat catatan Data Model); `todo_tasks` = `backlog`/`todo`/`ready` — diverifikasi dengan seed data ber-status.
  - [x] `overdue_tasks` hanya menghitung task belum completed dengan `planned_end_date < today` pada timezone proyek sesuai D3/D5; task completed tidak dihitung.
  - [x] `overall_progress` dihitung dari data task sesuai rumus D1, berada pada rentang 0–100, dan berubah saat data task berubah (tidak di-hardcode). Jika D1 belum diputuskan, item ini tidak dapat di-*close* — catatan blocker.
  - [x] `project_health` mengembalikan `null` (atau nilai MN4 bila sudah tersedia) tanpa memicu error.
  - [x] `projectId` tidak dikenal mengembalikan `404 Not Found`.

## Bukti verifikasi

Dijalankan pada repo `taman-be` (commit `30936a0`):

- `cargo fmt --check` — **OK**
- `cargo clippy --all-targets -- -D warnings` — **OK** (0 warning)
- `cargo test` — **OK**: 8 unit test (validasi DTO) + 1 integration test
  `tests/project_flow.rs` (server in-process + database `taman_test`), 0 gagal
- Smoke test binary berjalan (`cargo run`, hasil curl):
  - `curl localhost:8080/health` → `200` `{"status":"ok"}`
  - `curl -X POST /api/v1/projects -H "Authorization: Bearer $TOKEN" ...` →
    `201` dengan `data` lengkap (id, name, description, start_date, deadline,
    status, created_at, updated_at)
  - `curl /api/v1/projects -H "Authorization: Bearer $TOKEN"` → `200`
    `{"data":[...],"meta":{"page":1,"page_size":20,"total":N}}`
  - request tanpa token → `401` `{"error":"unauthorized",...}`
  - `curl /api/v1/projects/11111111-1111-4111-8111-111111111111/overview`
    (data seed) → `200` summary `total_tasks=6, completed_tasks=2,
    in_progress_tasks=1, todo_tasks=3, overdue_tasks=1,
    overall_progress=45, project_health=null`
  - `deadline < start_date` → `400` `{"error":"validation_failed","fields":{"deadline":"must_be_on_or_after_start_date"}}`
  - proyek tidak dikenal → `404` `{"error":"not_found","message":"Project not found"}`
- Commit: `f6f6e0c` (scaffold), `c93ddae` (lengkapi), `30936a0` (test AC WI-BE-4)

Cakupan bukti per WI:

| WI | Bukti utama |
|---|---|
| WI-BE-1 | test: create `201` + seluruh kasus validasi `400`; smoke create `201` |
| WI-BE-2 | test: meta default `1/20`, `page_size>100` dibatasi ke 100, `q` case-insensitive, tanpa cocok → `data:[]`/`total:0` |
| WI-BE-3 | test: round-trip `200`, bukan-uuid & tidak dikenal → `404 not_found` |
| WI-BE-4 | test: update `200` + `updated_at` berubah, detail/overview terbaru, `400`/`404` |
| WI-BE-5 | test: `204` tanpa body, hilang dari list/detail/overview, cascade task terhapus, delete ulang → `404` |
| WI-BE-6 | test: empty state, counter dari 5 task (termasuk `overdue_tasks=2`, task `done` lewat tidak dihitung), `overall_progress` D1 = 34, `project_health=null` |

Keputusan D1–D4, Q3, Q14, dan Q-MN1-2 yang dibutuhkan item di atas sudah
diputuskan dan dicatat di `README.md` repo `taman-be` (bukan di dokumen sprint).

## Open decisions

Catatan (tidak dijawab di sini — lihat `Sprint_1/README.md`):

- **D1** — rumus `overall_progress` (menghalangi penutupan WI-BE-6).
- **D2** — field & lifecycle `ProjectStatus`, termasuk hard vs soft delete (memengaruhi WI-BE-1, WI-BE-4, WI-BE-5).
- **D3** — definisi task overdue untuk counter (menghalangi AC overdue pada WI-BE-6).
- **D4** — single vs multi-project MVP (memengaruhi ekspektasi WI-BE-2).
- **Q3** — mekanisme auth/otorisasi (semua endpoint; asumsi sementara `Authorization: Bearer <token>`).
- **Q14** — definisi completed task (`done` vs `progress = 100`) untuk `completed_tasks`.
- **Q-MN1-2/D4** — visibilitas Team Member ke proyek/task.
