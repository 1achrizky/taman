# API Contract — Sprint 1 (Kanban Board)

## 1. Endpoint Overview

| # | Method | Endpoint | Status | Roles |
|---|---|---|---|---|
| 1 | GET | `/api/v1/projects/:projectId/board` | CREATE | Project Manager, Team Member |
| 2 | POST | `/api/v1/projects/:projectId/tasks` | CREATE | Project Manager (TBD D2) |
| 3 | GET | `/api/v1/tasks/:taskId` | CREATE | Project Manager, Team Member |
| 4 | PUT | `/api/v1/tasks/:taskId` | CREATE | Project Manager, Team Member (TBD D2) |
| 5 | DELETE | `/api/v1/tasks/:taskId` | CREATE | Project Manager (TBD D2) |
| 6 | PATCH | `/api/v1/tasks/:taskId/move` | CREATE | Project Manager, Team Member (TBD D2) |
| 7 | PATCH | `/api/v1/tasks/:taskId/progress` | CREATE | Project Manager, Team Member (TBD D2) |
| 8 | GET | `/api/v1/tasks/:taskId/activities` | CREATE | Project Manager, Team Member |

> Catatan: endpoint baru (greenfield). Auth TBD (Q3). Semua perubahan penting mencatat `TaskActivityLog`.

## 2. Detail Endpoint

## GET /api/v1/projects/:projectId/board

- **Notes:** Mengembalikan data board Kanban (kolom default + task terfilter). Digunakan untuk render board dan operasi search/filter/sort/group.
- **Authorization:** TBD (Q3). Role: Project Manager, Team Member.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| projectId | yes | uuid (path) | |
| q | no | string | search title/task number |
| assignee_id | no | uuid | filter assignee |
| status | no | enum/csv | filter status |
| priority | no | enum/csv | filter priority |
| label_id | no | uuid/csv | filter label |
| date_from | no | date | filter planned range |
| date_to | no | date | filter planned range |
| overdue | no | boolean | hanya overdue |
| completed | no | boolean | hanya completed |
| in_progress | no | boolean | hanya in progress |
| sort | no | string | `deadline_asc` (default), `deadline_desc`, `position` |
| group_by | no | string | `none` (default), `assignee`, `priority` |

### Request Body

Tidak ada.

### Responses

**200 OK**

```json
{
  "data": {
    "project_id": "uuid",
    "columns": [
      { "key": "backlog", "name": "Backlog", "position": 1 },
      { "key": "todo", "name": "Todo", "position": 2 },
      { "key": "ready", "name": "Ready", "position": 3 },
      { "key": "in_progress", "name": "In Progress", "position": 4 },
      { "key": "review", "name": "Review", "position": 5 },
      { "key": "blocked", "name": "Blocked", "position": 6 },
      { "key": "done", "name": "Done", "position": 7 }
    ],
    "tasks": [
      {
        "id": "uuid",
        "task_number": "TASK-001",
        "title": "Desain halaman login",
        "assignee": { "id": "uuid", "name": "Budi" },
        "priority": "high",
        "status": "in_progress",
        "planned_start_date": "2026-12-10",
        "planned_end_date": "2026-12-15",
        "progress": 40,
        "labels": [{ "id": "uuid", "name": "UI", "color": "#3B82F6" }],
        "board_position": 1000,
        "is_overdue": false
      }
    ]
  }
}
```

## POST /api/v1/projects/:projectId/tasks

- **Notes:** Membuat task baru. Sistem generate `task_number` unik per project. `planned_end_date >= planned_start_date`.
- **Authorization:** TBD (Q3/D2). Default: Project Manager.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| title | yes | string | max 200 |
| description | no | string | |
| status | no | enum | default `backlog` |
| priority | yes | enum | low/medium/high/critical |
| assignee_id | no | uuid | harus user valid |
| planned_start_date | yes | date | |
| planned_end_date | yes | date | >= planned_start_date |
| progress | no | integer | 0..100, default 0 |
| estimated_duration_days | no | integer | >= 0 |
| label_ids | no | uuid[] | label valid dalam scope (D7) |

### Request Body

```json
{
  "title": "Desain halaman login",
  "description": "Siapkan wireframe dan UI final",
  "status": "todo",
  "priority": "high",
  "assignee_id": "uuid",
  "planned_start_date": "2026-12-10",
  "planned_end_date": "2026-12-15",
  "progress": 0,
  "estimated_duration_days": 5,
  "label_ids": ["uuid"]
}
```

### Responses

**201 Created**

```json
{
  "data": {
    "id": "uuid",
    "task_number": "TASK-001",
    "project_id": "uuid",
    "title": "Desain halaman login",
    "status": "todo",
    "priority": "high",
    "progress": 0,
    "planned_start_date": "2026-12-10",
    "planned_end_date": "2026-12-15",
    "version": 1,
    "created_at": "2026-12-09T07:00:00Z"
  }
}
```

**400 Bad Request**

```json
{ "error": "validation_failed", "fields": { "planned_end_date": "must_be_on_or_after_planned_start_date" } }
```

