# Assignment 04 — Git & GitHub

> 📅 **Periode:** 29 Oktober–4 November 2026 · ⏰ **Deadline:** 4 November 2026, 23:59 WIB
> 📚 **Materi terkait:** [Lesson 04 — Git & GitHub](../Resource/Lesson-04-Git-GitHub.md)

## Tujuan

Assignment ini membiasakan Anda menerapkan **GitHub Flow** secara profesional pada proyek web nyata: mengelola Issues, bekerja dengan feature branch dan Pull Request, menyelesaikan merge conflict dengan percaya diri, membatalkan perubahan secara aman (`stash` dan `revert`), serta men-deploy website portfolio Anda ke internet menggunakan **GitHub Pages**.

## Deliverables

Pada assignment ini terdapat **dua lokasi** yang saling terhubung:

1. **Repository Publik Khusus Portfolio:** Buat repository baru di akun GitHub Anda bernama **`portfolio-CSG-2026`** (agar `index.html` berada di root dan dapat langsung di-deploy ke GitHub Pages pada URL `https://<username>.github.io/portfolio-CSG-2026/`).
2. **Folder Laporan di Repository Tugas (`<nama>-CSG-2026`):** Masukkan bukti pengerjaan ke dalam folder:

```text
assignment-04/
├── REPORT.md               ← link repo portfolio + live URL + jawaban Task 3, 4, 5 + refleksi
├── git_log_graph.txt       ← output git log --graph Task 4
└── screenshots/
    ├── issues-and-prs.png      ← bukti Issues & Merged PRs di GitHub
    ├── conflict-resolved.png   ← screenshot proses/penyelesaian merge conflict
    └── github-pages-live.png   ← screenshot website live dengan URL bar *.github.io terlihat
```

---

## Task 1 — Migrasi Portfolio & Project Hygiene

1. Buat repository publik kosong baru di GitHub bernama **`portfolio-CSG-2026`** (jangan centang *Add a README file* dulu agar tidak bentrok saat push awal).
2. Di komputer lokal, buat folder `portfolio-CSG-2026`, inisialisasi Git (`git init`), lalu salin file website portfolio interaktif Anda dari `assignment-03/` (`index.html`, `style.css`, `script.js`, dan folder `assets/`) ke root folder tersebut.
3. Buat file **`.gitignore`** yang mengabaikan minimal `.DS_Store`, `Thumbs.db`, `.vscode/`, `.env`, `node_modules/`, dan `*.log`.
4. Buat file **`README.md`** yang rapi memuat:
   - Judul & deskripsi singkat portfolio.
   - Daftar fitur interaktif (Dark mode, Filter & Search project, Validasi form).
   - Daftar teknologi yang digunakan.
   - Placeholder bagian **Live Demo** (akan diisi pada Task 5).
5. Pastikan seluruh path aset (`./style.css`, `./script.js`, `./assets/...`) menggunakan **relative path** (bukan diawali `/`).
6. Commit dengan format **Conventional Commits** (misal `feat: inisialisasi portfolio interaktif dari assignment 03`, `chore: tambah konfigurasi gitignore`, `docs: tambah README proyek`) dan push ke branch `main` di GitHub.

## Task 2 — GitHub Flow: Issues, Feature Branches, & Pull Requests

Terapkan alur **Issue → Feature Branch → Pull Request → Merge → Sync** pada repository `portfolio-CSG-2026` untuk minimal **2 peningkatan** nyata pada website Anda:

1. Buka tab **Issues** di GitHub `portfolio-CSG-2026` dan buat minimal **2 Issue** dengan deskripsi jelas:
   - Contoh Issue `#1`: *Tambahkan bagian/tombol Back to Top pada halaman portfolio*.
   - Contoh Issue `#2`: *Perbaiki layout atau tambahkan badge teknologi pada kartu project*.
2. Untuk **masing-masing Issue**, kerjakan di branch terpisah dari `main`:
   ```bash
   git switch main && git pull origin main
   git switch -c feat/back-to-top
   # implementasi fitur + uji di Live Server
   git add .
   git commit -m "feat: tambah tombol back to top"
   git push -u origin feat/back-to-top
   ```
3. Buka **Pull Request (PR)** ke `main` di GitHub untuk setiap branch:
   - Pada deskripsi PR, wajib tuliskan keyword penghubung **`Closes #1`** (atau `Closes #2`).
   - Pada tab **Files changed** di salah satu PR, tinggalkan minimal **1 komentar review** pada baris kode yang Anda ubah (menjelaskan alasan perubahan atau catatan self-review).
4. **Merge** kedua PR tersebut (pastikan kedua Issue otomatis berstatus *Closed*), lalu jalankan `git switch main && git pull origin main` di terminal lokal Anda.
5. Ambil screenshot daftar PR yang berstatus *Merged* / Issue yang berstatus *Closed* (`screenshots/issues-and-prs.png`).

## Task 3 — Simulasi & Resolusi Merge Conflict

