# Reports & Monitoring (MN4)

- **Status:** Planned
- **Menu path:** `MN4-Reports-Monitoring`

## Purpose

Membandingkan rencana dan realisasi pekerjaan, menghitung variance, mendeteksi task overdue, menentukan Project Health, dan menampilkan alert. Menu ini menyediakan data monitoring yang juga ditampilkan pada dashboard Overview.

## Users and Roles

| Role | Can do |
|---|---|
| Project Manager | Melihat Plan vs Actual, variance, overdue, project health, dan alert; mengevaluasi keterlambatan |
| Team Member | Melihat laporan dan alert (cakupan visibilitas belum ditentukan — Q-MN4-5) |
| AI Agent | Tidak termasuk Sprint 1; integrasi opsional Phase 4 |

## Features

| Feature | Description | Status |
|---|---|---|
| Plan vs Actual | Perbandingan planned vs actual start/end, duration, dan progress per task | Planned |
| Schedule Variance | Selisih waktu penyelesaian rencana dan estimasi penyelesaian aktual | Planned |
| Progress Variance | `Actual Progress - Planned Progress` | Planned — baseline menunggu Q-MN4-1 |
| Overdue detection | Identifikasi task yang melewati deadline dan belum selesai | Planned |
| Project health | Indikator On Track / At Risk / Delayed untuk proyek | Planned — aturan menunggu Q-MN4-2 |
| Notification & alerts | Indikator H-3, H-1, H-0, H+1, dan Blocked | Planned — kanal menunggu Q-MN4-3 |
| Reports filters | Filter assignee, status, priority, labels, date range, overdue, completed, in progress | Planned |
| Kanal notifikasi eksternal | Email, Telegram, atau aplikasi komunikasi lain | Open — di luar Sprint 1 |
| Dependency delay alert | Alert ketika keterlambatan task memengaruhi successor | Open — Phase 4 |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Plan vs Actual, schedule variance, progress variance, overdue detection, project health, dan alert in-app | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN4-1 | Definisi baseline planned progress (mengacu Q7 di root) | Open |
| Q-MN4-2 | Ambang dan aturan Project Health serta schedule status (mengacu Q6) | Open |
| Q-MN4-3 | Kanal notifikasi MVP: in-app saja atau termasuk email/Telegram? (mengacu Q8) | Open |
| Q-MN4-4 | Perilaku alert: read/unread, deduplikasi, dan frekuensi pengiriman | Open |
| Q-MN4-5 | Apakah Team Member melihat laporan seluruh proyek atau hanya task miliknya? | Open |
| Q-MN4-6 | Timezone perhitungan H-berapa dan overdue (mengacu Q9) | Open |
| Q-MN4-7 | Definisi actual start/end date dan actual duration (mengacu Q13) | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `PRD v1.0` ([prd.md](../prd.md)) | New Project | Sprint_1 |
