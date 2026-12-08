# API Contract — Sprint 1 (Gantt Timeline)

## 1. Endpoint Overview

| # | Method | Endpoint | Status | Roles |
|---|---|---|---|---|
| 1 | GET | `/api/v1/projects/:projectId/gantt` | CREATE | Project Manager, Team Member |
| 2 | PATCH | `/api/v1/tasks/:taskId/schedule` | CREATE | Project Manager (TBD D6) |
| 3 | GET | `/api/v1/tasks/:taskId` | CREATE | Project Manager, Team Member |

> Catatan: endpoint #3 reuse kontrak MN2 (ditampilkan untuk referensi konsistensi). Endpoint Gantt baru; tidak ada duplikasi sumber data task.

## 2. Detail Endpoint

## GET /api/v1/projects/:projectId/gantt

- **Notes:** Mengembalikan data task untuk render Gantt (left panel + bar + tooltip fields). Termasuk kalkulasi H-berapa/schedule status jika baseline tersedia.
- **Authorization:** TBD (Q3). Role: Project Manager, Team Member.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| projectId | yes | uuid (path) | |
| scale | no | enum | `day`, `week`, `month` (default `week`) |
| from | no | date | awal rentang tampilan |
| to | no | date | akhir rentang tampilan |
| assignee_id | no | uuid | filter opsional |
| status | no | enum/csv | filter opsional |

### Request Body

Tidak ada.

### Responses

**200 OK**

```json
{
  "data": {
    "project": { "id": "uuid", "start_date": "2026-12-01", "deadline": "2027-01-31", "timezone": "Asia/Jakarta" },
    "scale": "week",
    "today": "2026-12-09",
    "items": [
      {
        "task_id": "uuid",
        "task_number": "TASK-001",
        "title": "Desain halaman login",
        "assignee": { "id": "uuid", "name": "Budi" },
        "status": "in_progress",
        "priority": "high",
        "planned_start_date": "2026-12-10",
        "planned_end_date": "2026-12-15",
        "planned_duration_days": 6,
        "progress": 40,
        "planned_progress": 33.33,
        "actual_start_date": "2026-12-10",
        "estimated_completion_date": "2026-12-17",
        "actual_duration_days": null,
        "days_to_deadline": 6,
        "h_label": "H-6",
        "is_overdue": false,
        "overdue_days": 0,
        "schedule_variance_days": 0,
        "schedule_status": "on_track",
        "version": 3
      }
    ]
  }
}
```

**200 OK (overdue example)**

```json
{
  "data": {
    "project": { "id": "uuid", "timezone": "Asia/Jakarta" },
    "scale": "week",
    "today": "2026-12-20",
    "items": [
      {
        "task_id": "uuid",
        "task_number": "TASK-002",
        "title": "Integrasi API",
        "status": "in_progress",
        "priority": "high",
        "planned_start_date": "2026-12-10",
        "planned_end_date": "2026-12-15",
        "planned_duration_days": 6,
        "progress": 60,
        "planned_progress": 100,
        "days_to_deadline": -5,
        "h_label": "H+5",
        "is_overdue": true,
        "overdue_days": 5,
        "schedule_variance_days": 5,
        "schedule_status": "behind_schedule",
        "version": 8
      }
    ]
  }
}
```

## PATCH /api/v1/tasks/:taskId/schedule

- **Notes:** Satu endpoint untuk drag move, resize start, resize end. Server memvalidasi `planned_start_date <= planned_end_date`. Perubahan disimpan ke Task yang sama (sumber Kanban/Gantt) dan mencatat activity log.
- **Authorization:** TBD (Q3/D6). Default: Project Manager.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| taskId | yes | uuid (path) | |
| planned_start_date | yes | date | hasil move/resize |
| planned_end_date | yes | date | >= planned_start_date |
| version | yes | integer | optimistic concurrency |
| source | no | enum | `gantt_move`, `gantt_resize_start`, `gantt_resize_end` |

### Request Body

```json
{
  "planned_start_date": "2026-12-12",
  "planned_end_date": "2026-12-17",
  "version": 3,
  "source": "gantt_move"
}
```

### Responses

**200 OK**

```json
{
  "data": {
    "id": "uuid",
    "planned_start_date": "2026-12-12",
    "planned_end_date": "2026-12-17",
    "planned_duration_days": 6,
    "version": 4,
    "updated_at": "2026-12-11T10:00:00Z"
  }
}
```

**400 Bad Request**

```json
{ "error": "validation_failed", "fields": { "planned_end_date": "must_be_on_or_after_planned_start_date" } }
```

**409 Conflict**

```json
{ "error": "conflict", "message": "Task was updated by another user", "current_version": 4 }
```

## GET /api/v1/tasks/:taskId

- **Notes:** Reuse MN2. Dipakai saat UI butuh detail penuh task dari panel/klik bar.
- **Authorization:** TBD (Q3). Role: Project Manager, Team Member.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| taskId | yes | uuid (path) | |

### Request Body

Tidak ada.

### Responses

**200 OK**

```json
{
  "data": {
    "id": "uuid",
    "task_number": "TASK-001",
    "title": "Desain halaman login",
    "status": "in_progress",
    "planned_start_date": "2026-12-10",
    "planned_end_date": "2026-12-15",
    "progress": 40,
    "version": 4
  }
}
```
