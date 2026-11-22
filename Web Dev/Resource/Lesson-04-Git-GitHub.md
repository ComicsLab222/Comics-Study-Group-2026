# Lesson 04 — Git & GitHub

> 📅 **Self-study 4:** 29 Oktober–4 November 2026 · 💬 Dibahas pada **Meeting 2 (5 November)**

## Learning Objectives

Setelah menyelesaikan materi ini, peserta mampu:

- Meninjau riwayat dan perbedaan perubahan kode menggunakan `git status`, `git diff`, `git show`, dan `git log --graph`.
- Menulis **atomic commit** yang bersih mengikuti standar **Conventional Commits** untuk proyek web.
- Menerapkan alur kolaborasi **GitHub Flow** (feature branch → Pull Request → code review → merge → sync).
- Mengidentifikasi penyebab **merge conflict** dan menyelesaikannya secara manual maupun lewat VS Code Merge Editor.
- Menggunakan toolkit pembatalan perubahan secara aman (`git restore`, `git commit --amend`, `git revert`, `git reset`, `git stash`).
- Mengelola kolaborasi di GitHub menggunakan **Issues**, **Pull Request linking** (`Closes #...`), dan **Fork workflow**.
- Menyiapkan kelengkapan proyek web profesional (`.gitignore` & `README.md`) dan melakukan deployment website statis ke **GitHub Pages**.

## Prerequisites

**Materi prasyarat**

- [Lesson 02 — HTML & CSS](Lesson-02-HTML-CSS.md) & [Lesson 03 — JavaScript Fundamental](Lesson-03-JavaScript-Fundamental.md): Anda sudah memiliki proyek halaman personal profile interaktif.
- [Side Course Lesson 01 — Git & GitHub](../../Side%20Course/Resource/Lesson-01-Git-GitHub.md): instalasi Git, konfigurasi `user.name`/`user.email`, setup SSH key ke GitHub, serta siklus dasar `git init`, `add`, `commit`, `push`.

**Tools yang diperlukan**

- **Git** terinstal di lokal & terautentikasi ke akun **GitHub** Anda.
- **Visual Studio Code** (panel Source Control & Merge Editor bawaan).
- Terminal (Git Bash / PowerShell / macOS Terminal / WSL).

## Learning Materials

### 1. Git dalam Alur Kerja Web Development (Quick Check)

Pada [Side Course Lesson 01](../../Side%20Course/Resource/Lesson-01-Git-GitHub.md), Anda telah menyiapkan Git dan akun GitHub. Dalam pengembangan web modern, Git bukan hanya "tempat backup tugas", melainkan mesin waktu untuk bereksperimen tanpa takut merusak situs yang sudah live.

Sebelum melangkah lebih jauh, pastikan setup lokal Anda siap:

```bash
git --version                  # pastikan >= 2.28
git config user.name           # nama lengkap Anda
git config user.email          # sama dengan email akun GitHub
ssh -T git@github.com          # pastikan autentikasi SSH berhasil
```

### 2. Tiga Area Git & Inspeksi Perubahan

Memahami apa yang berubah sebelum melakukan `commit` akan menyelamatkan Anda dari mengunggah bug atau file yang salah:

```bash
git status                              # lihat file modified, staged, dan untracked
git diff                                # perubahan di Working Directory vs Staging Area
git diff --staged                       # perubahan di Staging Area vs Commit terakhir
git log --oneline --graph --all --decorate -n 15   # pohon commit yang ringkas & visual
git show <commit-hash>                  # lihat detail perubahan pada 1 commit tertentu
```

### 3. Atomic Commits & Conventional Commits

Biasakan membuat **atomic commit**: satu commit hanya mengerjakan **satu** perubahan logis yang utuh (jangan menggabungkan perbaikan CSS navbar, fitur validasi JS, dan update README dalam satu commit `"update semua"`).

Gunakan prefix **Conventional Commits** agar riwayat proyek mudah dibaca tim:

