# API Contract — Sprint 1 (Project Overview)

## 1. Endpoint Overview

| # | Method | Endpoint | Status | Roles |
|---|---|---|---|---|
| 1 | POST | `/api/v1/projects` | CREATE | Project Manager |
| 2 | GET | `/api/v1/projects` | CREATE | Project Manager, Team Member |
| 3 | GET | `/api/v1/projects/:projectId` | CREATE | Project Manager, Team Member |
| 4 | PUT | `/api/v1/projects/:projectId` | CREATE | Project Manager |
| 5 | DELETE | `/api/v1/projects/:projectId` | CREATE | Project Manager |
| 6 | GET | `/api/v1/projects/:projectId/overview` | CREATE | Project Manager, Team Member |

> Catatan: semua endpoint baru (greenfield). Auth mekanisme TBD (Q3); diasumsikan Bearer token user terautentikasi. Visibilitas Team Member ke proyek/task TBD (Q-MN1-2/D4).

## 2. Detail Endpoint

## POST /api/v1/projects

- **Notes:** Membuat proyek baru. `deadline` harus >= `start_date`.
- **Authorization:** TBD (Q3). Role: Project Manager.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| name | yes | string | max 120, tidak kosong |
| description | no | string | max 2000 |
| start_date | yes | date (`YYYY-MM-DD`) | tanggal lokal proyek |
| deadline | yes | date (`YYYY-MM-DD`) | >= start_date |
| status | no | enum | default `active`; nilai final D2 |

### Request Body

```json
{
  "name": "Website Revamp",
  "description": "Redesign website perusahaan",
  "start_date": "2026-12-01",
  "deadline": "2027-01-31",
  "status": "active"
}
```

### Responses

**201 Created**

```json
{
  "data": {
    "id": "uuid",
    "name": "Website Revamp",
    "description": "Redesign website perusahaan",
    "start_date": "2026-12-01",
    "deadline": "2027-01-31",
    "status": "active",
    "created_at": "2026-12-09T07:00:00Z",
    "updated_at": "2026-12-09T07:00:00Z"
  }
}
```

**400 Bad Request**

```json
{
  "error": "validation_failed",
  "fields": {
    "deadline": "must_be_on_or_after_start_date"
  }
}
```

## GET /api/v1/projects

- **Notes:** Mengembalikan daftar proyek. Untuk MVP single-project, endpoint tetap valid dan mengembalikan 0..N item (D4).
- **Authorization:** TBD (Q3). Role: Project Manager, Team Member.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| page | no | integer | default 1 |
| page_size | no | integer | default 20, max 100 |
| q | no | string | pencarian nama proyek |

### Request Body

Tidak ada.

### Responses

**200 OK**

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Website Revamp",
      "description": "Redesign website perusahaan",
      "start_date": "2026-12-01",
      "deadline": "2027-01-31",
      "status": "active"
    }
  ],
  "meta": { "page": 1, "page_size": 20, "total": 1 }
}
```

## GET /api/v1/projects/:projectId

- **Notes:** Detail identitas proyek untuk form edit/Overview.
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
    "id": "uuid",
    "name": "Website Revamp",
    "description": "Redesign website perusahaan",
    "start_date": "2026-12-01",
    "deadline": "2027-01-31",
    "status": "active",
    "created_at": "2026-12-09T07:00:00Z",
    "updated_at": "2026-12-09T07:00:00Z"
  }
}
```

**404 Not Found**

```json
{ "error": "not_found", "message": "Project not found" }
```

## PUT /api/v1/projects/:projectId

- **Notes:** Mengubah data proyek. Perubahan harus langsung tercermin di Overview.
- **Authorization:** TBD (Q3). Role: Project Manager.
- **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| projectId | yes | uuid (path) | |
| name | yes | string | max 120 |
| description | no | string | max 2000 |
| start_date | yes | date | |
| deadline | yes | date | >= start_date |
| status | no | enum | D2 |

### Request Body

```json
{
  "name": "Website Revamp v2",
  "description": "Redesign + CMS",
  "start_date": "2026-12-01",
  "deadline": "2027-02-15",
  "status": "active"
}
```

### Responses

**200 OK**

```json
{
  "data": {
    "id": "uuid",
    "name": "Website Revamp v2",
    "description": "Redesign + CMS",
    "start_date": "2026-12-01",
    "deadline": "2027-02-15",
    "status": "active",
    "updated_at": "2026-12-10T07:00:00Z"
  }
}
```

**400 Bad Request**

```json
{ "error": "validation_failed", "fields": { "name": "required" } }
```

## DELETE /api/v1/projects/:projectId

- **Notes:** Menghapus proyek. Perilaku hard/soft delete TBD (D2). Respons sukses tidak mengembalikan body.
- **Authorization:** TBD (Q3). Role: Project Manager.
- **Headers:** `Authorization: Bearer <token>`

### Field Rules

| Field | Required | Type | Notes |
|---|---|---|---|
| projectId | yes | uuid (path) | |

### Request Body

Tidak ada.

### Responses

**204 No Content**

```text
(no body)
```

**404 Not Found**

```json
{ "error": "not_found", "message": "Project not found" }
```

## GET /api/v1/projects/:projectId/overview

- **Notes:** Mengembalikan identitas proyek + ringkasan task untuk halaman Overview. Counter dihitung dari data task (sumber yang sama dengan MN2/MN4). `project_health` berasal dari aturan MN4; bisa `null` jika belum dihitung. `overall_progress` mengikuti D1.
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
    "project": {
      "id": "uuid",
      "name": "Website Revamp",
      "description": "Redesign website perusahaan",
      "start_date": "2026-12-01",
      "deadline": "2027-01-31",
      "status": "active"
    },
    "summary": {
      "total_tasks": 12,
      "completed_tasks": 4,
      "in_progress_tasks": 3,
      "todo_tasks": 4,
      "overdue_tasks": 1,
      "overall_progress": 41.67,
      "project_health": "at_risk"
    }
  }
}
```

**200 OK (empty state)**

```json
{
  "data": {
    "project": {
      "id": "uuid",
      "name": "Website Revamp",
      "description": "Redesign website perusahaan",
      "start_date": "2026-12-01",
      "deadline": "2027-01-31",
      "status": "active"
    },
    "summary": {
      "total_tasks": 0,
      "completed_tasks": 0,
      "in_progress_tasks": 0,
      "todo_tasks": 0,
      "overdue_tasks": 0,
      "overall_progress": 0,
      "project_health": null
    }
  }
}
```
