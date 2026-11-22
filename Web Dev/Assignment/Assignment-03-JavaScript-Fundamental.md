# Assignment 03 — JavaScript Fundamental

> 📅 **Periode:** 23–28 Oktober 2026 · ⏰ **Deadline:** 28 Oktober 2026, 23:59 WIB
> 📚 **Materi terkait:** [Lesson 03 — JavaScript Fundamental](../Resource/Lesson-03-JavaScript-Fundamental.md)

## Tujuan

Assignment ini melatih kemampuan pemrograman JavaScript dasar (array, object, function) serta penerapannya secara nyata untuk menghidupkan **halaman personal profile** dari Assignment 02 menjadi interaktif menggunakan DOM API, event handling, validasi form, dan `localStorage`.

## Deliverables

Upload deliverables ke repository GitHub masing-masing dengan ketentuan:
- **Format nama repository:** `<nama>-CSG-2026` (contoh: `budi-CSG-2026`; CSG = *Comics Study Group*).
- **README.md:** Wajib menyertakan file `README.md` pada root repository yang berisi deskripsi repository (format dibebaskan).
- **Struktur folder:** Salin file halaman dari `assignment-02/` ke `assignment-03/`, lalu kembangkan hingga strukturnya menjadi:

```text
assignment-03/
├── index.html
├── style.css
├── script.js
├── js-exercises.js         ← Task 1 (pure JS drills + test cases)
├── assets/
├── screenshots/
│   ├── dark-mode.png       ← tampilan dark mode aktif
│   ├── filter-search.png   ← tampilan filter/pencarian project bekerja
│   ├── form-validation.png ← tampilan pesan error / sukses validasi form
│   └── console-clean.png   ← DevTools Console bebas error + hasil test Task 1
└── REPORT.md               ← jawaban Task 5 + refleksi
```

> [!NOTE]
> Tetap **tanpa framework** CSS maupun JS (pure HTML, CSS, & Vanilla JavaScript).

---

## Task 1 — JavaScript Logic & Array/Object Drills (`js-exercises.js`)

Buat file `js-exercises.js` (dapat dijalankan di Node.js `node js-exercises.js` atau dimuat sementara di Console). Implementasikan 5 fungsi berikut beserta minimal 2 `console.assert` atau pengujian per fungsi:

1. `formatDuration(seconds)`: mengubah jumlah detik menjadi string rapi `"Xm Ys"` atau `"Xh Ym Zs"` (contoh: `125` → `"2m 5s"`, `3665` → `"1h 1m 5s"`).
2. `filterByTrack(items, track)`: menerima array objek `{ title, track, score }` dan mengembalikan array baru hanya untuk `track` tertentu (jika `track === "all"`, kembalikan semua).
3. `getTrackSummary(items)`: menggunakan `.reduce()` untuk mengembalikan objek ringkasan jumlah peserta/item dan rata-rata skor per track (contoh: `{ webdev: { count: 2, avgScore: 90 }, ... }`).
4. `searchItems(items, keyword)`: melakukan pencarian *case-insensitive* pada properti `title` atau `description` menggunakan `.filter()` dan `.includes()`.
5. `isValidEmail(email)`: mengembalikan `true`/`false` jika string email memiliki format dasar yang valid (tidak kosong, memiliki tepat satu `@`, ada nama domain & titik setelah `@`, tanpa spasi).

Tempelkan output terminal/console saat menjalankan `js-exercises.js` ke `REPORT.md`.

## Task 2 — Upgrade Portfolio: Theme Toggle (`localStorage`) & Mobile Menu

Salin proyek portfolio Anda dari `assignment-02/` ke `assignment-03/`, hubungkan `<script src="script.js" defer></script>`, lalu tambahkan fitur berikut:

- [ ] **Dark / Light Mode Toggle:**
  - Tambahkan tombol toggle tema di `<header>`.
  - Gunakan CSS class (misal `body.dark-theme`) atau atribut `data-theme="dark"` yang mengganti CSS custom properties (`--bg`, `--surface`, `--text`, dll.).
  - Simpan pilihan tema di `localStorage` sehingga saat browser di-refresh, tema terakhir tetap aktif.
- [ ] **Responsive Mobile Navigation:**
  - Pada layar mobile (`< 768px`), sembunyikan daftar link navigasi dan tampilkan tombol menu (*hamburger* `☰`).
  - Klik tombol tersebut untuk membuka/menutup menu sekaligus memperbarui atribut aksesibilitas `aria-expanded="true"` / `"false"`.
