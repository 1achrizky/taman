# Data Model — Sprint 1 (Project Overview)


## ERD

```mermaid
erDiagram
  PROJECT ||--o{ TASK : has
  PROJECT ||--|| PROJECT_OVERVIEW_SUMMARY : computes
  USER ||--o{ TASK : assigned_to
```
## Entities

### Project
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| name | string | not null, max 120 | Nama proyek |
| description | text | nullable | Deskripsi proyek |
| start_date | date | not null | Tanggal mulai proyek (tanggal lokal proyek, D5/Q9) |
| deadline | date | not null | `deadline >= start_date` |
| status | enum(ProjectStatus) | not null, default `active` | Lifecycle belum final (D2) |
| created_by | uuid | nullable, FK -> User.id | Actor PM; auth/user model TBD (Q3) |
| created_at | timestamptz | not null | |
| updated_at | timestamptz | not null | |

### Task (referensi, dikelola MN2)
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| project_id | uuid | not null, FK -> Project.id | |
| task_number | string | not null, unique per project | Contoh: `TASK-001` (format final D7 MN2) |
| title | string | not null, max 200 | |
| status | enum(TaskStatus) | not null | Lihat Enums |
| progress | integer | not null, default 0, 0..100 | |
| planned_start_date | date | not null | Wajib per PRD |
| planned_end_date | date | not null | Deadline task; `>= planned_start_date` |
| assignee_id | uuid | nullable, FK -> User.id | |
| completed_at | timestamptz | nullable | Diisi saat task completed (definisi D4 MN2) |
| created_at | timestamptz | not null | |
| updated_at | timestamptz | not null | |

### ProjectOverviewSummary (computed/read model)
| Field | Type | Constraints | Notes |
|---|---|---|---|
| project_id | uuid | PK/FK -> Project.id | Bukan tabel wajib; bisa view/query agregasi |
| total_tasks | integer | not null | |
| completed_tasks | integer | not null | |
| in_progress_tasks | integer | not null | |
| todo_tasks | integer | not null | Termasuk status backlog/todo/ready sesuai definisi |
| overdue_tasks | integer | not null | Berdasarkan D3 |
| overall_progress | decimal(5,2) | not null, 0..100 | Rumus D1 |
| project_health | enum(ProjectHealth) | nullable | Dihitung MN4; null jika belum tersedia |

## Relations
- Project 1—N Task (`project_id`).
- ProjectOverviewSummary 1—1 Project (computed).

## Enums and Lifecycles

### ProjectStatus (usulan, D2)
- `active`, `archived` (opsional), `deleted` (soft-delete opsional). Status final TBD.

### TaskStatus (shared, didefinisikan MN2)
- `backlog`, `todo`, `ready`, `in_progress`, `review`, `blocked`, `done`.
- Pemetaan kolom Kanban ke status final: D1 MN2.

### ProjectHealth (shared, didefinisikan MN4)
- `on_track`, `at_risk`, `delayed`.

## Aturan Perhitungan (Sprint 1)
- `total_tasks`: semua task aktif milik project (kecuali soft-deleted).
- `completed_tasks`: task dengan status `done` (definisi final D4/Q14).
- `in_progress_tasks`: task dengan status `in_progress` (opsional: termasuk `review`/`blocked`? TBD; default hanya `in_progress`).
- `todo_tasks`: task belum mulai (`backlog`, `todo`, `ready`) — TBD selaras D1 MN2.
- `overdue_tasks`: task belum completed DAN `planned_end_date < today_project_timezone` (D3, D5). Task completed tidak dihitung overdue.
- `overall_progress`: D1 (open). Kandidat: rata-rata `progress` task aktif, atau completed/total. Tidak hardcode.

## Indexes
- `project(created_at desc)` — daftar proyek terbaru.
- `task(project_id, status)` — agregasi counter per proyek.
- `task(project_id, planned_end_date)` — evaluasi overdue.

## Migration and Compatibility Notes
- Greenfield (belum ada DB). Skema awal harus kompatibel dengan kebutuhan MN2 (task board), MN3 (timeline), MN4 (monitoring).
- Jika memakai soft-delete project, tentukan dampak ke task terkait.

## Open Questions
- D1/Q5: rumus `overall_progress`.
- D2/Q-MN1-4: lifecycle/status project.
- D3/Q-MN1-5: definisi overdue (timezone, acuan end date, status completed).
- D4/Q4/Q-MN1-3: single vs multi-project MVP.
- Q3: model user/auth/otorisasi.
- Q14: definisi completed (`done` vs `progress=100`).
