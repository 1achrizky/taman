# Work Items — Frontend Web — Sprint 1 (Project Overview)

- Source ticket: `PRD v1.0` (prd.md)
- Sprint path: `MN1-Project-Overview/Sprints/Sprint_1`
- ID prefix: WI-FEW-
- Sumber: `Technical/UI_Flow.md`, `Technical/API_Contract.md`
- Status awal semua item: `TODO`

## Summary

| ID | Title | Related API | Status |
|---|---|---|---|
| WI-FEW-1 | Halaman daftar proyek | `GET /api/v1/projects` | TODO |
| WI-FEW-2 | Form buat proyek | `POST /api/v1/projects` | TODO |
| WI-FEW-3 | Form ubah proyek | `GET /api/v1/projects/:projectId`, `PUT /api/v1/projects/:projectId` | TODO |
| WI-FEW-4 | Hapus proyek (konfirmasi) | `DELETE /api/v1/projects/:projectId` | TODO |
| WI-FEW-5 | Halaman Overview proyek | `GET /api/v1/projects/:projectId/overview` | TODO |

## Detail

### WI-FEW-1 — Halaman daftar proyek

- **Status:** TODO
- **Related API:** `GET /api/v1/projects`
- **Depends on:** WI-BE-2
- **Description:** Halaman `/projects` (entry point menu Project Overview): memuat daftar proyek, menampilkan loading/empty/error/success, aksi pilih proyek untuk membuka Overview, dan tombol "Buat Proyek" untuk PM.
- **Acceptance Criteria:**
  - [ ] Membuka `/projects` memanggil `GET /api/v1/projects` dan menampilkan state loading saat request berjalan.
  - [ ] Respons `200` menampilkan nama, deskripsi, start date, deadline, dan status tiap proyek.
  - [ ] `data: []` menampilkan empty state "belum ada proyek".
  - [ ] Respons error (jaringan/5xx) menampilkan pesan error dengan opsi memuat ulang, bukan layar kosong.
  - [ ] Memilih proyek menavigasi ke `/projects/:projectId`; tombol "Buat Proyek" hanya ditampilkan untuk role Project Manager.

### WI-FEW-2 — Form buat proyek

- **Status:** TODO
- **Related API:** `POST /api/v1/projects`
- **Depends on:** WI-BE-1, WI-FEW-1
- **Description:** Form pembuatan proyek (nama, deskripsi, start date, deadline, status default sesuai D2) dengan validasi klien dan server; setelah sukses diarahkan ke Overview proyek baru.
- **Acceptance Criteria:**
  - [ ] Form memiliki field: nama (wajib), deskripsi, start date (wajib), deadline (wajib), status (default sesuai D2).
  - [ ] Submit valid mengirim `POST /api/v1/projects` dengan payload sesuai kontrak dan menampilkan state loading pada tombol submit.
  - [ ] `400` dari server menampilkan pesan per-field dari `error.fields` di dekat field terkait.
  - [ ] `deadline < start_date` ditolak (validasi klien) dengan pesan yang sama seperti aturan server.
  - [ ] Setelah `201`, pengguna diarahkan ke `/projects/:projectId` proyek yang baru dibuat dan Overview menampilkan data tersebut.

### WI-FEW-3 — Form ubah proyek

- **Status:** TODO
- **Related API:** `GET /api/v1/projects/:projectId`, `PUT /api/v1/projects/:projectId`
- **Depends on:** WI-BE-3, WI-BE-4, WI-FEW-5
- **Description:** Form edit dari halaman Overview ("Edit"), terisi data proyek saat ini dari `GET /api/v1/projects/:projectId`, menyimpan via `PUT`, lalu Overview menampilkan data terbaru.
- **Acceptance Criteria:**
  - [ ] Membuka form edit memanggil `GET /api/v1/projects/:projectId` dan field terisi nilai saat ini.
  - [ ] Menyimpan mengirim `PUT /api/v1/projects/:projectId` dengan seluruh field wajib.
  - [ ] `400` dari server menampilkan pesan per-field; halaman tidak menampilkan data lama sebagai hasil tersimpan.
  - [ ] Setelah `200`, halaman Overview memperbarui nama, deskripsi, start date, deadline tanpa reload penuh (atau dengan navigasi ulang yang menampilkan data terbaru).
  - [ ] `404` menampilkan pesan "proyek tidak ditemukan" dengan tautan kembali ke daftar proyek.

### WI-FEW-4 — Hapus proyek (konfirmasi)

- **Status:** TODO
- **Related API:** `DELETE /api/v1/projects/:projectId`
- **Depends on:** WI-BE-5, WI-FEW-5
- **Description:** Tombol "Hapus" pada halaman Overview/detail proyek dengan dialog konfirmasi; setelah sukses kembali ke daftar proyek dan proyek tidak lagi tampil.
- **Acceptance Criteria:**
  - [ ] Tombol "Hapus" membuka dialog konfirmasi; batal menutup dialog tanpa memanggil API.
  - [ ] Konfirmasi mengirim `DELETE /api/v1/projects/:projectId` dan menampilkan state loading.
  - [ ] Setelah `204`, pengguna diarahkan ke `/projects` dan proyek terhapus tidak muncul di daftar (hasil `GET /api/v1/projects` terbaru).
  - [ ] `404` dari server menampilkan pesan error dan daftar proyek tetap konsisten.
  - [ ] Hanya role Project Manager yang melihat tombol "Hapus".

### WI-FEW-5 — Halaman Overview proyek

- **Status:** TODO
- **Related API:** `GET /api/v1/projects/:projectId/overview`
- **Depends on:** WI-BE-6, WI-FEW-1
- **Description:** Halaman `/projects/:projectId`: menampilkan identitas proyek (nama, deskripsi, start date, deadline), counter task (total/completed/in_progress/todo/overdue), overall progress 0–100%, dan project health (placeholder "Belum tersedia" bila `null`), plus empty state bila belum ada task.
- **Acceptance Criteria:**
  - [ ] Membuka halaman memanggil `GET /api/v1/projects/:projectId/overview` dan menampilkan state loading saat request berjalan.
  - [ ] Nama, deskripsi, start date, deadline dirender dari `data.project`.
  - [ ] Kelima counter dirender dari `data.summary` (`total_tasks`, `completed_tasks`, `in_progress_tasks`, `todo_tasks`, `overdue_tasks`); tidak ada angka yang di-hardcode di frontend.
  - [ ] `overall_progress` ditampilkan sebagai persentase 0–100% dari `data.summary.overall_progress`.
  - [ ] `project_health: null` ditampilkan sebagai "Belum tersedia" tanpa menghalangi info lain.
  - [ ] `total_tasks == 0` menampilkan empty state pada area ringkasan task.
  - [ ] Error (404/network) menampilkan pesan error yang bisa dipahami dengan jalan kembali ke `/projects`.

## Open decisions

Catatan (tidak dijawab di sini — lihat `Sprint_1/README.md`):

- **D1** — rumus `overall_progress` (menentukan apakah frontend cukup memformat angka dari API; asumsi sementara: hanya menampilkan nilai API).
- **D2** — lifecycle status proyek (nilai default status pada form, WI-FEW-2).
- **D4** — single vs multi-project (struktur navigasi daftar proyek, WI-FEW-1).
- **Q3** — mekanisme auth (penyimpanan token, guard role PM vs Team Member).
- **Q-MN1-2/D4** — visibilitas Team Member (apa yang boleh dilihat/diedit).
