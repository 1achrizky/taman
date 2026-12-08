# UI Flow — Sprint 1 (Project Overview)

## Daftar Proyek
- **Role:** Project Manager, Team Member
- **Entry point:** Menu Project Overview (`/projects`)
- **Steps:**
  1. Pengguna membuka halaman daftar proyek.
  2. Sistem memuat daftar proyek (`GET /api/v1/projects`).
  3. Pengguna memilih proyek untuk membuka Overview, atau (PM) memilih aksi buat proyek.
- **States:** loading / empty (belum ada proyek) / error / success
- **API:** `GET /api/v1/projects` (lihat API_Contract.md)

## Buat Proyek
- **Role:** Project Manager
- **Entry point:** Tombol "Buat Proyek" pada daftar proyek
- **Steps:**
  1. PM membuka form proyek.
  2. PM mengisi nama, deskripsi, start date, deadline, status (default sesuai D2).
  3. PM menyimpan.
  4. Sistem memvalidasi field wajib dan format tanggal, lalu membuat proyek.
  5. Sistem mengarahkan ke halaman Overview proyek yang baru dibuat.
- **States:** loading (submit) / validation error / error / success
- **API:** `POST /api/v1/projects` (lihat API_Contract.md)

## Ubah Proyek
- **Role:** Project Manager
- **Entry point:** Tombol "Edit" pada halaman Overview proyek
- **Steps:**
  1. PM membuka form edit dengan data proyek saat ini.
  2. PM mengubah field dan menyimpan.
  3. Sistem memvalidasi dan menyimpan perubahan.
  4. Halaman Overview menampilkan data terbaru.
- **States:** loading / validation error / error / success
- **API:** `GET /api/v1/projects/:projectId`, `PUT /api/v1/projects/:projectId` (lihat API_Contract.md)

## Hapus Proyek
- **Role:** Project Manager
- **Entry point:** Tombol "Hapus" pada halaman Overview/detail proyek
- **Steps:**
  1. PM memilih hapus proyek.
  2. Sistem menampilkan konfirmasi.
  3. PM mengonfirmasi.
  4. Sistem menghapus proyek (dan data terkait sesuai kebijakan D2/migrasi).
  5. Sistem kembali ke daftar proyek; proyek tidak lagi tampil.
- **States:** loading / error / success
- **API:** `DELETE /api/v1/projects/:projectId` (lihat API_Contract.md)

## Lihat Overview Proyek
- **Role:** Project Manager, Team Member
- **Entry point:** Pilih proyek dari daftar proyek / navigasi langsung ke `/projects/:projectId`
- **Steps:**
  1. Pengguna membuka halaman Overview proyek.
  2. Sistem memuat identitas proyek dan ringkasan task (`GET /api/v1/projects/:projectId/overview`).
  3. Sistem menampilkan nama, deskripsi, start date, deadline, counter task (total/completed/in_progress/todo/overdue), overall progress, dan project health (dari MN4; placeholder jika belum tersedia).
  4. Jika proyek belum memiliki task, sistem menampilkan empty state pada area ringkasan task.
- **States:** loading / empty (belum ada task) / error / success
- **API:** `GET /api/v1/projects/:projectId/overview` (lihat API_Contract.md)

## Catatan UX / Edge Cases
- Counter overdue hanya menghitung task yang memenuhi definisi overdue (D3) dan belum completed.
- Overall progress ditampilkan 0–100% dengan rumus sesuai D1; saat belum ada task, tampilkan 0% atau state "Belum ada task" (sesuai keputusan implementasi, tidak hardcode angka palsu).
- Project health pada Overview bersumber dari perhitungan MN4; jika layanan monitoring belum aktif, tampilkan status "Belum tersedia" tanpa menghalangi informasi proyek.
- Visibilitas proyek untuk Team Member mengikuti D4/Q-MN1-2 (belum diputuskan).