## GET /api/v1/tasks/:taskId

- **Notes:** Detail task untuk panel Task Detail.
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
    "project_id": "uuid",
    "title": "Desain halaman login",
    "description": "Siapkan wireframe dan UI final",
    "status": "in_progress",
    "priority": "high",
    "assignee": { "id": "uuid", "name": "Budi" },
    "planned_start_date": "2026-12-10",
    "planned_end_date": "2026-12-15",
    "progress": 40,
    "estimated_duration_days": 5,
    "actual_start_date": "2026-12-10",
    "actual_end_date": null,
    "actual_duration_days": null,
    "labels": [{ "id": "uuid", "name": "UI" }],
    "version": 3
  }
}
```

## PUT /api/v1/tasks/:taskId

- **Notes:** Update field inti task. Mencatat activity log per field yang berubah. Gunakan `version` untuk optimistic concurrency (D6).
- **Authorization:** TBD (Q3/D2).
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| taskId | yes | uuid (path) | |
| title | yes | string | max 200 |
| description | no | string | |
| status | yes | enum | |
| priority | yes | enum | |
| assignee_id | no | uuid/null | |
| planned_start_date | yes | date | |
| planned_end_date | yes | date | >= start |
| progress | yes | integer | 0..100 |
| estimated_duration_days | no | integer/null | |
| actual_start_date | no | date/null | aturan D6 MN4 |
| actual_end_date | no | date/null | aturan D6 MN4 |
| actual_duration_days | no | integer/null | |
| label_ids | no | uuid[] | |
| version | yes | integer | concurrency token |

### Request Body

```json
{
  "title": "Desain halaman login",
  "description": "Wireframe + final UI",
  "status": "review",
  "priority": "high",
  "assignee_id": "uuid",
  "planned_start_date": "2026-12-10",
  "planned_end_date": "2026-12-16",
  "progress": 80,
  "estimated_duration_days": 5,
  "label_ids": ["uuid"],
  "version": 3
}
```

### Responses

**200 OK**

```json
{ "data": { "id": "uuid", "status": "review", "progress": 80, "version": 4, "updated_at": "2026-12-11T07:00:00Z" } }
```

**409 Conflict**

```json
{ "error": "conflict", "message": "Task was updated by another user", "current_version": 4 }
```

## DELETE /api/v1/tasks/:taskId

- **Notes:** Menghapus task. Card hilang dari board. Activity log penghapusan bisa disimpan sesuai kebijakan audit.
- **Authorization:** TBD (Q3/D2). Default: Project Manager.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| taskId | yes | uuid (path) | |

### Request Body

Tidak ada.

### Responses

**204 No Content**

```text
(no body)
```

## PATCH /api/v1/tasks/:taskId/move

- **Notes:** Endpoint untuk drag & drop. Mengubah status (antar kolom) dan/atau `board_position` (antar posisi). Membuat activity log `status_changed`/`position_changed`. Idempoten jika posisi/status sama.
- **Authorization:** TBD (Q3/D2).
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| taskId | yes | uuid (path) | |
| to_status | yes | enum | kolom tujuan |
| to_position | yes | integer | posisi baru dalam kolom (kontrak; strategi gap/fractional TBD) |
| version | yes | integer | concurrency token |

### Request Body

```json
{
  "to_status": "in_progress",
  "to_position": 2000,
  "version": 4
}
```

### Responses

**200 OK**

```json
{
  "data": {
    "id": "uuid",
    "status": "in_progress",
    "board_position": 2000,
    "version": 5,
    "updated_at": "2026-12-11T08:00:00Z"
  }
}
```

**409 Conflict**

```json
{ "error": "conflict", "message": "Task was updated by another user", "current_version": 5 }
```

## PATCH /api/v1/tasks/:taskId/progress

- **Notes:** Update progress cepat. Mencatat activity log `progress_changed`. Aturan auto-status saat 100%/0% TBD (D3/D4).
- **Authorization:** TBD (Q3/D2).
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| taskId | yes | uuid (path) | |
| progress | yes | integer | 0..100 |
| version | yes | integer | concurrency token |

### Request Body

```json
{ "progress": 60, "version": 5 }
```

### Responses

**200 OK**

```json
{ "data": { "id": "uuid", "progress": 60, "version": 6, "updated_at": "2026-12-11T09:00:00Z" } }
```

**400 Bad Request**

```json
{ "error": "validation_failed", "fields": { "progress": "must_be_between_0_and_100" } }
```

## GET /api/v1/tasks/:taskId/activities

- **Notes:** Activity history task, terbaru dulu.
- **Authorization:** TBD (Q3). Role: Project Manager, Team Member.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| taskId | yes | uuid (path) | |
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
      "actor": { "id": "uuid", "name": "Budi" },
      "action": "status_changed",
      "field_name": "status",
      "old_value": "todo",
      "new_value": "in_progress",
      "created_at": "2026-12-11T08:00:00Z"
    }
  ],
  "meta": { "page": 1, "page_size": 20, "total": 1 }
}
```
