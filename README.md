# Kanban & Gantt Project Management

> Dashboard manajemen proyek yang menyatukan Kanban untuk mengelola pekerjaan dan Gantt Timeline untuk memonitor jadwal, progress, dan keterlambatan dalam satu sumber data.

- **Status dokumen:** Draft
- **Sumber:** [PRD v1.0](prd.md)
- **Root dokumen:** `/home/ubuntu/taman`

## Overview

Kanban efektif untuk memantau status pekerjaan sehari-hari, tetapi tidak memberikan gambaran utuh tentang timeline, hubungan jadwal antar-task, keterlambatan, dan perbandingan rencana vs realisasi. Sebaliknya, Gantt Chart memberikan gambaran waktu, tetapi kurang praktis untuk pengelolaan pekerjaan harian.

Produk ini menggabungkan keduanya dalam satu sistem:

- **Kanban** menjawab: "Apa yang sedang dikerjakan?"
- **Gantt** menjawab: "Kapan pekerjaan harus selesai?"
- **Plan vs Actual** menjawab: "Apakah pekerjaan berjalan sesuai rencana?"

Pengguna utama:

- **Project Manager** membuat proyek, mengatur timeline, mendistribusikan task, dan mengevaluasi keterlambatan.
- **Team Member** mengerjakan task, memperbarui status dan progress, serta melaporkan kendala.
- **AI Agent** (opsional, Phase 4) menerima task, memperbarui status/progress, dan melaporkan hasil.

## Goals and Non-Goals

### Goals

- Memvisualisasikan seluruh pekerjaan proyek dalam Kanban dan Gantt.
- Memudahkan pemantauan pekerjaan yang terlambat.
- Menampilkan perbandingan rencana dan realisasi.
- Mempermudah perubahan jadwal dan status pekerjaan.
- Memberikan gambaran kondisi proyek secara cepat.

### Non-Goals (Future Enhancements)

Mengacu PRD §16, fitur berikut tidak termasuk MVP:

- Critical Path Analysis, Resource Allocation, Team Workload Visualization.
- Burndown Chart, Velocity Tracking, Sprint Management.
- Multi-Project Dashboard.
- AI Project Assistant, Automatic Delay Prediction, Agent Execution Monitoring.
- Notifikasi email/Telegram atau kanal eksternal lain.
- Drag & drop antar-board.
- Aplikasi mobile native; PRD menetapkan desktop-first responsive design.

### Belum Dijadwalkan

Phase 4 Advanced Workflow (task dependency, milestone, subtask, recurring task, team workload, AI Agent Integration, automated progress reporting) belum dijadwalkan dalam Sprint 1 dan keputusannya ada di Q12.

## Actors and Roles

| Role | Can do | Cannot do |
|---|---|---|
| Project Manager | Membuat proyek; mengatur timeline; membuat dan mendistribusikan task; mengawasi progress; mengevaluasi keterlambatan | Belum ada batasan eksplisit di PRD |
| Team Member | Melihat task yang diberikan; mengubah status pekerjaan; memperbarui progress; melaporkan kendala | Membuat proyek dan mengatur timeline proyek (tidak dinyatakan di PRD) |
| AI Agent (opsional) | Menerima task; memperbarui status; mengirim progress; melaporkan hasil atau kegagalan | Belum termasuk MVP; mekanisme akses dan kontrak integrasi belum ditentukan |

## Scope (MVP)

PRD membagi pengembangan menjadi empat fase. Sprint 1 pada setiap menu memetakan Phase 1–3; Phase 4 belum dijadwalkan dan dicatat sebagai keputusan terbuka.

| Phase | Cakupan | Status dokumen |
|---|---|---|
| Phase 1 — Core Project Management | Project CRUD, Task CRUD, Kanban Board, Drag and Drop, Task Detail, Assignee, Priority, Status, Activity Log | [MN1 Sprint_1](MN1-Project-Overview/Sprints/Sprint_1/README.md), [MN2 Sprint_1](MN2-Kanban-Board/Sprints/Sprint_1/README.md) |
| Phase 2 — Gantt Timeline | Gantt Chart, Day/Week/Month, Planned Start/End, Today Marker, Hover Tooltip, H-berapa, Drag Timeline, Resize Duration, Progress Visualization | [MN3 Sprint_1](MN3-Gantt-Timeline/Sprints/Sprint_1/README.md) |
| Phase 3 — Project Monitoring | Plan vs Actual, Schedule Variance, Progress Variance, Overdue Detection, Project Health, Notification | [MN4 Sprint_1](MN4-Reports-Monitoring/Sprints/Sprint_1/README.md) |
| Phase 4 — Advanced Workflow | Task Dependencies, Milestone, Subtasks, Recurring Tasks, Team Workload, AI Agent Integration, Automated Progress Reporting | Belum dijadwalkan (Q12) |

## Success Metrics