Simulasikan terjadinya **merge conflict** nyata di lokal (di `portfolio-CSG-2026`) dan selesaikan dengan bersih:

1. Pastikan posisi di `main` terbaru. Buat branch `chore/tagline-a`, ubah teks tagline atau heading tertentu di `index.html`, lalu commit.
2. Kembali ke `main`, buat branch `chore/tagline-b`, ubah **baris yang sama persis** di `index.html` dengan teks berbeda, lalu commit.
3. Kembali ke `main`:
   - Jalankan `git merge chore/tagline-a` (akan sukses *fast-forward*).
   - Jalankan `git merge chore/tagline-b` → **terjadi merge conflict** pada `index.html`.
4. Ambil screenshot terminal atau tampilan VS Code Merge Editor yang memperlihatkan conflict marker `<<<<<<<` / `=======` / `>>>>>>>` (atau proses resolusinya), simpan ke `screenshots/conflict-resolved.png`.
5. Pilih/gabungkan hasil terbaik, hapus seluruh conflict marker, uji kembali `index.html` di browser, lalu selesaikan merge dengan `git add index.html` dan `git commit -m "merge: selesaikan konflik tagline di index.html"`.
6. Di `REPORT.md`, tuliskan langkah-langkah yang Anda lakukan beserta penjelasan singkat bagaimana Anda memastikan kode setelah merge tidak rusak.

## Task 4 — Undo Experiment (`stash` & `revert`)

1. **Latihan `git stash`:**
   - Ubah sedikit warna atau padding di `style.css` (jangan di-commit).
   - Simpan sementara dengan `git stash push -m "uji coba style sementara"`.
   - Buktikan `git status` bersih, lalu kembalikan dengan `git stash pop` (boleh di-commit jika bagus atau `git restore style.css` jika tidak dipakai).
2. **Latihan `git revert`:**
   - Pastikan posisi di `main`. Buat satu commit uji coba kecil (misal menambahkan komentar atau baris tes di `index.html` dengan pesan `chore: tambah baris eksperimen sementara`), lalu push ke `main` (atau tetap di lokal sebelum push).
   - Batalkan commit tersebut secara aman menggunakan:
     ```bash
     git revert HEAD --no-edit
     ```
   - Push hasilnya ke `main` agar sinkron dengan GitHub.
3. Export grafik riwayat Git dari folder `portfolio-CSG-2026` ke file `git_log_graph.txt` di folder `assignment-04/`:
   ```bash
   git log --oneline --graph --all --decorate -n 20 > git_log_graph.txt
   ```
4. Di `REPORT.md`, jelaskan perbedaan **`git revert`** vs **`git reset --hard`** dan kapan masing-masing boleh digunakan.

## Task 5 — Deploy ke GitHub Pages & Verifikasi Live

1. Di repository GitHub `portfolio-CSG-2026`, buka **Settings → Pages**.
2. Pilih **Deploy from a branch** → branch **`main`** → folder **`/ (root)`** → **Save**.
3. Tunggu hingga proses deploy selesai, lalu buka URL live website Anda (`https://<username>.github.io/portfolio-CSG-2026/`).
4. Buka **Browser DevTools (Network & Console)** pada website live tersebut:
   - Pastikan **tidak ada** status `404` untuk `style.css`, `script.js`, atau gambar di `assets/`.
   - Pastikan **Console bersih** dan fitur interaktif (Dark Mode, Filter & Search, Validasi Form) berjalan normal di versi live.
5. Perbarui file `README.md` di repository `portfolio-CSG-2026` untuk mencantumkan **Link Live Demo** tersebut dan lakukan commit + push.
6. Ambil screenshot website live Anda di browser dengan **address bar `*.github.io` terlihat jelas** (`screenshots/github-pages-live.png`).
7. Di `REPORT.md`:
   - Cantumkan **Link Repository `portfolio-CSG-2026`** dan **Link Live Website GitHub Pages** Anda.
   - Jawab seluruh 5 pertanyaan **Self-Reflection** dari Lesson 04.

---

## Bonus (Opsional)

1. Buat **Pull Request** kecil ke repository milik teman satu track (atau ke repository kedua milik Anda sendiri menggunakan **Fork**) untuk mempraktikkan alur *Fork → Branch → PR* lintas repository, lalu catat link PR-nya di `REPORT.md`.
2. Jalankan **Lighthouse** pada URL GitHub Pages live Anda (target Performance & Accessibility ≥ 90) dan cantumkan hasilnya di `README.md` portfolio Anda dengan badge atau ringkasan skor.

## Rubrik Penilaian

| Komponen | Bobot |
| -------- | ----- |
| Task 1 — Migrasi portfolio, `.gitignore`, & `README.md` | 15% |
| Task 2 — GitHub Flow: Issues, feature branches, PRs, & review | 25% |
| Task 3 — Simulasi & resolusi merge conflict | 20% |
| Task 4 — Undo experiment (`stash`, `revert`, & log graph) | 15% |
| Task 5 — Deploy GitHub Pages live tanpa error & self-reflection | 25% |
| Bonus | +10% |
