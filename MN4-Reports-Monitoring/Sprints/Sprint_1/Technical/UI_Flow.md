# UI Flow — Sprint 1 (Reports & Monitoring)

## Buka Laporan Plan vs Actual
- **Role:** Project Manager, Team Member (visibilitas TBD D7)
- **Entry point:** Menu Reports & Monitoring (`/projects/:projectId/reports`)
- **Steps:**
  1. Pengguna membuka halaman laporan.
  2. Sistem memuat ringkasan project health dan tabel Plan vs Actual (`GET /api/v1/projects/:projectId/reports/plan-vs-actual`).
  3. Sistem menampilkan per task: planned/actual start/end, planned/actual duration, planned/actual progress, schedule variance, progress variance, status overdue.
  4. Pengguna dapat menerapkan filter (assignee, status, priority, labels, date range, overdue, completed, in progress).
- **States:** loading / empty (tidak ada task) / error / success
- **API:** `GET /api/v1/projects/:projectId/reports/plan-vs-actual` (lihat API_Contract.md)

## Lihat Project Health
- **Role:** Project Manager, Team Member
- **Entry point:** Kartu health pada halaman Reports / Dashboard Overview (MN1)
- **Steps:**
  1. Sistem memuat health proyek (`GET /api/v1/projects/:projectId/health`).
  2. Sistem menampilkan status `On Track` / `At Risk` / `Delayed` dan metrik pendukung (overdue count, avg progress variance, dsb. sesuai D2).
  3. Nilai yang sama digunakan oleh Overview MN1.
- **States:** loading / error / success
- **API:** `GET /api/v1/projects/:projectId/health` (lihat API_Contract.md)

## Lihat Daftar Overdue
- **Role:** Project Manager, Team Member (visibilitas TBD D7)
- **Entry point:** Filter "Overdue" di Reports / kartu overdue
- **Steps:**
  1. Pengguna memilih filter overdue.
  2. Sistem memuat task overdue (`GET /api/v1/projects/:projectId/reports/overdue`).
  3. Sistem menampilkan task yang melewati deadline, belum completed, beserta hari terlambat.
- **States:** loading / empty (tidak ada overdue) / error / success
- **API:** `GET /api/v1/projects/:projectId/reports/overdue` (lihat API_Contract.md)

## Lihat Notifikasi / Alert In-App
- **Role:** Project Manager, Team Member (visibilitas TBD D7)
- **Entry point:** Panel lonceng/notifikasi
- **Steps:**
  1. Pengguna membuka panel notifikasi.
  2. Sistem memuat alert aktif (`GET /api/v1/projects/:projectId/alerts`).
  3. Sistem menampilkan alert H-3, H-1, H-0, H+1, dan Blocked.
  4. Pengguna menandai alert sebagai dibaca (jika perilaku read/unread dipilih, D4).
- **States:** loading / empty (tidak ada alert) / error / success
- **API:** `GET /api/v1/projects/:projectId/alerts`, `PATCH /api/v1/alerts/:alertId/read` (lihat API_Contract.md)

## Catatan UX / Edge Cases
- Kanal notifikasi hanya in-app untuk MVP (final D4); email/Telegram di luar scope.
- Planned Progress baseline wajib sesuai D1; jangan tampilkan angka baseline palsu jika belum dihitung.
- Task completed tidak ditampilkan sebagai overdue.
- H-berapa/overdue dihitung berdasarkan tanggal lokal proyek (D5).
- Deduplikasi/frekuensi alert TBD (D4).
