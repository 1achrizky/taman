# Gantt Timeline (MN3)

- **Status:** Planned
- **Menu path:** `MN3-Gantt-Timeline`

## Purpose

Menyediakan visualisasi waktu proyek: task bar berdasarkan planned start/end, progress aktual, today marker, tooltip H-berapa, serta interaksi drag dan resize untuk mengubah jadwal. Gantt membaca data task yang sama dengan Kanban.

## Users and Roles

| Role | Can do |
|---|---|
| Project Manager | Melihat timeline; menggeser task bar; mengubah durasi melalui resize; mengatur skala waktu |
| Team Member | Melihat timeline; interaksi drag/resize mengikuti keputusan izin (Q-MN3-2) |
| AI Agent | Tidak termasuk Sprint 1; integrasi opsional Phase 4 |

## Features

| Feature | Description | Status |
|---|---|---|
| Gantt layout | Left panel (Task ID, Task Name, Assignee, Status) dan right panel timeline | Planned |
| Time scale | Day, Week, Month; Quarter menunggu keputusan Q-MN3-1 | Planned |
| Task bar | Bar horizontal sesuai planned start/end dan progress fill | Planned |
| Bar states | Membedakan planned timeline, actual progress, overdue, dan completed | Planned |
| Milestone | Marker milestone pada timeline | Open — Phase 4 |
| Today marker | Garis vertikal tanggal hari ini | Planned |
| Hover tooltip | Task info, plan, progress, deadline H-berapa, schedule variance, schedule status | Planned |
| Drag move | Menggeser seluruh bar; start dan end berubah, durasi tetap | Planned |
| Resize start | Mengubah planned start date; end tetap | Planned |
| Resize end | Mengubah planned end date; start tetap | Planned |
| Gantt controls | Zoom in/out, Today, Fit Project, Day/Week/Month, expand/collapse | Planned |
| Dependency connector | Garis penghubung antar-task dan indikator risiko | Open — Phase 4 |
| Progress handle | Mengubah progress langsung dari Gantt | Open — opsional di PRD |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Gantt chart, skala waktu, task bar, today marker, tooltip H-berapa, drag dan resize jadwal | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN3-1 | Apakah Quarter termasuk Sprint 1? (PRD §6.1 menyebut Quarter; Phase 2 hanya Day/Week/Month) | Open |
| Q-MN3-2 | Siapa yang boleh drag/resize jadwal? (mengacu Q15 di root) | Open |
| Q-MN3-3 | Baseline planned progress dan cara menghitungnya (mengacu Q7) | Open |
| Q-MN3-4 | Label dan ambang schedule status pada tooltip (mis. On Track, Behind Schedule) | Open |
| Q-MN3-5 | Apakah dependency dan milestone masuk MVP? (mengacu Q12) | Open |
| Q-MN3-6 | Awal minggu (Senin/Minggu) dan timezone proyek (mengacu Q9) | Open |
| Q-MN3-7 | Batas jumlah task sebelum virtual rendering diaktifkan | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `PRD v1.0` ([prd.md](../prd.md)) | New Project | Sprint_1 |
