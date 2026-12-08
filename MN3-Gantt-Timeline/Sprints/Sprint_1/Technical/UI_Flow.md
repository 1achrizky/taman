# UI Flow — Sprint 1 (Gantt Timeline)

## Buka Gantt Timeline
- **Role:** Project Manager, Team Member
- **Entry point:** Tab/menu Gantt pada proyek (`/projects/:projectId/gantt`)
- **Steps:**
  1. Pengguna membuka halaman Gantt.
  2. Sistem memuat task timeline proyek (`GET /api/v1/projects/:projectId/gantt?scale=week`).
  3. Sistem menampilkan left panel (Task ID, Task Name, Assignee, Status) dan right panel timeline.
  4. Sistem menampilkan task bar sesuai planned start/end, progress fill, dan today marker.
- **States:** loading / empty (tidak ada task berjadwal) / error / success
- **API:** `GET /api/v1/projects/:projectId/gantt` (lihat API_Contract.md)

## Ubah Skala Waktu (Day/Week/Month)
- **Role:** Project Manager, Team Member
- **Entry point:** Control Day/Week/Month pada toolbar Gantt
- **Steps:**
  1. Pengguna memilih skala Day, Week, atau Month.
  2. Sistem memuat/merender ulang rentang timeline sesuai skala (dan range tanggal).
  3. Posisi task bar menyesuaikan skala.
- **States:** loading / error / success
- **API:** `GET /api/v1/projects/:projectId/gantt?scale=<day|week|month>&from=&to=` (lihat API_Contract.md)

## Hover Tooltip Task
- **Role:** Project Manager, Team Member
- **Entry point:** Hover pada task bar
- **Steps:**
  1. Pengguna hover task bar.
  2. UI menampilkan tooltip (tanpa menggeser layout) berisi: task info (ID, name, assignee, status, priority), plan (planned start/end/duration), progress (planned progress, actual progress), actual start/estimated completion (jika mulai), deadline H-berapa, hari keterlambatan & schedule variance (jika overdue), schedule status.
  3. Data tooltip berasal dari field task + kalkulasi server/klien yang konsisten dengan D2/D3/D5.
- **States:** success (no-data fallback untuk field opsional)
- **API:** data dari `GET /api/v1/projects/:projectId/gantt` (atau `GET /api/v1/tasks/:taskId` bila perlu detail)

## Geser Task Bar (Drag Move)
- **Role:** Project Manager (Team Member TBD, D6)
- **Entry point:** Drag task bar di area timeline
- **Steps:**
  1. Pengguna drag task bar ke tanggal baru.
  2. UI preview posisi baru (durasi tetap).
  3. Saat drop, sistem mengirim planned_start_date dan planned_end_date baru.
  4. Sistem menyimpan perubahan, mencatat activity log (source=gantt_drag), dan mengembalikan task terbaru.
  5. Perubahan tercermin di task detail dan Kanban.
- **States:** optimistic preview / loading save / rollback on error / success
- **API:** `PATCH /api/v1/tasks/:taskId/schedule` (lihat API_Contract.md)

## Resize Start Task Bar
- **Role:** Project Manager (Team Member TBD, D6)
- **Entry point:** Drag handle kiri task bar
- **Steps:**
  1. Pengguna drag handle kiri.
  2. UI preview planned start baru (planned end tetap).
  3. Saat drop, sistem menyimpan planned_start_date baru.
  4. Sistem memvalidasi start <= end.
- **States:** optimistic preview / validation error / rollback / success
- **API:** `PATCH /api/v1/tasks/:taskId/schedule` (lihat API_Contract.md)

## Resize End Task Bar
- **Role:** Project Manager (Team Member TBD, D6)
- **Entry point:** Drag handle kanan task bar
- **Steps:**
  1. Pengguna drag handle kanan.
  2. UI preview planned end baru (planned start tetap).
  3. Saat drop, sistem menyimpan planned_end_date baru.
  4. Sistem memvalidasi end >= start.
- **States:** optimistic preview / validation error / rollback / success
- **API:** `PATCH /api/v1/tasks/:taskId/schedule` (lihat API_Contract.md)

## Kontrol Timeline (Zoom/Today/Fit/Expand-Collapse)
- **Role:** Project Manager, Team Member
- **Entry point:** Toolbar Gantt
- **Steps:**
  1. Pengguna klik Zoom in/out, Today, Fit Project, atau Expand/Collapse.
  2. UI menyesuaikan viewport/tampilan (client-side) tanpa mengubah data.
  3. "Today" memusatkan viewport ke today marker (tanggal lokal proyek, D5).
- **States:** success / empty
- **API:** tidak ada (state UI lokal); data awal dari `GET /api/v1/projects/:projectId/gantt`

## Catatan UX / Edge Cases
- Quarter scale di luar Sprint 1 sampai D1 diputuskan.
- Dependency connector, milestone, progress handle di luar scope (D1/D4/Phase 4).
- Today marker dan H-berapa memakai tanggal lokal proyek (D5); lintas timezone TBD (Q9).
- Task tanpa planned start/end tidak ditampilkan sebagai bar; tampilkan indikator data tidak lengkap (PRD mewajibkan planned dates).
- Drag/resize konflik: gunakan `version` dan rollback saat 409 (D6 MN2/Q16).
