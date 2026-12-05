# Sprint 1 — Kanban Board & Task Management

## Status

Planned

## Source Ticket

- Ticket: `PRD v1.0` ([prd.md](../../../prd.md))
- Category: New Project

## Goal

Menyediakan pengelolaan task inti melalui Kanban board: Task CRUD, tujuh kolom default, drag & drop antar-kolom dan antar-posisi, task detail inti, serta activity log.

## Scope

- Task CRUD: create, read, update, delete task.
- Field task inti: title, description, status, priority, assignee, planned start date, planned end date, progress, estimated duration, labels.
- Task card: Task ID, title, assignee, priority, start date, due date, progress, labels, dan status indicator.
- Board Kanban dengan tujuh kolom default: Backlog, Todo, Ready, In Progress, Review, Blocked, Done.
- Drag & drop antar-kolom: status berubah, activity log dibuat, timestamp disimpan.
- Drag & drop antar-posisi dalam satu kolom.
- Task detail inti: title, description, assignee, priority, status, start/due date, estimated/actual duration, progress, activity history.
- Update progress task.
- Kanban controls: search task, group by assignee, group by priority, filter assignee/status/priority/labels/date range/overdue/completed/in progress, sort by deadline.
- Activity log untuk perubahan penting.

## Out of Scope

- Konfigurasi kolom oleh Project Manager (Q-MN2-1).
- Attachments, comments, dan checklist/subtasks (Q-MN2-3).
- Drag & drop antar-board.
- Task dependencies, milestone, recurring task, dan fitur Phase 4 lainnya.
- Gantt timeline (MN3), tetapi kontrak data task harus kompatibel.
- Integrasi AI Agent.
- Notifikasi dan monitoring (MN4).

## Acceptance Criteria

- [ ] Pengguna dapat membuat task dengan title, assignee, priority, status, planned start date, planned end date, dan labels; task tampil pada board.
- [ ] Task card menampilkan Task ID, title, assignee, priority, start date, due date, progress, labels, dan status indicator.
- [ ] Pengguna dapat mengubah task; perubahan tampil pada card dan task detail.
- [ ] Pengguna dapat menghapus task; card hilang dari board.
- [ ] Board menampilkan tujuh kolom default dengan urutan Backlog, Todo, Ready, In Progress, Review, Blocked, Done.
- [ ] Memindahkan card antar-kolom mengubah status task, menyimpan timestamp, dan membuat activity log.
- [ ] Memindahkan card antar-posisi mengubah urutan task dan urutan tetap sama setelah halaman dimuat ulang.
- [ ] Klik card membuka task detail dan menampilkan field inti task.
- [ ] Perubahan field pada task detail tersimpan dan tercermin pada card.
- [ ] Progress task dapat diubah pada rentang 0–100% dan tampil pada card.
- [ ] Search, group by assignee, group by priority, filter assignee/status/priority/labels/date range/overdue/completed/in progress, dan sort by deadline bekerja sesuai pilihan pengguna.
- [ ] Activity log mencatat actor, action, nilai lama, nilai baru, dan timestamp untuk perubahan penting.
- [ ] Semua perubahan task tersimpan ke database dan tidak menggunakan sumber data duplikat.

## Dependencies and Risks

| Item | Impact | Mitigation |
|---|---|---|
| Entitas Project dari MN1 | Task membutuhkan `project_id` | Sepakati Data Model proyek lebih dulu |
| Pemetaan kolom ke status belum jelas (D1) | Status setelah drag & drop berisiko ambigu | Putuskan D1 sebelum implementasi board |
| Izin drag & drop belum jelas (D2) | Perilaku UI dan otorisasi tidak konsisten | Putuskan D2 sebelum UI flow |
| Aturan progress per status belum ada (D3) | Progress dapat bertentangan dengan status | Definisikan aturan di Data Model |
| Optimistic UI dan konflik update (Q16) | Risiko kehilangan perubahan saat koneksi terputus | Sepakati strategi sinkronisasi di API Contract |
| Banyak task pada satu board | Performa drag & drop dan render board | Tetapkan batas dan pertimbangkan virtualisasi |

## Technical Docs

- [UI Flow](Technical/UI_Flow.md)
- [Data Model](Technical/Data_Model.md)
- [API Contract](Technical/API_Contract.md)

## Work Items

- [Backend](Technical/Work_Items/Backend.md)
- [Frontend Web](Technical/Work_Items/Frontend_Web.md)
- [Frontend Mobile](Technical/Work_Items/Frontend_Mobile.md)

## Open Decisions

| ID | Decision needed | Owner | Status |
|---|---|---|---|
| D1 | Pemetaan kolom Kanban ke status task dan cakupan konfigurasi kolom | Product Owner | Open |
| D2 | Siapa yang boleh memindahkan card dan mengubah jadwal | Product Owner | Open |
| D3 | Aturan progress saat status berubah | Product Owner | Open |
| D4 | Definisi completed: status Done atau progress 100% | Product Owner | Open |
| D5 | Cakupan attachments, comments, dan checklist/subtasks | Product Owner | Open |
| D6 | Strategi optimistic UI dan penanganan konflik | Tech Lead | Open |
| D7 | Format Task ID dan struktur label task | Product Owner | Open |

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN2-Kanban-Board/Sprints/Sprint_1`
- Ticket: `PRD v1.0`
- Open decisions: D1, D2, D3, D4, D5, D6, D7
- Catatan: Tech-docs dan WI-builder belum tersedia di environment ini; file stub dibuat dengan TODO.

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `PRD v1.0` ([prd.md](../../../prd.md)) | New Project | Sprint_1 |