| Prefix | Kapan Dipakai | Contoh Pesan Commit |
| ------ | ------------- | ------------------- |
| `feat:` | Menambah fitur baru | `feat: tambah fitur filter kategori pada daftar project` |
| `fix:` | Memperbaiki bug | `fix: perbaiki horizontal overflow di layar 375px` |
| `style:` | Perubahan tampilan CSS/formatting tanpa ubah logika | `style: rapikan kontras warna tombol di dark mode` |
| `refactor:` | Merapikan struktur kode tanpa ubah perilaku | `refactor: pisahkan fungsi validasi email ke helper` |
| `docs:` | Dokumentasi / `README.md` | `docs: lengkapi instruksi setup dan link live demo` |
| `chore:` | Konfigurasi, `.gitignore`, aset | `chore: tambahkan .gitignore untuk proyek web` |

### 4. Branching & Merging: GitHub Flow

Dalam proyek web yang sudah di-deploy, branch **`main`** harus selalu dalam kondisi **bersih dan siap tayang**. Setiap fitur baru dikerjakan di branch terpisah (**GitHub Flow**):

```text
main        ●──────●────────────────────●──────●  (auto-deploy ke GitHub Pages)
                    \                  /
feat/dark-mode       ●────●────●──────●  (Pull Request + Review)
```

```bash
git switch -c feat/dark-mode    # buat sekaligus pindah ke branch baru (atau: git checkout -b)
# ... edit kode & commit bertahap ...
git push -u origin feat/dark-mode
```

**Dua jenis merge di Git:**
- **Fast-Forward Merge:** Jika `main` belum bergerak sama sekali sejak branch dibuat, Git cukup memajukan pointer `main` ke commit terbaru branch.
- **3-Way Merge:** Jika `main` dan branch fitur sama-sama memiliki commit baru yang berbeda, Git menggabungkan keduanya dan membuat sebuah *merge commit*.

### 5. Menangani Merge Conflict Tanpa Panik

**Merge conflict** bukan error yang merusak repository! Ia terjadi ketika dua branch mengubah **baris yang sama** pada file yang sama, dan Git meminta Anda sebagai manusia memutuskan versi mana yang benar.

Saat conflict terjadi, Git menandai bagian bertabrakan di dalam file dengan **conflict markers**:

```html
<<<<<<< HEAD
<title>Portfolio Budi — Web Developer</title>
=======
<title>Budi Santoso | COMICS Study Group 2026</title>
>>>>>>> feat/update-seo
```

**Langkah menyelesaikannya:**
1. Jalankan `git status` untuk melihat file mana saja yang berstatus `both modified`.
2. Buka file tersebut di **VS Code** (VS Code menyediakan tombol cepat: *Accept Current Change*, *Accept Incoming Change*, atau *Accept Both Changes*) atau edit manual.
3. **Pastikan semua marker `<<<<<<<`, `=======`, `>>>>>>>` terhapus bersih**, lalu gabungkan kode sesuai hasil yang diinginkan.
4. Uji halaman di browser (Live Server) untuk memastikan HTML/CSS/JS tidak rusak.
5. Tandai selesai dan commit:
   ```bash
   git add index.html
   git commit -m "merge: selesaikan konflik judul halaman pada index.html"
   ```

### 6. Undo Toolkit: Membatalkan Perubahan dengan Aman

| Situasi | Command yang Tepat | Efek terhadap Riwayat |
| ------- | ------------------ | --------------------- |
| Salah edit file (belum di-`add`), ingin kembali ke kondisi commit terakhir | `git restore <file>` | Menghapus edit lokal yang belum di-commit ⚠️ |
| Sudah terlanjur `git add`, ingin keluarkan dari Staging Area | `git restore --staged <file>` | Perubahan di file tetap aman |
| Ingin perbaiki pesan commit terakhir atau lupa masukkan 1 file (belum di-push) | `git commit --amend` | Mengubah commit terakhir secara lokal |
| Ingin pindah branch sementara padahal kerjaan sekarang belum siap di-commit | `git stash` → lalu `git stash pop` | Menyimpan sementara di "laci" Git |
| Commit **sudah ter-push** ke GitHub/branch bersama, ingin membatalkannya dengan aman | **`git revert <hash>`** | Membuat commit baru yang membalikkan perubahan ✅ |
| Ingin mundur commit lokal yang **belum di-push** | `git reset --soft HEAD~1` (tetap staged) / `--hard` (hapus bersih ⚠️) | Menulis ulang riwayat lokal |