| Metric | Target | How measured |
|---|---|---|
| Task yang memiliki timeline | 100% | Audit data: setiap task aktif memiliki `planned_start_date` dan `planned_end_date` |
| Task dengan informasi progress | 100% | Audit data: field progress terisi pada rentang 0–100% |
| Perubahan status melalui drag & drop | Supported | Uji fungsional Kanban |
| Perubahan jadwal melalui Gantt | Supported | Uji fungsional Gantt |
| Monitoring overdue task | Real-time | Task overdue tampil tanpa refresh manual |
| Sinkronisasi Kanban dan Gantt | Real-time | Perubahan status, progress, dan jadwal tercermin di kedua tampilan |

## High-Level Flow

1. Project Manager membuat proyek dan menetapkan start date serta deadline.
2. Project Manager membuat task, menetapkan assignee, priority, planned start/end, dan progress awal.
3. Team Member memindahkan card di Kanban atau memperbarui progress dari task detail.
4. Gantt menampilkan task bar, progress fill, today marker, dan tooltip H-berapa dari data task yang sama.
5. Monitoring menghitung plan vs actual, schedule variance, progress variance, overdue, project health, dan alert.
6. Setiap perubahan penting tercatat di Activity Log.

## Product Success Definition

Produk dianggap berhasil ketika Project Manager dapat membuka satu halaman dan langsung mengetahui:

1. Apa saja pekerjaan yang sedang berjalan?
2. Siapa yang mengerjakan?
3. Pekerjaan mana yang sudah selesai?
4. Pekerjaan mana yang mengalami keterlambatan?
5. Apakah progress sesuai dengan rencana?
6. Berapa hari tersisa menuju deadline?
7. Apakah keterlambatan satu task berdampak pada task lainnya?

## Menu Map

| Menu | Directory | Purpose |
|---|---|---|
| Project Overview | [MN1-Project-Overview](MN1-Project-Overview/README.md) | Project CRUD, identitas proyek, ringkasan jumlah task, dan overall progress |
| Kanban Board | [MN2-Kanban-Board](MN2-Kanban-Board/README.md) | Task CRUD, board Kanban, drag & drop, task detail, activity log |
| Gantt Timeline | [MN3-Gantt-Timeline](MN3-Gantt-Timeline/README.md) | Visualisasi timeline, tooltip, H-berapa, today marker, drag/resize jadwal |
| Reports & Monitoring | [MN4-Reports-Monitoring](MN4-Reports-Monitoring/README.md) | Plan vs actual, variance, overdue detection, project health, notification |

## Decisions and Open Questions

| ID | Question | Status | Owner |
|---|---|---|---|
| Q1 | ID tiket formal belum tersedia; dokumen ini memakai `PRD v1.0 (prd.md)` | Open | Product Owner |
| Q2 | Tech stack, database, dan target deployment belum ditentukan | Open | Tech Lead |
| Q3 | Model autentikasi/otorisasi dan manajemen user belum dijelaskan | Open | Product Owner |
| Q4 | MVP mendukung satu proyek atau banyak proyek? | Open | Product Owner |
| Q5 | Rumus overall progress proyek: completed/total atau berbobot? | Open | Product Owner |
| Q6 | Ambang dan aturan Project Health (On Track / At Risk / Delayed) | Open | Product Owner |
| Q7 | Definisi baseline planned progress (PRD §7) dan cara menghitungnya per task | Open | Product Owner |
| Q8 | Kanal notifikasi MVP: in-app saja atau termasuk email/Telegram? | Open | Product Owner |
| Q9 | Timezone "tanggal lokal proyek" dan perilaku lintas timezone | Open | Tech Lead |
| Q10 | Cakupan konfigurasi kolom Kanban dan pemetaan kolom ke status | Open | Product Owner |
| Q11 | Aturan perubahan progress saat status berubah (mis. Done menjadi 100%) | Open | Product Owner |
| Q12 | Apakah Phase 4 masuk MVP atau dikerjakan setelah Phase 1–3? | Open | Product Owner |
| Q13 | Aturan pencatatan actual start/end date dan actual duration | Open | Product Owner |
| Q14 | Definisi "completed": status Done atau progress 100%? | Open | Product Owner |
| Q15 | Siapa yang boleh drag & drop dan mengubah jadwal (PM vs assignee)? | Open | Product Owner |
| Q16 | Perilaku saat koneksi terputus atau terjadi konflik update (optimistic UI) | Open | Tech Lead |
| Q17 | Penyimpanan attachment dan batas ukuran file | Open | Tech Lead |
| Q18 | Struktur label task: global, per proyek, atau bebas per task? | Open | Product Owner |

## Tickets

| Ticket | Category | Scope | Status |
|---|---|---|---|
| `PRD v1.0` ([prd.md](prd.md)) | New Project | Kanban, Gantt Timeline, Plan vs Actual, monitoring | Draft |

> Catatan: ID tiket formal belum tersedia (Q1). Semua dokumen turunan merujuk pada `PRD v1.0`.