- [ ] **Sentuhan Dinamis:**
  - Tampilkan salam waktu otomatis (misal `"Selamat Pagi/Siang/Sore/Malam"` berdasarkan `new Date().getHours()`) di section `#about`, **atau** tampilkan tahun saat ini secara dinamis di `<footer>`.

## Task 3 — Data-Driven Projects: Render, Filter, & Live Search

Ubah daftar `<article>` project pada section `#projects` agar dikelola dari JavaScript (bukan hardcode satu per satu di HTML):

- [ ] Buat array `projects` di `script.js` berisi minimal **6 project** (boleh rencana project study group), masing-masing memiliki properti `id`, `title`, `category` (misal `"webdev"`, `"quantum"`, `"cluster"`), `description`, `techStack` (array), dan `year`.
- [ ] Render seluruh card project ke dalam DOM menggunakan `document.createElement` dan `textContent` (**dilarang** memakai `innerHTML` untuk merender string data mentah).
- [ ] Tambahkan tombol **Filter Kategori** (`Semua`, `Web Dev`, `Quantum`, `Cluster`) menggunakan **event delegation**; tandai tombol aktif dengan class `.active` atau `aria-pressed="true"`.
- [ ] Tambahkan input **Live Search** (`type="search"`). Filter kategori dan kata kunci pencarian harus bekerja **bersamaan**.
- [ ] Tampilkan pesan *empty state* yang ramah jika tidak ada project yang cocok dengan kombinasi filter & pencarian.

## Task 4 — Form Validation Interaktif

Tingkatkan `<form>` pada section `#contact` agar tervalidasi oleh JavaScript tanpa mengandalkan popup `alert()`:

- [ ] Cegah reload halaman default dengan `event.preventDefault()`.
- [ ] Tambahkan atribut `novalidate` pada `<form>` agar Anda dapat menguji logika validasi JavaScript sendiri (tetap pertahankan CSS & elemen `<label>` yang accessible).
- [ ] Validasi aturan berikut saat `submit`:
  - **Nama:** tidak boleh kosong dan minimal 3 karakter (setelah `.trim()`).
  - **Email:** harus lolos pengecekan format email yang valid.
  - **Pesan:** minimal 15 karakter (setelah `.trim()`).
- [ ] Jika ada field yang tidak valid, tampilkan pesan error spesifik di bawah input terkait (tambahkan class `.input-error` dan `aria-invalid="true"`).
- [ ] Jika seluruh field valid: tampilkan banner konfirmasi sukses (yang memuat nama pengirim), reset form, dan simpan **riwayat pesan terakhir** ke `localStorage` agar muncul ringkas sebagai *"Pesan terakhir terkirim oleh ... pada ..."* saat halaman dimuat ulang.

## Task 5 — Debugging, Clean Console, & `REPORT.md`

1. Uji seluruh fitur (Theme Toggle + refresh, Mobile Menu di DevTools Device Toolbar 375px, Filter + Search, Form Validation gagal & sukses).
2. Pastikan **DevTools Console** bersih (`0` error merah, `0` uncaught exception) dan ambil screenshot (`console-clean.png`) bersama tiga screenshot fitur lainnya.
3. Di `REPORT.md`, jawab pertanyaan teknis berikut secara ringkas:
   - Apa perbedaan `const`, `let`, dan `var`?
   - Mengapa `===` lebih aman daripada `==`? Berikan 2 contoh kasus aneh dengan `==`.
   - Jelaskan perbedaan `textContent` vs `innerHTML` dari sisi keamanan.
   - Bagaimana `localStorage` menyimpan data objek/array, dan apa keterbatasan `localStorage` dibandingkan database di server?
4. Tulis jawaban seluruh 5 pertanyaan **Self-Reflection** Lesson 03 di bagian akhir `REPORT.md`.

---

## Bonus (Opsional)

1. Tambahkan bagian kecil **"GitHub Profile Live Card"** menggunakan `fetch` ke `https://api.github.com/users/<username-anda>` dengan `async/await` yang menampilkan avatar, jumlah repo publik, dan link profil — lengkap dengan status *Loading...* dan penanganan error (`try/catch`) jika offline/rate-limited.
2. Tambahkan **Scroll Progress Bar** tipis di paling atas layar yang lebarnya (`0%–100%`) mengikuti posisi scroll halaman.

## Rubrik Penilaian

| Komponen | Bobot |
| -------- | ----- |
| Task 1 — `js-exercises.js` & test cases | 20% |
| Task 2 — Theme toggle (`localStorage`) & mobile menu | 20% |
| Task 3 — Data-driven projects, filter, & live search | 25% |
| Task 4 — Form validation interaktif | 20% |
| Task 5 — Clean console, screenshots, & `REPORT.md` | 15% |
| Bonus | +10% |