> [!CAUTION]
> **Aturan emas kolaborasi:** Jangan pernah menggunakan `git reset --hard` lalu `git push --force` pada branch `main` atau branch yang dipakai bersama tim! Gunakan `git revert` agar riwayat tetap utuh dan aman bagi rekan satu tim.

### 7. Kolaborasi di GitHub: Issues, Pull Requests, & Forking

Pada pengembangan perangkat lunak nyata, pekerjaan dimulai dari **Issue**:
1. **GitHub Issue:** Mencatat bug, ide fitur, atau to-do list tim (misal Issue `#1`: *"Tambah tombol dark mode"*).
2. **Pull Request (PR) Linking:** Jika di deskripsi PR Anda menulis **`Closes #1`** atau **`Fixes #1`**, GitHub otomatis menutup Issue `#1` begitu PR di-merge ke `main`!
3. **Code Review:** Di tab **Files changed** pada PR, Anda atau rekan tim dapat mengklik tanda `+` di samping baris kode untuk memberi komentar spesifik sebelum di-merge.
4. **Fork & Upstream (Open Source / Proyek Organisasi):** Jika Anda tidak punya akses tulis langsung ke repo milik orang lain, lakukan **Fork** ke akun Anda, clone fork tersebut, lalu tambahkan repo asli sebagai remote `upstream`:
   ```bash
   git remote add upstream git@github.com:<owner-asli>/<nama-repo>.git
   git fetch upstream && git merge upstream/main
   ```

### 8. Project Hygiene untuk Web Project

Setiap repository proyek web yang rapi wajib memiliki:

1. **`.gitignore`:** Mengabaikan file sistem, log, rahasia, dan folder dependensi yang ukurannya sangat besar:
   ```gitignore
   # OS & Editor
   .DS_Store
   Thumbs.db
   .vscode/

   # Environment & Secrets
   .env
   .env.local

   # Dependencies & Build (untuk tahap Node/Frontend modern)
   node_modules/
   dist/
   *.log
   ```
2. **`README.md` berkualitas:** Berisi judul proyek, deskripsi singkat, **link live demo**, daftar fitur, teknologi yang dipakai, screenshot tampilan, dan cara menjalankan secara lokal.

### 9. Deploy Website Statis ke GitHub Pages

**GitHub Pages** menyediakan hosting gratis (HTTPS otomatis!) untuk HTML, CSS, dan JavaScript statis langsung dari repository Anda:

1. Pastikan file utama **`index.html` berada di root** repository (atau di folder `/docs`).
2. Push kode terbaru ke branch `main`.
3. Di halaman GitHub repository Anda, buka **Settings → Pages**.
4. Pada bagian **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** pilih `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu 1–2 menit lalu refresh. Website Anda akan aktif di URL:
   `https://<username>.github.io/<nama-repo>/`

> [!IMPORTANT]
> **Jebakan Path di GitHub Pages!** Karena URL proyek berbentuk `https://<username>.github.io/<nama-repo>/` (berada di sub-folder `/<nama-repo>/`), gunakan **relative path** seperti `href="./style.css"` atau `href="style.css"` — **bukan** leading slash `href="/style.css"` (karena `/style.css` akan mencari ke root domain tanpa nama repo dan menyebabkan error **404 Not Found**!).

Setiap kali Anda melakukan `git push` atau **Merge Pull Request** ke `main`, GitHub Pages otomatis memperbarui situs live Anda dalam hitungan detik.

## Guided Practice

**Step 1 — Verifikasi setup & siapkan sandbox lokal**

```bash
git config user.name
git config user.email
ssh -T git@github.com

mkdir ~/git-web-lab && cd ~/git-web-lab
git init
echo "<h1>Lab Git Web</h1>" > index.html
echo "body { font-family: sans-serif; }" > style.css
git add .
git commit -m "feat: inisialisasi halaman lab web"
```

**Step 2 — Eksperimen `git diff` dan `git stash`**

