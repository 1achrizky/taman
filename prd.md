PRODUCT REQUIREMENTS DOCUMENT (PRD)

Project Management – Kanban & Gantt Timeline

Product Type: Project Management System
Document Version: 1.0
Status: Draft
Priority: High

---

1. Product Overview

1.1 Background

Dalam pengelolaan proyek, Kanban saja belum cukup untuk memberikan gambaran menyeluruh mengenai kondisi proyek.

Kanban membantu memonitor status pekerjaan, tetapi kurang optimal untuk melihat:

- Timeline keseluruhan proyek.
- Hubungan jadwal antar-task.
- Keterlambatan pekerjaan.
- Perbandingan antara rencana dan realisasi.
- Progress proyek secara keseluruhan.

Sebaliknya, Gantt Chart memberikan gambaran waktu, tetapi kurang praktis untuk mengelola pekerjaan sehari-hari.

Diperlukan sebuah aplikasi yang menggabungkan Kanban dan Gantt Timeline dalam satu sistem yang saling terintegrasi.

1.2 Product Vision

Membangun project management dashboard yang memungkinkan pengguna mengelola task, memonitor timeline, dan mengukur progress proyek secara visual dan real-time.

Prinsip utama:

1. Kanban sebagai pusat pengelolaan pekerjaan.
2. Gantt sebagai pusat visualisasi waktu.
3. Plan vs Progress sebagai alat monitoring.
4. Drag and Drop sebagai interaksi utama.
5. Informasi task dapat diakses melalui hover tanpa membuka halaman detail.

---

2. Goals & Objectives

Primary Goals

- Memvisualisasikan seluruh pekerjaan proyek dalam Kanban dan Gantt.
- Memudahkan pemantauan pekerjaan yang terlambat.
- Menampilkan perbandingan rencana dan realisasi.
- Mempermudah perubahan jadwal dan status pekerjaan.
- Memberikan gambaran kondisi proyek secara cepat.

Success Metrics

Metric| Target
Task yang memiliki timeline| 100%
Task dengan informasi progress| 100%
Perubahan status melalui drag & drop| Supported
Perubahan jadwal melalui Gantt| Supported
Monitoring overdue task| Real-time
Sinkronisasi Kanban dan Gantt| Real-time

---

3. User Roles

3.1 Project Manager

- Membuat proyek.
- Mengatur timeline.
- Membuat dan mendistribusikan task.
- Mengawasi progress.
- Melakukan evaluasi keterlambatan.

3.2 Team Member

- Melihat task yang diberikan.
- Mengubah status pekerjaan.
- Memperbarui progress.
- Melaporkan kendala.

3.3 AI Agent (Optional Integration)

- Menerima task.
- Memperbarui status pekerjaan.
- Mengirimkan progress.
- Melaporkan hasil pekerjaan.
- Mengirimkan informasi ketika pekerjaan selesai atau mengalami kegagalan.

---

4. Core Features

4.1 Project Dashboard

Dashboard menjadi halaman utama untuk melihat kondisi proyek.

Informasi yang ditampilkan:

- Project Name.
- Project Description.
- Project Start Date.
- Project Deadline.
- Total Tasks.
- Completed Tasks.
- In Progress Tasks.
- Overdue Tasks.
- Overall Progress.
- Project Health.

Contoh:

Information| Value
Project| School Management System
Start Date| 01 December
Deadline| 30 December
Total Tasks| 40
Completed| 18
In Progress| 12
Todo| 10
Overdue| 3
Progress| 45%

Project Health:

- 🟢 On Track
- 🟡 At Risk
- 🔴 Delayed

---

5. Kanban Board

5.1 Board Structure

Default columns:

1. Backlog
2. Todo
3. Ready
4. In Progress
5. Review
6. Blocked
7. Done

Kolom dapat dikonfigurasi oleh Project Manager.

5.2 Task Card

Setiap card menampilkan:

- Task ID.
- Task Title.
- Assignee.
- Priority.
- Start Date.
- Due Date.
- Progress.
- Labels.
- Status Indicator.

Contoh:

TASK-001
Implement Authentication

Priority: High
Assignee: Backend Developer
Progress: 65%
Start: 05 Dec
Due: 08 Dec

5.3 Drag and Drop

Pengguna dapat melakukan:

A. Antar-Column

