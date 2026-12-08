# UI Flow — Sprint 1 (Kanban Board)

## Buka Kanban Board
- **Role:** Project Manager, Team Member
- **Entry point:** Tab/menu Kanban pada proyek (`/projects/:projectId/board`)
- **Steps:**
  1. Pengguna membuka Kanban board proyek.
  2. Sistem memuat board (kolom default) dan task (`GET /api/v1/projects/:projectId/board`).
  3. Sistem menampilkan 7 kolom: Backlog, Todo, Ready, In Progress, Review, Blocked, Done.
  4. Setiap card menampilkan Task ID, title, assignee, priority, start date, due date, progress, labels, status indicator.
- **States:** loading / empty (belum ada task) / error / success
- **API:** `GET /api/v1/projects/:projectId/board` (lihat API_Contract.md)

## Buat Task
- **Role:** Project Manager (Team Member TBD, D2)
- **Entry point:** Tombol "Buat Task" pada board / kolom
- **Steps:**
  1. Pengguna membuka form task.
  2. Mengisi field inti: title, description, assignee, priority, status/kolom, planned start date, planned end date, progress, estimated duration, labels.
  3. Sistem memvalidasi field wajib.
  4. Sistem membuat task dan menampilkan card pada kolom sesuai status.
- **States:** loading (submit) / validation error / error / success
- **API:** `POST /api/v1/projects/:projectId/tasks` (lihat API_Contract.md)

## Ubah Task (dari Task Detail)
- **Role:** Project Manager, Team Member (sesuai izin D2)
- **Entry point:** Klik card task → panel/modal Task Detail
- **Steps:**
  1. Pengguna klik card; sistem memuat detail task.
  2. Pengguna mengubah field (title, description, assignee, priority, status, planned start/end, estimated/actual duration, progress, labels).
  3. Pengguna menyimpan.
  4. Sistem menyimpan perubahan, mencatat activity log, dan memperbarui card.
- **States:** loading / validation error / error / success
- **API:** `GET /api/v1/tasks/:taskId`, `PUT /api/v1/tasks/:taskId` (lihat API_Contract.md)

## Hapus Task
- **Role:** Project Manager (TBD D2)
- **Entry point:** Aksi hapus pada Task Detail
- **Steps:**
  1. Pengguna memilih hapus task.
  2. Sistem meminta konfirmasi.
  3. Pengguna mengonfirmasi; sistem menghapus task.
  4. Card hilang dari board.
- **States:** loading / error / success
- **API:** `DELETE /api/v1/tasks/:taskId` (lihat API_Contract.md)

## Drag & Drop Antar Kolom (Ubah Status)
- **Role:** Project Manager, Team Member (sesuai izin D2)
- **Entry point:** Drag card pada board
- **Steps:**
  1. Pengguna drag card dari kolom sumber ke kolom tujuan.
  2. UI memindahkan card secara optimistik (strategi D6).
  3. Sistem mengirim perubahan status + posisi (`PATCH /api/v1/tasks/:taskId/move`).
  4. Sistem menyimpan status baru, timestamp, urutan, dan membuat activity log.
  5. Jika gagal, UI rollback card ke posisi semula dan menampilkan error.
- **States:** optimistic success / rollback on error
- **API:** `PATCH /api/v1/tasks/:taskId/move` (lihat API_Contract.md)

## Drag & Drop Antar Posisi (Dalam Kolom)
- **Role:** Project Manager, Team Member (sesuai izin D2)
- **Entry point:** Drag card di dalam kolom yang sama
- **Steps:**
  1. Pengguna menggeser card ke posisi baru dalam kolom.
  2. UI memperbarui urutan secara optimistik.
  3. Sistem menyimpan urutan (`PATCH /api/v1/tasks/:taskId/move` dengan status sama, `position` baru).
  4. Urutan tetap sama setelah reload.
- **States:** optimistic success / rollback on error
- **API:** `PATCH /api/v1/tasks/:taskId/move` (lihat API_Contract.md)

## Update Progress
- **Role:** Project Manager, Team Member (sesuai izin D2)
- **Entry point:** Input/slider progress pada Task Detail (atau quick action card)
- **Steps:**
  1. Pengguna mengubah nilai progress (0–100).
  2. Sistem memvalidasi rentang.
  3. Sistem menyimpan progress dan mencatat activity log.
  4. Card menampilkan progress terbaru.
- **States:** loading / validation error / error / success
- **API:** `PATCH /api/v1/tasks/:taskId/progress` (atau via `PUT /api/v1/tasks/:taskId`) (lihat API_Contract.md)

## Search, Filter, Sort, Group
- **Role:** Project Manager, Team Member
- **Entry point:** Toolbar Kanban board
- **Steps:**
  1. Pengguna mengetik kata kunci search atau memilih filter (assignee/status/priority/labels/date range/overdue/completed/in progress), sort (deadline), atau group by (assignee/priority).
  2. UI mengirim parameter query ke endpoint board/list.
  3. Sistem mengembalikan task yang sesuai; board menampilkan hasil.
- **States:** loading / empty (tidak ada hasil) / error / success
- **API:** `GET /api/v1/projects/:projectId/board` dengan query params (lihat API_Contract.md)

## Lihat Activity History Task
- **Role:** Project Manager, Team Member
- **Entry point:** Tab/section "Activity" pada Task Detail
- **Steps:**
  1. Pengguna membuka Task Detail.
  2. Sistem memuat activity log task.
  3. Sistem menampilkan actor, action, nilai lama, nilai baru, timestamp.
- **States:** loading / empty / error / success
- **API:** `GET /api/v1/tasks/:taskId/activities` (lihat API_Contract.md)

## Catatan UX / Edge Cases
- Konfigurasi kolom oleh PM di luar scope Sprint 1 (D1); 7 kolom default fixed.
- Attachments, comments, checklist/subtasks di luar scope Sprint 1 (D5).
- Jika `status=done`, aturan auto-set progress ke 100% TBD (D3/D4).
- Konflik update/optimistic UI: saat server menolak (versi konflik), tampilkan error dan rollback (D6).
- Task tanpa planned date: PRD mewajibkan planned start/end; form harus memvalidasi.