```bash
echo "h1 { color: purple; }" >> style.css
git diff                         # amati baris hijau (+) yang baru ditambah
git stash push -m "eksperimen warna ungu"
cat style.css                    # perubahan hilang sementara!
git stash list
git stash pop                    # perubahan kembali!
git commit -am "style: beri warna ungu pada heading"
```

**Step 3 — Simulasi & selesaikan Merge Conflict dengan sengaja**

```bash
git switch -c feat/judul-a
sed -i 's/Lab Git Web/Portfolio Versi A/' index.html   # atau edit manual di editor
git commit -am "feat: ubah judul menjadi Versi A"

git switch main
git switch -c feat/judul-b
sed -i 's/Lab Git Web/Portfolio Versi B/' index.html   # ubah baris yang SAMA!
git commit -am "feat: ubah judul menjadi Versi B"

git switch main
git merge feat/judul-a           # Fast-forward (sukses tanpa conflict)
git merge feat/judul-b           # CONFLICT!
```

Buka `index.html`, periksa marker `<<<<<<<` / `=======` / `>>>>>>>`, edit menjadi `<h1>Portfolio COMICS 2026</h1>` tanpa marker tersisa, lalu selesaikan merge:

```bash
git add index.html
git commit -m "merge: gabungkan judul portfolio dari feat/judul-b"
git log --oneline --graph --all --decorate
```

**Step 4 — Uji `git revert` secara aman**

```bash
echo "<p>Fitur eksperimental bermasalah</p>" >> index.html
git commit -am "feat: tambah bagian eksperimen"
git log --oneline -n 3
git revert HEAD --no-edit        # membatalkan commit terakhir tanpa menghapus riwayat!
cat index.html
```

**Step 5 — GitHub Flow + Issue + PR + GitHub Pages**

1. Buat repo kosong di GitHub (misal `git-web-lab`), hubungkan dengan `git remote add origin ...` dan `git push -u origin main`.
2. Buat 1 **Issue** di tab Issues GitHub.
3. Buat branch baru, ubah `index.html`, push, lalu buka Pull Request dengan deskripsi `Closes #1`, merge di GitHub, dan tarik di lokal (`git pull origin main`).
4. Aktifkan **Settings → Pages → Branch `main` / `(root)`** dan buka URL `https://<username>.github.io/git-web-lab/` di browser Anda.

## Assignment (Referencing ke /Assignment)

Kerjakan **[Assignment 04 — Git & GitHub](../Assignment/Assignment-04-Git-GitHub.md)**. Deadline: **4 November 2026, 23:59 WIB**.

- [ ] Task 1 — Migrasi Portfolio & Project Hygiene
- [ ] Task 2 — GitHub Flow: Issues, Feature Branches, & Pull Requests
- [ ] Task 3 — Simulasi & Resolusi Merge Conflict
- [ ] Task 4 — Undo Experiment (`stash` & `revert`)
- [ ] Task 5 — Deploy ke GitHub Pages & Verifikasi Live

## Self-Reflection

1. Apa konsep utama yang dipelajari?
2. Apa kesulitan yang ditemukan?
3. Mengapa `git revert` jauh lebih aman daripada `git reset --hard` pada branch `main` yang sudah di-push dan dipakai bersama?
4. Apa penyebab paling umum file CSS atau gambar gagal dimuat (`404`) setelah website di-deploy ke GitHub Pages, padahal di Live Server lokal berjalan normal?
5. Apa yang ingin Anda tanyakan atau diskusikan pada Meeting 2 (5 November)?

## Further Reading

- [Pro Git Book (Resmi & Gratis)](https://git-scm.com/book/en/v2) — Bab 2, 3, dan 6.
- [GitHub Docs — GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub Docs — Linking a Pull Request to an Issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- [GitHub Docs — Configuring a Publishing Source for GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Learn Git Branching (Game Interaktif)](https://learngitbranching.js.org/)
- [Conventional Commits Specification](https://www.conventionalcommits.org/en/v1.0.0/)
- [Oh Shit, Git!?! — Panduan Cepat Keluar dari Masalah Git](https://ohshitgit.com/)