- Memindahkan task dari Todo ke In Progress.
- Memindahkan task ke Review.
- Memindahkan task ke Done.

Ketika task dipindahkan:

- Status otomatis berubah.
- Activity log dibuat.
- Timestamp perubahan disimpan.
- Progress diperbarui sesuai aturan status jika diperlukan.

B. Antar-Position

- Mengubah urutan task dalam satu kolom.
- Mengatur prioritas pekerjaan melalui urutan card.

C. Antar-Board
Opsional untuk pengembangan berikutnya.

5.4 Task Detail

Ketika card diklik, tampilkan detail task.

Informasi:

- Title.
- Description.
- Assignee.
- Priority.
- Status.
- Start Date.
- Due Date.
- Estimated Duration.
- Actual Duration.
- Progress.
- Dependencies.
- Checklist/Subtasks.
- Attachments.
- Comments.
- Activity History.

---

6. Gantt Timeline

Gantt merupakan fitur utama untuk monitoring jadwal proyek.

6.1 Layout

Gantt memiliki dua bagian:

Left Panel

- Task ID.
- Task Name.
- Assignee.
- Status.

Right Panel

- Timeline.
- Date Scale.
- Task Bars.
- Progress Indicator.
- Today Marker.

Time scale:

- Day.
- Week.
- Month.
- Quarter.

6.2 Timeline Visualization

Setiap task direpresentasikan sebagai horizontal bar.

Contoh:

TASK                         DECEMBER

Authentication  ████████░░
Database        ░░████████
Dashboard          ████████
API Integration       ████████
Testing                   ████████

Visualisasi bar harus membedakan:

- Planned Timeline.
- Actual Progress.
- Overdue.
- Completed.
- Milestone.

Progress ditampilkan sebagai bagian terisi dari task bar.

Contoh:

Planned Duration: 5 Days
Actual Progress: 60%

Task bar menunjukkan keseluruhan durasi rencana, sedangkan bagian terisi menunjukkan progress aktual.

6.3 Gantt Hover Interaction

Ketika pengguna mengarahkan cursor ke task bar, tampilkan floating tooltip.

Tooltip harus memberikan informasi tanpa perlu membuka task detail.

Informasi tooltip:

Task Information

- Task ID.
- Task Name.
- Assignee.
- Status.
- Priority.

Plan

- Planned Start Date.
- Planned End Date.
- Planned Duration.
- Planned Progress.

Progress

- Actual Progress.
- Actual Start Date.
- Estimated Completion Date.

Schedule Monitoring

- H-berapa menuju deadline.
- Jumlah hari keterlambatan.
- Schedule Variance.

Contoh tooltip:

┌─────────────────────────────────┐
│ TASK-001                        │
│ Implement Authentication        │
├─────────────────────────────────┤
│ Assignee : Backend Developer    │
│ Status   : In Progress           │
│ Priority : High                  │
├─────────────────────────────────┤
│ PLAN                            │
│ Start    : 05 Dec 2026           │
│ Deadline : 10 Dec 2026           │
│ Duration : 5 Days                │
├─────────────────────────────────┤
│ PROGRESS                        │
│ Progress : 60%                   │
│ Actual   : 3 Days                 │
│ ████████████░░░░░░ 60%           │
├─────────────────────────────────┤
│ DEADLINE                        │
│ H-5 menuju deadline              │
│ Schedule: On Track               │
└─────────────────────────────────┘

H-berapa Calculation

Sistem menghitung selisih tanggal hari ini dengan deadline.

Condition| Display
Deadline masih 5 hari| H-5
Deadline besok| H-1
Deadline hari ini| H-0
Terlambat 1 hari| H+1
Terlambat 5 hari| H+5
Completed| Completed

Perhitungan menggunakan tanggal lokal proyek.

6.4 Gantt Drag and Drop

Pengguna dapat mengubah timeline secara langsung.

A. Move Task

Drag seluruh task bar ke kiri atau kanan.

Efek:

- Planned Start Date berubah.
- Planned End Date berubah.
- Duration tetap.

B. Resize Start

Drag sisi kiri task bar.

Efek:

- Planned Start Date berubah.
- Planned End Date tetap.

C. Resize End

Drag sisi kanan task bar.

Efek:

- Planned End Date berubah.
- Planned Start Date tetap.

D. Progress Update

Progress dapat diperbarui melalui:

- Task Detail.
- Kanban.
- Progress handle pada Gantt (opsional).

