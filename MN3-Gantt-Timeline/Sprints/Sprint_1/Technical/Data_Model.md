# Data Model — Sprint 1 (Gantt Timeline)


## ERD

```mermaid
erDiagram
  PROJECT ||--o{ TASK : schedules
  USER ||--o{ TASK : assigned_to
  TASK ||--|| GANTT_TASK_VIEW : computes
```
## Entities

### Task (shared, sumber utama Gantt)
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| project_id | uuid | not null, FK -> Project.id | |
| task_number | string | not null | |
| title | string | not null | |
| assignee_id | uuid | nullable, FK -> User.id | |
| status | enum(TaskStatus) | not null | |
| priority | enum(TaskPriority) | not null | |
| planned_start_date | date | not null | Basis posisi awal bar |
| planned_end_date | date | not null | Basis posisi akhir bar; deadline |
| progress | integer | not null, 0..100 | Actual progress |
| actual_start_date | date | nullable | Untuk tooltip/actual |
| actual_end_date | date | nullable | |
| actual_duration_days | integer | nullable | |
| estimated_completion_date | date | nullable (computed) | Opsional; bisa dihitung saat runtime |
| version | integer | not null | Concurrency untuk drag/resize |

### Project
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| start_date | date | not null | Untuk Fit Project |
| deadline | date | not null | Untuk Fit Project |
| timezone | string | nullable, default `Asia/Jakarta` (usulan) | D5/Q9; sumber "today" proyek |

### GanttTaskView (computed/read model)
| Field | Type | Constraints | Notes |
|---|---|---|---|
| task_id | uuid | PK | View/DTO |
| planned_duration_days | integer | not null | `(planned_end_date-start_date)+1` (aturan inklusif TBD) |
| planned_progress | decimal(5,2) | nullable | Baseline D3; null jika belum ditentukan |
| days_to_deadline | integer | not null | `planned_end_date - today_local` |
| h_label | string | not null | `H-5/H-1/H-0/H+1/Completed` |
| is_overdue | boolean | not null | D3 MN4/shared |
| overdue_days | integer | nullable | >0 jika overdue |
| schedule_variance_days | integer | nullable | Definisi D2/D6 MN4 |
| schedule_status | enum(ScheduleStatus) | nullable | D2 |
| estimated_completion_date | date | nullable | D3/rumus TBD |

## Relations
- Project 1—N Task.
- GanttTaskView 1—1 Task (computed).

## Enums and Lifecycles

### ScheduleStatus (D2, usulan)
- `on_track` | `at_risk` | `behind_schedule` | `completed` | `no_baseline`.
- Aturan/ambang final TBD.

### Aturan Drag/Resize
- **Move:** `planned_start_date' = planned_start_date + delta`, `planned_end_date' = planned_end_date + delta`; durasi tetap.
- **Resize start:** ubah `planned_start_date`, pertahankan `planned_end_date`; validasi `start <= end`.
- **Resize end:** ubah `planned_end_date`, pertahankan `planned_start_date`; validasi `end >= start`.
- Setiap perubahan timeline: simpan task, update `version`, buat `TaskActivityLog` (`due_date_changed`/metadata source=`gantt`).

## Indexes
- `task(project_id, planned_start_date, planned_end_date)` — query rentang Gantt.
- `task(project_id, status)` — status panel kiri/filter.

## Migration and Compatibility Notes
- Gunakan entitas Task yang sama dengan MN2; jangan membuat tabel timeline terpisah untuk planned dates.
- `timezone` proyek bisa disimpan di Project; default sementara perlu keputusan D5.

## Open Questions
- D1/Q-MN3-1: apakah Quarter scale masuk Sprint 1.
- D2/Q-MN3-4: label/ambang schedule status.
- D3/Q7/Q-MN3-3: baseline planned progress & rumus.
- D4: progress handle di Gantt masuk Sprint 1?
- D5/Q9/Q-MN3-6: timezone proyek dan awal minggu.
- D6/Q15: siapa boleh drag/resize.
- D7/Q-MN3-7: batas virtual rendering.
