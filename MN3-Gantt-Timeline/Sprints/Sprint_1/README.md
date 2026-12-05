# Sprint 1 — Gantt Timeline & Schedule Monitoring

## Status

Planned

## Source Ticket

- Ticket: `PRD v1.0` ([prd.md](../../../prd.md))
- Category: New Project

## Goal

Menyediakan Gantt Timeline yang menampilkan planned timeline dan actual progress, today marker, tooltip H-berapa, serta interaksi drag dan resize untuk mengubah jadwal task.

## Scope

- Gantt layout: left panel (Task ID, Task Name, Assignee, Status) dan right panel timeline.
- Time scale: Day, Week, dan Month.
- Task bar sesuai planned start/end dengan progress fill.
- Pembeda visual untuk planned timeline, actual progress, overdue, dan completed.
- Today marker.
- Hover tooltip: task information, plan, progress, deadline H-berapa, dan schedule status.
- Drag move task bar: planned start dan end berubah, durasi tetap.
- Resize start: planned start berubah, planned end tetap.
- Resize end: planned end berubah, planned start tetap.
- Gantt controls: zoom in/out, Today, Fit Project, Day/Week/Month, expand/collapse.
- Penyimpanan perubahan timeline.

## Out of Scope

- Quarter scale sampai keputusan D1.
- Dependency connector dan indikator risiko dependency (Phase 4).
- Milestone (Phase 4).
- Progress handle pada Gantt (opsional di PRD; menunggu D4).
- Critical Path Analysis.
- Task dependency dan fitur Phase 4 lainnya.
- Integrasi AI Agent.
- Notifikasi dan laporan variance (MN4).

## Acceptance Criteria

- [ ] Semua task yang memiliki planned start date dan planned end date tampil sebagai task bar.
- [ ] Posisi dan panjang task bar sesuai planned start date dan planned end date.
- [ ] Pengguna dapat beralih antara skala Day, Week, dan Month; tampilan tanggal menyesuaikan skala.
- [ ] Progress fill pada task bar sesuai dengan nilai progress task.
- [ ] Task overdue dan completed memiliki pembeda visual yang konsisten.
- [ ] Today marker tampil pada tanggal hari ini dan mengikuti tanggal lokal proyek (D5).
- [ ] Hover pada task bar menampilkan tooltip tanpa menggeser layout halaman.
- [ ] Tooltip menampilkan task ID, task name, assignee, status, priority, planned start, planned end, planned duration, planned progress, actual progress, dan actual duration.
- [ ] Tooltip menampilkan actual start date dan estimated completion date untuk task yang sudah dimulai.
- [ ] Tooltip menampilkan H-berapa dengan aturan: deadline 5 hari lagi = H-5, besok = H-1, hari ini = H-0, terlambat 1 hari = H+1, terlambat 5 hari = H+5, dan task completed = Completed.
- [ ] Tooltip menampilkan jumlah hari keterlambatan dan schedule variance untuk task overdue, serta schedule status sesuai aturan yang disepakati pada D2.
- [ ] Drag move menggeser planned start date dan planned end date dengan durasi tetap, lalu tersimpan.
- [ ] Resize start mengubah planned start date tanpa mengubah planned end date, lalu tersimpan.
- [ ] Resize end mengubah planned end date tanpa mengubah planned start date, lalu tersimpan.
- [ ] Perubahan timeline tercermin pada task detail dan Kanban tanpa duplikasi sumber data.
- [ ] Zoom in/out, Today, dan Fit Project bekerja pada timeline.
- [ ] Perubahan timeline tetap tersimpan setelah halaman dimuat ulang.

## Dependencies and Risks

| Item | Impact | Mitigation |
|---|---|---|
| Task dan progress dari MN2 | Gantt tidak dapat menampilkan bar tanpa data yang konsisten | Gunakan Data Model dan API Contract task yang sama |
| Baseline planned progress belum ada (D3) | Progress fill dan tooltip berisiko tidak sesuai rencana | Putuskan D3 sebelum implementasi |
| Schedule status belum didefinisikan (D2) | Tooltip tidak dapat menampilkan status yang konsisten | Putuskan D2 sebelum UI flow |
| Timezone dan awal minggu belum jelas (D5) | Today marker dan H-berapa dapat meleset | Tetapkan aturan tanggal proyek di Data Model |
| Jumlah task besar | Render Gantt lambat | Gunakan virtual rendering sesuai PRD §12 |
| Drag/resize dengan optimistic UI (Q16) | Risiko kehilangan perubahan | Sepakati rollback dan retry di API Contract |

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
| D1 | Apakah Quarter scale termasuk Sprint 1 | Product Owner | Open |
| D2 | Label dan ambang schedule status pada tooltip | Product Owner | Open |
| D3 | Baseline planned progress dan cara menghitungnya | Product Owner | Open |
| D4 | Apakah progress handle masuk Sprint 1 | Product Owner | Open |
| D5 | Timezone proyek dan awal minggu | Tech Lead | Open |
| D6 | Siapa yang boleh drag/resize jadwal | Product Owner | Open |
| D7 | Batas jumlah task untuk mengaktifkan virtual rendering | Tech Lead | Open |

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN3-Gantt-Timeline/Sprints/Sprint_1`
- Ticket: `PRD v1.0`
- Open decisions: D1, D2, D3, D4, D5, D6, D7
- Catatan: Tech-docs dan WI-builder belum tersedia di environment ini; file stub dibuat dengan TODO.

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `PRD v1.0` ([prd.md](../../../prd.md)) | New Project | Sprint_1 |