Semua perubahan harus tersinkronisasi.

6.5 Today Marker

Gantt harus memiliki garis vertikal yang menunjukkan tanggal hari ini.

Tujuan:

- Mempermudah identifikasi posisi waktu.
- Membandingkan jadwal dengan kondisi aktual.
- Mengidentifikasi pekerjaan yang sudah melewati deadline.

6.6 Dependency

Task dapat memiliki hubungan ketergantungan.

Contoh:

Database Design → API Development → Frontend Integration → Testing

Jika task sebelumnya mengalami keterlambatan, sistem dapat memberikan indikator risiko terhadap task berikutnya.

Dependency visualization menggunakan connector line pada Gantt.

---

7. Plan vs Actual Monitoring

Fitur ini digunakan untuk membandingkan perencanaan dengan kondisi aktual.

Informasi yang dibandingkan:

Metric| Plan| Actual
Start Date| 05 Dec| 06 Dec
End Date| 10 Dec| Estimated 12 Dec
Duration| 5 Days| 6 Days
Progress| 60%| 40%

Sistem menghitung:

Schedule Variance

Selisih antara waktu penyelesaian yang direncanakan dan estimasi penyelesaian aktual.

Progress Variance

Actual Progress - Planned Progress.

Contoh:

Planned Progress: 60%
Actual Progress: 40%

Progress Variance: -20%.

Status: Behind Schedule.

Catatan: Planned Progress harus dihitung berdasarkan baseline jadwal, bukan sekadar membandingkan tanggal mulai dan deadline secara sederhana.

---

8. Filters & Controls

Pengguna dapat melakukan filter berdasarkan:

- Assignee.
- Status.
- Priority.
- Labels.
- Date Range.
- Overdue.
- Completed.
- In Progress.

Gantt controls:

- Zoom In.
- Zoom Out.
- Today.
- Fit Project.
- Day / Week / Month.
- Expand / Collapse Tasks.

Kanban controls:

- Search Task.
- Group by Assignee.
- Group by Priority.
- Filter Status.
- Sort by Deadline.

---

9. Synchronization Rules

Kanban dan Gantt harus menggunakan satu sumber data task.

Action| Kanban| Gantt
Create Task| New Card| New Bar
Update Status| Column Changes| Status Indicator
Update Progress| Progress Changes| Bar Fill Changes
Update Deadline| Card Updates| Bar Position Changes
Update Assignee| Card Updates| Tooltip Updates
Delete Task| Card Removed| Bar Removed

Semua perubahan harus tercatat dalam Activity Log.

---

10. Notification & Alerts

Sistem memberikan indikator:

- Task mendekati deadline.
- Task overdue.
- Task mengalami keterlambatan.
- Task blocked.
- Task selesai.
- Dependency mengalami keterlambatan.

Contoh aturan notifikasi:

Condition| Alert
H-3| Upcoming Deadline
H-1| Deadline Tomorrow
H-0| Deadline Today
H+1| Overdue
Blocked| Attention Required

Notifikasi dapat dikembangkan ke email, Telegram, atau aplikasi komunikasi lainnya.

---

11. Data Model (Initial)

Project

- id
- name
- description
- start_date
- end_date
- status
- created_at
- updated_at

Task

- id
- project_id
- title
- description
- status
- priority
- assignee_id
- planned_start_date
- planned_end_date
- actual_start_date
- actual_end_date
- progress
- estimated_duration
- created_at
- updated_at

Task Dependency

- id
- predecessor_task_id
- successor_task_id
- dependency_type

Task Activity

- id
- task_id
- actor_id
- action
- old_value
- new_value
- created_at

Task Comment

- id
- task_id
- user_id
- content
- created_at

---

12. Non-Functional Requirements

Performance

- Kanban harus tetap responsif dengan banyak task.
- Gantt menggunakan virtual rendering jika jumlah task besar.
- Drag and Drop harus terasa smooth.
- Tooltip tidak boleh menyebabkan layout shift.
- Perubahan data menggunakan optimistic UI jika memungkinkan.

Usability

- Desktop-first responsive design.
- Interaksi drag and drop intuitif.
- Tooltip memiliki informasi ringkas.
- Warna status konsisten di seluruh aplikasi.

Reliability

- Perubahan timeline harus tersimpan.
- Hindari kehilangan perubahan saat koneksi terputus.
- Activity log harus mencatat perubahan penting.

