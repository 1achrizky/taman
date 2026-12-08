# Data Model — Sprint 1 (Kanban Board)


## ERD

```mermaid
erDiagram
  PROJECT ||--o{ TASK : has
  USER ||--o{ TASK : assigned_to
  TASK ||--o{ TASK_ACTIVITY_LOG : records
  TASK ||--o{ TASK_LABEL : tagged
  LABEL ||--o{ TASK_LABEL : used_in
```
## Entities

### Project (referensi, MN1)
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |

### Task
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| project_id | uuid | not null, FK -> Project.id | |
| task_number | string | not null | Unik per project, contoh `TASK-001` (format final D7) |
| title | string | not null, max 200 | |
| description | text | nullable | |
| status | enum(TaskStatus) | not null, default `backlog` | Pemetaan kolom D1 |
| priority | enum(TaskPriority) | not null, default `medium` | |
| assignee_id | uuid | nullable, FK -> User.id | |
| planned_start_date | date | not null | |
| planned_end_date | date | not null | >= planned_start_date |
| progress | integer | not null, default 0 | 0..100 |
| estimated_duration_days | integer | nullable, >= 0 | Estimasi durasi (hari) |
| actual_start_date | date | nullable | Diisi saat mulai (aturan D6 MN4) |
| actual_end_date | date | nullable | Diisi saat selesai (aturan D6 MN4) |
| actual_duration_days | integer | nullable, >= 0 | Bisa dihitung/diisi |
| board_position | integer | not null, default 0 | Urutan dalam kolom/status; untuk drag reorder |
| completed_at | timestamptz | nullable | Diisi saat completed (D4) |
| created_by | uuid | nullable, FK -> User.id | |
| created_at | timestamptz | not null | |
| updated_at | timestamptz | not null | |
| version | integer | not null, default 1 | Optimistic concurrency (D6) |

### Label
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| project_id | uuid | nullable, FK -> Project.id | Struktur global/per-project TBD (D7/Q18) |
| name | string | not null, max 50 | Unik per scope |
| color | string | nullable, max 20 | token/hex |

### TaskLabel
| Field | Type | Constraints | Notes |
|---|---|---|---|
| task_id | uuid | PK/FK -> Task.id | |
| label_id | uuid | PK/FK -> Label.id | |

### TaskActivityLog
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| task_id | uuid | not null, FK -> Task.id | |
| project_id | uuid | not null, FK -> Project.id | Untuk query per proyek |
| actor_id | uuid | nullable, FK -> User.id | |
| action | enum(TaskActivityAction) | not null | |
| field_name | string | nullable, max 100 | Field yang berubah |
| old_value | jsonb | nullable | |
| new_value | jsonb | nullable | |
| metadata | jsonb | nullable | mis. source=kanban_drag |
| created_at | timestamptz | not null | Timestamp event |

### User (referensi)
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | Model auth TBD (Q3) |
| name | string | not null | |
| email | string | nullable | |

## Relations
- Project 1—N Task.
- Task N—1 User (assignee, opsional).
- Task 1—N TaskActivityLog.
- Task N—M Label melalui TaskLabel.

## Enums and Lifecycles

### TaskStatus
`backlog` | `todo` | `ready` | `in_progress` | `review` | `blocked` | `done`
- Pemetaan kolom default 1:1 dengan nama status (D1, asumsi awal; final TBD).

### TaskPriority
`low` | `medium` | `high` | `critical` (sesuai PRD filter/label).

### TaskActivityAction
`task_created` | `task_updated` | `task_deleted` | `status_changed` | `progress_changed` | `assignee_changed` | `due_date_changed` | `position_changed` | `comment_added` (future)

### Aturan Transisi/Perubahan (TBD)
- Perubahan status via drag: set `status`, update `board_position`, set `updated_at`, buat `TaskActivityLog`.
- D3: apakah `status=done` memaksa `progress=100` (dan sebaliknya) TBD.
- D4: definisi completed (`status=done` atau `progress=100`) TBD.

## Indexes
- `task(project_id, status, board_position)` — render board per kolom.
- `task(project_id, planned_end_date)` — overdue/sort deadline.
- `task(project_id, assignee_id)` — filter/group assignee.
- `task(project_id, priority)` — filter/group priority.
- `task(project_id, task_number)` unique — Task ID unik per proyek.
- `task_activity_log(task_id, created_at desc)` — history task.
- `task_label(label_id)` — filter label.

## Migration and Compatibility Notes
- `board_position` perlu strategi pengurutan (integer gap / fractional). Pilihan implementasi TBD; kontrak API menerima `position`.
- `version` dipakai untuk optimistic concurrency (D6/Q16).
- Labels/TaskLabel bisa ditunda jika D7 belum diputuskan, tapi skema disiapkan minimal.

## Open Questions
- D1/Q10: konfigurasi kolom dan pemetaan kolom-status.
- D2/Q15: izin edit/move/delete.
- D3/Q11: aturan progress saat status berubah.
- D4/Q14: definisi completed.
- D5/Q-MN2-3: attachments/comments/checklist scope Sprint 1.
- D6/Q16: strategi optimistic UI/konflik (versioning).
- D7/Q-MN2-7/Q18: format Task ID, struktur label.
