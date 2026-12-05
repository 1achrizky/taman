# Project Overview (MN1)

- **Status:** Planned
- **Menu path:** `MN1-Project-Overview`

## Purpose

Menyediakan halaman utama proyek (tab Overview) untuk melihat identitas proyek, ringkasan jumlah task, dan overall progress. Menu ini juga menjadi titik masuk Project CRUD.

Project Health ditampilkan di Overview, tetapi perhitungannya dimiliki oleh menu Reports & Monitoring (Phase 3, MN4).

## Users and Roles

| Role | Can do |
|---|---|
| Project Manager | Membuat, mengubah, dan menghapus proyek; menetapkan start date dan deadline; melihat ringkasan proyek |
| Team Member | Melihat ringkasan proyek (cakupan visibilitas per anggota belum ditentukan — Q-MN1-3) |
| AI Agent | Tidak termasuk Sprint 1; integrasi opsional Phase 4 |

## Features

| Feature | Description | Status |
|---|---|---|
| Project CRUD | Membuat, membaca, mengubah, dan menghapus proyek (nama, deskripsi, start date, deadline, status) | Planned |
| Project identity | Menampilkan nama, deskripsi, start date, dan deadline proyek | Planned |
| Task counters | Menampilkan total task, completed, in progress, todo, dan overdue | Planned |
| Overall progress | Menampilkan persentase progress proyek | Planned — rumus menunggu Q-MN1-1 |
| Empty state | Tampilan saat proyek belum memiliki task | Planned |
| Project health | Indikator On Track / At Risk / Delayed pada dashboard | Planned — Phase 3, dikerjakan di MN4 |

## Sprint Index

| Sprint | Goal | Status | Path |
|---|---|---|---|
| Sprint_1 | Project CRUD, identitas proyek, ringkasan jumlah task, dan overall progress | Planned | [Sprint_1](Sprints/Sprint_1/README.md) |

## Open Questions

| ID | Question | Status |
|---|---|---|
| Q-MN1-1 | Rumus overall progress proyek (mengacu Q5 di root) | Open |
| Q-MN1-2 | Apakah Team Member melihat seluruh proyek atau hanya task miliknya? | Open |
| Q-MN1-3 | Apakah MVP mendukung banyak proyek atau satu proyek aktif? (mengacu Q4) | Open |
| Q-MN1-4 | Definisi status proyek (mis. active, archived) belum dijelaskan | Open |
| Q-MN1-5 | Aturan dasar penghitungan task overdue untuk counter dashboard | Open |

## Tickets

| Ticket | Category | Sprint |
|---|---|---|
| `PRD v1.0` ([prd.md](../prd.md)) | New Project | Sprint_1 |
