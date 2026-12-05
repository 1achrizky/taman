# Kanban Board (MN2)

- **Status:** Planned
- **Menu path:** `MN2-Kanban-Board`

## Purpose

Menjadi pusat pengelolaan pekerjaan harian: Task CRUD, Kanban board, drag & drop, task detail, dan activity log. Data task di menu ini menjadi sumber data yang sama untuk Gantt Timeline dan Reports.

## Users and Roles

| Role | Can do |
|---|---|
| Project Manager | Membuat, mengubah, dan menghapus task; memindahkan card; melihat seluruh task; mengatur kolom (cakupan menunggu Q-MN2-1) |
| Team Member | Melihat task yang diberikan; memindahkan card sesuai izin (Q-MN2-2); memperbarui progress; melaporkan kendala |
| AI Agent | Tidak termasuk Sprint 1; integrasi opsional Phase 4 |

## Features

| Feature | Description | Status |
|---|---|---|
| Task CRUD | Membuat, membaca, mengubah, dan menghapus task | Planned |
| Task card | Menampilkan Task ID, title, assignee, priority, start/due date, progress, labels, dan status indicator | Planned |
| Default board | Tujuh kolom: Backlog, Todo, Ready, In Progress, Review, Blocked, Done | Planned |
| Drag & drop antar-kolom | Memindahkan task antar-kolom, mengubah status, mencatat activity log dan timestamp | Planned |
| Drag & drop antar-posisi | Mengubah urutan card dalam satu kolom | Planned |
| Task detail | Title, description, assignee, priority, status, start/due date, estimated/actual duration, progress, activity history | Planned |
| Task detail lanjutan | Dependencies, checklist/subtasks, attachments, comments | Open — cakupan menunggu Q-MN2-3 |
| Progress update | Memperbarui progress task dari detail atau card | Planned |
| Activity log | Mencatat perubahan penting pada task | Planned |
| Kanban controls | Search, group by assignee/priority, filter assignee/status/priority/labels/date range/overdue/completed/in progress, sort by deadline | Planned |
| Konfigurasi kolom | Project Manager dapat mengonfigurasi kolom board | Open — menunggu Q-MN2-1 |
| Drag & drop antar-board | Opsional untuk pengembangan berikutnya | Open — di luar Sprint 1 |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Task CRUD, Kanban board default, drag & drop, task detail inti, dan activity log | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN2-1 | Cakupan konfigurasi kolom dan pemetaan kolom ke status (mengacu Q10 di root) | Open |
| Q-MN2-2 | Siapa yang boleh memindahkan card dan mengubah jadwal? (mengacu Q15) | Open |
| Q-MN2-3 | Apakah attachments, comments, dan checklist/subtasks masuk Sprint 1? (PRD §5.4 vs Phase 1) | Open |
| Q-MN2-4 | Aturan progress saat status berubah, mis. Done menjadi 100% (mengacu Q11) | Open |
| Q-MN2-5 | Definisi completed: status Done atau progress 100%? (mengacu Q14) | Open |
| Q-MN2-6 | Batas jumlah task per board dan kebutuhan virtualisasi | Open |
| Q-MN2-7 | Format dan cara pembuatan Task ID (contoh: TASK-001) | Open |
| Q-MN2-8 | Struktur label task: global, per proyek, atau bebas per task (mengacu Q18) | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `PRD v1.0` ([prd.md](../prd.md)) | New Project | Sprint_1 |
