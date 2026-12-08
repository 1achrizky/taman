# API Contract — Sprint 1 (Reports & Monitoring)

## 1. Endpoint Overview

| # | Method | Endpoint | Status | Roles |
|---|---|---|---|---|
| 1 | GET | `/api/v1/projects/:projectId/reports/plan-vs-actual` | CREATE | Project Manager, Team Member (TBD D7) |
| 2 | GET | `/api/v1/projects/:projectId/reports/overdue` | CREATE | Project Manager, Team Member (TBD D7) |
| 3 | GET | `/api/v1/projects/:projectId/health` | CREATE | Project Manager, Team Member |
| 4 | GET | `/api/v1/projects/:projectId/alerts` | CREATE | Project Manager, Team Member (TBD D7) |
| 5 | PATCH | `/api/v1/alerts/:alertId/read` | CREATE | Project Manager, Team Member |

> Catatan: endpoint read/calc baru. Semua metrik dihitung dari sumber data Task yang sama dengan MN1–MN3.

## 2. Detail Endpoint

## GET /api/v1/projects/:projectId/reports/plan-vs-actual

- **Notes:** Laporan per task untuk membandingkan rencana vs aktual. Mendukung filter laporan.
- **Authorization:** TBD (Q3/D7). Role: Project Manager, Team Member.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| projectId | yes | uuid (path) | |
| assignee_id | no | uuid | filter |
| status | no | enum/csv | filter |
| priority | no | enum/csv | filter |
| label_id | no | uuid/csv | filter |
| date_from | no | date | filter planned range |
| date_to | no | date | filter planned range |
| overdue | no | boolean | filter |
| completed | no | boolean | filter |
| in_progress | no | boolean | filter |
| page | no | integer | default 1 |
| page_size | no | integer | default 20 |

### Request Body

Tidak ada.

### Responses

**200 OK**

```json
{
  "data": {
    "project_health": "at_risk",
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
        "actual_start_date": "2026-12-10",
        "actual_end_date": null,
        "planned_duration_days": 6,
        "actual_duration_days": null,
        "planned_progress": 33.33,
        "actual_progress": 40,
        "progress_variance": 6.67,
        "schedule_variance_days": 0,
        "is_overdue": false,
        "days_overdue": 0
      }
    ]
  },
  "meta": { "page": 1, "page_size": 20, "total": 1 }
}
```

## GET /api/v1/projects/:projectId/reports/overdue

- **Notes:** Daftar task overdue (belum completed, melewati planned_end_date berdasarkan tanggal lokal proyek). Task completed tidak termasuk.
- **Authorization:** TBD (Q3/D7). Role: Project Manager, Team Member.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| projectId | yes | uuid (path) | |
| assignee_id | no | uuid | filter |
| priority | no | enum/csv | filter |
| page | no | integer | default 1 |
| page_size | no | integer | default 20 |

### Request Body

Tidak ada.

### Responses

**200 OK**

```json
{
  "data": [
    {
      "task_id": "uuid",
      "task_number": "TASK-002",
      "title": "Integrasi API",
      "assignee": { "id": "uuid", "name": "Sari" },
      "planned_end_date": "2026-12-15",
      "days_overdue": 5,
      "progress": 60,
      "status": "in_progress"
    }
  ],
  "meta": { "page": 1, "page_size": 20, "total": 1 }
}
```

## GET /api/v1/projects/:projectId/health

- **Notes:** Mengembalikan Project Health untuk Overview (MN1) dan Reports (MN4). Rumus/ambang sesuai D2.
- **Authorization:** TBD (Q3). Role: Project Manager, Team Member.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| projectId | yes | uuid (path) | |

### Request Body

Tidak ada.

### Responses

**200 OK**

```json
{
  "data": {
    "project_id": "uuid",
    "health": "at_risk",
    "summary": {
      "total_tasks": 12,
      "completed_tasks": 4,
      "overdue_tasks": 2,
      "blocked_tasks": 1,
      "avg_progress_variance": -8.5
    },
    "calculated_at": "2026-12-09T07:00:00Z"
  }
}
```

**200 OK (no tasks)**

```json
{
  "data": {
    "project_id": "uuid",
    "health": "on_track",
    "summary": { "total_tasks": 0, "completed_tasks": 0, "overdue_tasks": 0, "blocked_tasks": 0, "avg_progress_variance": null },
    "calculated_at": "2026-12-09T07:00:00Z"
  }
}
```

## GET /api/v1/projects/:projectId/alerts

- **Notes:** Daftar alert in-app (H-3/H-1/H-0/H+1/Blocked). Deduplikasi/frekuensi sesuai D4.
- **Authorization:** TBD (Q3/D7). Role: Project Manager, Team Member.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| projectId | yes | uuid (path) | |
| unread_only | no | boolean | default false |
| type | no | enum/csv | filter tipe alert |
| page | no | integer | default 1 |
| page_size | no | integer | default 20 |

### Request Body

Tidak ada.

### Responses

**200 OK**

```json
{
  "data": [
    {
      "id": "uuid",
      "task_id": "uuid",
      "task_number": "TASK-002",
      "type": "H_PLUS_1",
      "severity": "critical",
      "message": "TASK-002 terlambat 1 hari",
      "alert_date": "2026-12-16",
      "is_read": false,
      "created_at": "2026-12-16T00:00:00Z"
    },
    {
      "id": "uuid",
      "task_id": "uuid",
      "task_number": "TASK-003",
      "type": "BLOCKED",
      "severity": "warning",
      "message": "TASK-003 berstatus Blocked",
      "alert_date": "2026-12-16",
      "is_read": false,
      "created_at": "2026-12-16T00:00:00Z"
    }
  ],
  "meta": { "page": 1, "page_size": 20, "total": 2, "unread": 2 }
}
```

## PATCH /api/v1/alerts/:alertId/read

- **Notes:** Menandai alert sebagai dibaca. Jika model read/unread tidak dipakai (D4), endpoint ini bisa tidak diaktifkan; kontrak disiapkan.
- **Authorization:** TBD (Q3).
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| alertId | yes | uuid (path) | |
| is_read | yes | boolean | umumnya `true` |

### Request Body

```json
{ "is_read": true }
```

### Responses

**200 OK**

```json
{ "data": { "id": "uuid", "is_read": true } }
```

**404 Not Found**

```json
{ "error": "not_found", "message": "Alert not found" }
```
