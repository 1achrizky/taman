# Data Model — Sprint 1 (Reports & Monitoring)


## ERD

```mermaid
erDiagram
  PROJECT ||--o{ TASK : monitors
  PROJECT ||--|| PROJECT_HEALTH_SNAPSHOT : computes
  PROJECT ||--o{ ALERT : raises
  TASK ||--o{ ALERT : triggers
  USER ||--o{ TASK : assigned_to
```
## Entities

### Task (shared, sumber data monitoring)
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| project_id | uuid | not null, FK -> Project.id | |
| title | string | not null | |
| assignee_id | uuid | nullable | |
| status | enum(TaskStatus) | not null | |
| priority | enum(TaskPriority) | not null | |
| planned_start_date | date | not null | |
| planned_end_date | date | not null | |
| actual_start_date | date | nullable | Aturan D6 |
| actual_end_date | date | nullable | Aturan D6 |
| planned_duration_days | integer | nullable/computed | |
| actual_duration_days | integer | nullable/computed | |
| progress | integer | not null, 0..100 | Actual progress |
| completed_at | timestamptz | nullable | |

### ProjectHealthSnapshot (computed/read model)
| Field | Type | Constraints | Notes |
|---|---|---|---|
| project_id | uuid | PK/FK -> Project.id | |
| health | enum(ProjectHealth) | not null | on_track/at_risk/delayed |
| total_tasks | integer | not null | |
| overdue_tasks | integer | not null | |
| blocked_tasks | integer | not null | |
| avg_progress_variance | decimal(6,2) | nullable | D1/D2 |
| calculated_at | timestamptz | not null | |

### Alert
| Field | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK | |
| project_id | uuid | not null, FK -> Project.id | |
| task_id | uuid | not null, FK -> Task.id | |
| type | enum(AlertType) | not null | `H_MINUS_3`, `H_MINUS_1`, `H_ZERO`, `H_PLUS_1`, `BLOCKED` |
| severity | enum(AlertSeverity) | not null | info/warning/critical (usulan) |
| message | string | not null | |
| due_date | date | not null | deadline task saat alert dibuat |
| alert_date | date | not null | tanggal lokal proyek |
| is_read | boolean | not null, default false | D4 |
| dedupe_key | string | not null | unik per task+type+alert_date |
| created_at | timestamptz | not null | |

### TaskPlanActual (computed/read model)
| Field | Type | Constraints | Notes |
|---|---|---|---|
| task_id | uuid | PK | DTO/view |
| planned_progress | decimal(5,2) | nullable | D1 |
| actual_progress | decimal(5,2) | not null | = task.progress |
| progress_variance | decimal(6,2) | nullable | actual - planned |
| schedule_variance_days | integer | nullable | D6/Q13; definisi final TBD |
| is_overdue | boolean | not null | D3 |
| days_overdue | integer | not null, default 0 | |

## Relations
- Project 1—N Task.
- Project 1—N Alert.
- Task 1—N Alert.

## Enums and Lifecycles

### ProjectHealth
`on_track` | `at_risk` | `delayed` (label final D2).

### AlertType
`H_MINUS_3` | `H_MINUS_1` | `H_ZERO` | `H_PLUS_1` | `BLOCKED`.

### Aturan Perhitungan (harus konsisten lintas MN1/MN3/MN4)
- **Planned Progress (D1, TBD):** baseline rencana berdasarkan waktu berjalan vs total durasi rencana (usulan), bukan sekadar start/end. Rumus final wajib diputuskan.
- **Progress Variance:** `actual_progress - planned_progress`.
- **Schedule Variance (D6, TBD):** selisih hari antara rencana selesai (`planned_end_date`) dan estimasi/aktual selesai (`actual_end_date` atau `estimated_completion_date`).
- **Overdue (D3, TBD):** `planned_end_date < today_local` DAN task belum completed. Task completed tidak overdue.
- **H-berapa:** H-3/H-1/H-0/H+1 berdasarkan selisih `planned_end_date - today_local`.
- **Project Health (D2, TBD):** aturan ambang agregasi (mis. overdue count/progress variance) belum final.

## Indexes
- `task(project_id, planned_end_date, status)` — overdue/report.
- `task(project_id, assignee_id, status, priority)` — filter laporan.
- `alert(project_id, alert_date desc)` — daftar alert.
- `alert(dedupe_key)` unique — deduplikasi alert.
- `alert(project_id, is_read)` — unread count.

## Migration and Compatibility Notes
- Alert bisa dihasilkan oleh job harian (berdasarkan tanggal lokal proyek) atau dihitung on-read; pilih satu strategi (D4).
- Snapshot health opsional; bisa dihitung real-time dari task.

## Open Questions
- D1/Q7: baseline planned progress.
- D2/Q6: aturan/ambang project health dan schedule status.
- D3: definisi overdue tunggal lintas aplikasi.
- D4/Q8/Q-MN4-4: kanal in-app, read/unread, deduplikasi, frekuensi.
- D5/Q9: timezone/tanggal lokal proyek.
- D6/Q13: aturan actual start/end/duration & schedule variance.
- D7/Q-MN4-5: visibilitas laporan Team Member.
