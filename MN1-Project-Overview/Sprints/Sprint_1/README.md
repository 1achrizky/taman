# Sprint 1 — Project Overview & Dashboard

## Status

Planned

## Source Ticket

- Ticket: `PRD v1.0` ([prd.md](../../../prd.md))
- Category: New Project

## Goal

Menyediakan Project CRUD dan halaman Overview yang menampilkan identitas proyek, ringkasan jumlah task, dan overall progress dari satu sumber data task.

## Scope

- Project CRUD: create, read, update, delete proyek.
- Field proyek: nama, deskripsi, start date, deadline, status.
- Halaman Overview: nama, deskripsi, start date, dan deadline proyek.
- Counter task: total, completed, in progress, todo, dan overdue.
- Overall progress proyek.
- Empty state ketika proyek belum memiliki task.

## Out of Scope

- Kanban board dan drag & drop (MN2).
- Gantt timeline (MN3).
- Plan vs Actual, variance, Project Health, dan notifikasi (MN4/Phase 3).
- Multi-project dashboard.
- Pengaturan kolom Kanban.
- Integrasi AI Agent.

## Acceptance Criteria

- [ ] Project Manager dapat membuat proyek dengan nama, deskripsi, start date, dan deadline; data tersimpan.
- [ ] Project Manager dapat mengubah proyek; perubahan langsung tampil di halaman Overview.
- [ ] Project Manager dapat menghapus proyek; proyek tidak lagi tampil di daftar proyek.
- [ ] Halaman Overview menampilkan nama, deskripsi, start date, dan deadline proyek yang dipilih.
- [ ] Counter total, completed, in progress, todo, dan overdue dihitung dari data task dan berubah setelah status task berubah.
- [ ] Counter overdue hanya menghitung task yang memenuhi definisi overdue pada D3.
- [ ] Overall progress tampil pada rentang 0–100% menggunakan rumus yang disepakati pada D1.
- [ ] Empty state tampil ketika proyek belum memiliki task.
- [ ] Tidak ada angka dashboard yang di-hardcode; seluruh nilai berasal dari data proyek dan task.

## Dependencies and Risks

| Item | Impact | Mitigation |
|---|---|---|
| Entitas Task dan status dari MN2 | Counter dan progress tidak dapat dihitung tanpa kontrak data task | Sepakati Data Model dan API Contract task sebelum implementasi |
| Rumus overall progress belum ada (D1) | Acceptance progress tidak dapat diverifikasi | Putuskan D1 sebelum development |
| Definisi overdue belum ada (D3) | Counter overdue berisiko tidak konsisten dengan MN4 | Gunakan satu definisi bersama di Data Model |
| Ambiguitas single vs multi project (D4) | Scope Project CRUD dan navigasi proyek | Konfirmasi Q4 sebelum UI flow |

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
| D1 | Rumus overall progress proyek | Product Owner | Open |
| D2 | Field dan lifecycle status proyek | Product Owner | Open |
| D3 | Definisi task overdue untuk counter dashboard | Product Owner | Open |
| D4 | Single project atau multi-project untuk MVP | Product Owner | Open |

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN1-Project-Overview/Sprints/Sprint_1`
- Ticket: `PRD v1.0`
- Open decisions: D1, D2, D3, D4
- Catatan: Tech-docs dan WI-builder belum tersedia di environment ini; file stub dibuat dengan TODO.

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `PRD v1.0` ([prd.md](../../../prd.md)) | New Project | Sprint_1 |
