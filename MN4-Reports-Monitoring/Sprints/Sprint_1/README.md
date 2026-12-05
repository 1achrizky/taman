# Sprint 1 — Plan vs Actual & Monitoring

## Status

Planned

## Source Ticket

- Ticket: `PRD v1.0` ([prd.md](../../../prd.md))
- Category: New Project

## Goal

Menyediakan laporan Plan vs Actual, perhitungan variance, deteksi overdue, Project Health, dan alert in-app agar Project Manager dapat mengevaluasi apakah pekerjaan berjalan sesuai rencana.

## Scope

- Plan vs Actual per task: planned start/end, actual start/end, planned/actual duration, planned/actual progress.
- Schedule Variance.
- Progress Variance: `Actual Progress - Planned Progress`.
- Overdue detection.
- Project Health: On Track, At Risk, Delayed.
- Notifikasi dan alert in-app: H-3, H-1, H-0, H+1, dan Blocked.
- Reports filters: assignee, status, priority, labels, date range, overdue, completed, in progress.
- Integrasi nilai Project Health ke dashboard Overview.

## Out of Scope

- Notifikasi email, Telegram, atau kanal eksternal lain.
- Critical Path Analysis.
- Burndown Chart dan Velocity Tracking.
- AI Project Assistant dan Automatic Delay Prediction.
- Automated Progress Reporting.
- Dependency delay alert (Phase 4).
- Perubahan data task; menu ini membaca data dari MN1–MN3.

## Acceptance Criteria

- [ ] Laporan Plan vs Actual menampilkan planned start, planned end, actual start, actual end, planned duration, actual duration, planned progress, dan actual progress per task.
- [ ] Schedule Variance dihitung dan ditampilkan untuk setiap task yang memiliki data rencana dan aktual.
- [ ] Progress Variance dihitung sebagai `Actual Progress - Planned Progress` dan menampilkan tanda positif atau negatif yang benar.
- [ ] Planned Progress dihitung menggunakan baseline yang disepakati pada D1, bukan sekadar perbandingan tanggal mulai dan deadline.
- [ ] Project Health menampilkan salah satu dari On Track, At Risk, atau Delayed sesuai aturan pada D2.
- [ ] Nilai Project Health yang sama tampil pada dashboard Overview.
- [ ] Task dianggap overdue ketika memenuhi definisi pada D3 dan belum berstatus completed.
- [ ] Task completed tidak ditampilkan sebagai overdue.
- [ ] Alert H-3 tampil untuk task yang deadlinenya 3 hari lagi; H-1 untuk besok; H-0 untuk hari ini; H+1 untuk task yang terlambat 1 hari.
- [ ] Alert Blocked tampil untuk task berstatus Blocked.
- [ ] Filter assignee, status, priority, labels, date range, overdue, completed, dan in progress memfilter data laporan.
- [ ] Semua metrik dihitung dari sumber data task yang sama dengan Kanban dan Gantt; tidak ada duplikasi data.
- [ ] Perhitungan H-berapa dan overdue menggunakan tanggal lokal proyek (D5).

## Dependencies and Risks

| Item | Impact | Mitigation |
|---|---|---|
| Task, progress, dan timeline dari MN2–MN3 | Laporan tidak dapat dihitung tanpa data yang konsisten | Gunakan satu Data Model dan API Contract task |
| Baseline planned progress belum ada (D1) | Progress Variance tidak dapat diverifikasi | Putuskan D1 sebelum development |
| Aturan Project Health dan schedule status belum ada (D2) | Health tidak konsisten dengan Gantt tooltip | Gunakan satu definisi bersama |
| Definisi overdue belum ada (D3) | Overdue dapat berbeda antara dashboard, Gantt, dan laporan | Tetapkan satu definisi di Data Model |
| Kanal notifikasi belum diputuskan (D4) | Scope alert dan infrastruktur tidak jelas | Putuskan D4 sebelum UI flow |
| Actual start/end date belum didefinisikan (Q13) | Schedule Variance tidak akurat | Definisikan aturan pencatatan aktual |
| Timezone proyek belum jelas (D5) | H-berapa dan overdue dapat meleset | Tetapkan aturan tanggal proyek |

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
| D1 | Definisi dan rumus baseline planned progress | Product Owner | Open |
| D2 | Ambang Project Health dan label schedule status | Product Owner | Open |
| D3 | Definisi overdue yang berlaku di seluruh aplikasi | Product Owner | Open |
| D4 | Kanal notifikasi MVP dan perilaku alert | Product Owner | Open |
| D5 | Timezone proyek dan tanggal lokal | Tech Lead | Open |
| D6 | Aturan actual start/end date dan actual duration | Product Owner | Open |
| D7 | Visibilitas laporan untuk Team Member | Product Owner | Open |

## Handoff

- Next: Tech-docs, lalu WI-builder
- Sprint path: `MN4-Reports-Monitoring/Sprints/Sprint_1`
- Ticket: `PRD v1.0`
- Open decisions: D1, D2, D3, D4, D5, D6, D7
- Catatan: Tech-docs dan WI-builder belum tersedia di environment ini; file stub dibuat dengan TODO.

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `PRD v1.0` ([prd.md](../../../prd.md)) | New Project | Sprint_1 |