---

13. UI/UX Direction

Konsep desain:

Modern Project Management Dashboard

Referensi karakteristik:

- Linear: clean task management.
- Jira: project tracking.
- ClickUp: kombinasi task dan timeline.
- Notion: simplicity.

Prinsip desain:

- Minimalist.
- Information Dense.
- Clean Typography.
- Subtle Borders.
- Compact Components.
- Clear Status Indicators.

Layout utama:

┌──────────────────────────────────────────────────────────┐
│ PROJECT NAME                       + New Task  Settings  │
├──────────────────────────────────────────────────────────┤
│ Overview | Kanban | Timeline | Reports                   │
├──────────────────────────────────────────────────────────┤
│                                                          │
│ Total Tasks   Completed   In Progress   Overdue          │
│     40            18           12           3             │
│                                                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│                   KANBAN / GANTT                          │
│                                                          │
│             Main Working Area                            │
│                                                          │
└──────────────────────────────────────────────────────────┘

---

14. MVP Scope

Pengembangan dilakukan bertahap.

Phase 1 – Core Project Management

- Project CRUD.
- Task CRUD.
- Kanban Board.
- Drag and Drop.
- Task Detail.
- Assignee.
- Priority.
- Status.
- Activity Log.

Phase 2 – Gantt Timeline

- Gantt Chart.
- Day / Week / Month.
- Planned Start / End.
- Today Marker.
- Hover Tooltip.
- H-berapa.
- Drag Task Timeline.
- Resize Task Duration.
- Progress Visualization.

Phase 3 – Project Monitoring

- Plan vs Actual.
- Schedule Variance.
- Progress Variance.
- Overdue Detection.
- Project Health.
- Notification.

Phase 4 – Advanced Workflow

- Task Dependencies.
- Milestone.
- Subtasks.
- Recurring Tasks.
- Team Workload.
- AI Agent Integration.
- Automated Progress Reporting.

---

15. Acceptance Criteria

Kanban

- [ ] Pengguna dapat membuat task.
- [ ] Pengguna dapat memindahkan card antar-column.
- [ ] Status berubah otomatis setelah drag and drop.
- [ ] Pengguna dapat mengubah urutan card.
- [ ] Perubahan tersimpan ke database.

Gantt

- [ ] Semua task yang memiliki timeline tampil.
- [ ] Planned Start dan End ditampilkan secara akurat.
- [ ] Progress ditampilkan pada task bar.
- [ ] Hover menampilkan informasi task.
- [ ] Tooltip menampilkan plan dan actual progress.
- [ ] Tooltip menampilkan H-berapa.
- [ ] Task bar dapat digeser.
- [ ] Durasi dapat diubah melalui resize.
- [ ] Today Marker ditampilkan.
- [ ] Perubahan timeline tersimpan.

Synchronization

- [ ] Perubahan status di Kanban tercermin di Gantt.
- [ ] Perubahan progress tercermin di kedua tampilan.
- [ ] Perubahan timeline tercermin di Task Detail.
- [ ] Tidak ada duplikasi sumber data.

---

16. Future Enhancements

Fitur yang dapat dipertimbangkan setelah MVP:

1. Critical Path Analysis.
2. Resource Allocation.
3. Team Workload Visualization.
4. Burndown Chart.
5. Velocity Tracking.
6. Sprint Management.
7. Multi-Project Dashboard.
8. AI Project Assistant.
9. Automatic Delay Prediction.
10. Agent Execution Monitoring.

---

17. Product Success Definition

Produk dianggap berhasil ketika Project Manager dapat membuka satu halaman dan langsung mengetahui:

1. Apa saja pekerjaan yang sedang berjalan?
2. Siapa yang mengerjakan?
3. Pekerjaan mana yang sudah selesai?
4. Pekerjaan mana yang mengalami keterlambatan?
5. Apakah progress sesuai dengan rencana?
6. Berapa hari tersisa menuju deadline?
7. Apakah keterlambatan satu task berdampak pada task lainnya?

Core Principle:

Kanban menjawab: "Apa yang sedang dikerjakan?"

Gantt menjawab: "Kapan pekerjaan harus selesai?"

Plan vs Actual menjawab: "Apakah pekerjaan berjalan sesuai rencana?"

Ketiganya harus terintegrasi dalam satu sistem.
