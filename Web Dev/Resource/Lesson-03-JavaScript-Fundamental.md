# Lesson 03 — JavaScript Fundamental

> 📅 **Self-study 3:** 23–28 Oktober 2026 · 💬 Dibahas pada **Meeting 2 (5 November)**

## Learning Objectives

Setelah menyelesaikan materi ini, peserta mampu:

- Menghubungkan file JavaScript eksternal ke dokumen HTML secara tepat menggunakan `defer`.
- Menggunakan variable (`const`, `let`), tipe data primitif maupun objek, template literal, serta control flow dengan tepat.
- Menulis function dan arrow function serta memahami **block scope**.
- Mengolah data menggunakan **Array** dan **Object** modern (destructuring, spread, `.map()`, `.filter()`, `.find()`, `.reduce()`).
- Memanipulasi **DOM (Document Object Model)** secara aman menggunakan `querySelector`, `textContent`, `classList`, dan `createElement`.
- Menangani interaksi pengguna dengan **Event Listener**, **event delegation**, dan **validasi form interaktif**.
- Menyimpan state di browser menggunakan **`localStorage` + JSON** serta mengenal dasar **`fetch` / `async-await`** dan debugging di Browser DevTools.

## Prerequisites

**Materi prasyarat**

- [Lesson 01 — Web Fundamental](Lesson-01-Web-Fundamental.md): cara browser me-render DOM & CSSOM, penggunaan DevTools Console & Network.
- [Lesson 02 — HTML & CSS](Lesson-02-HTML-CSS.md): struktur HTML semantik, CSS selector, CSS custom properties (`:root`), responsive layout.

**Tools yang diperlukan**

- **Visual Studio Code** + extension **Live Server**.
- Browser modern (**Chrome / Edge / Firefox**) dengan DevTools (tab **Console**, **Application**, **Sources**, **Network**).
- Opsional: [Node.js LTS](https://nodejs.org/) untuk menjalankan script JavaScript latihan di terminal (`node file.js`).

## Learning Materials

### 1. Menghubungkan JavaScript ke HTML

Cara terbaik memuat JavaScript adalah file eksternal di `<head>` dengan atribut **`defer`**:

```html
<head>
  <meta charset="UTF-8" />
  <title>Portfolio Saya</title>
  <link rel="stylesheet" href="style.css" />
  <script src="script.js" defer></script>
</head>
```

Mengapa `defer`? Browser men-download `script.js` secara paralel sambil tetap mem-parsing HTML, lalu mengeksekusinya **setelah seluruh DOM selesai dibangun**. Tanpa `defer`, `document.querySelector(...)` di `<head>` akan mengembalikan `null` karena elemen HTML di `<body>` belum ada.

### 2. Variable & Tipe Data

| Keyword | Dapat Di-reassign? | Scope | Rekomendasi |
| ------- | ------------------ | ----- | ----------- |
| `const` | Tidak | Block (`{ }`) | **Default — gunakan ini** selama nilai tidak di-reassign |
| `let` | Ya | Block (`{ }`) | Gunakan untuk counter atau nilai yang berubah |
| `var` | Ya | Function (rentan bug *hoisting*) | ❌ Hindari di kode modern |

> [!NOTE]
> `const` mencegah *reassignment* variable (`items = []`), tetapi isi array atau properti object di dalamnya tetap dapat dimodifikasi (`items.push("baru")`).

**Tipe data utama:** `string`, `number` (integer maupun desimal), `boolean`, `undefined`, `null`, `object` (termasuk `Array`). Gunakan **template literal** (backtick `` `...` ``) untuk menyisipkan ekspresi:

```javascript
const name = "Budi";
const score = 95;
console.log(`Halo, ${name}! Skor Anda: ${score}/100`);
```

### 3. Operator & Control Flow

- **Selalu gunakan strict equality (`===` dan `!==`)**, bukan `==`! `===` membandingkan nilai sekaligus tipe data:
  ```javascript
  5 === "5"   // false (berbeda tipe: number vs string)
  5 == "5"    // true  (type coercion otomatis — sering memicu bug!)
  ```
- **Truthy & Falsy:** Nilai yang dianggap `false` dalam kondisi `if` hanya 6: `false`, `0`, `""` (string kosong), `null`, `undefined`, dan `NaN`. Selain itu (termasuk `[]` dan `{}`) dianggap `true`.
- **Loop & kondisi:**

```javascript
const statusLabel = score >= 75 ? "Lulus" : "Ulang";  // ternary operator

const tracks = ["Cluster", "Quantum", "Web Dev"];
for (const track of tracks) {
  console.log(`Track: ${track}`);
}
```

### 4. Functions & Scope

```javascript
// Function declaration
function greet(name = "Peserta") {
  return `Selamat datang, ${name}!`;
}

// Arrow function (ringkas, sangat sering dipakai di callback & array methods)
const add = (a, b) => a + b;
```

Variable yang dideklarasikan dengan `let` atau `const` di dalam `{ ... }` (seperti di dalam `if`, `for`, atau function) hanya hidup di dalam blok tersebut (**block scope**).

### 5. Arrays & Objects (ES6+)

Data di aplikasi web nyata hampir selalu berbentuk **array of objects** (mirip data JSON dari REST API):

```javascript
const projects = [
  { id: 1, title: "Cluster Monitor", track: "cluster", stars: 12 },
  { id: 2, title: "Bloch Visualizer", track: "quantum", stars: 25 },
  { id: 3, title: "Personal Portfolio", track: "webdev", stars: 18 },
];

// Destructuring & spread
const { title, track } = projects[0];
const updated = { ...projects[0], stars: 13 };  // salin + ubah tanpa mutasi objek asli

// .filter() → array baru berisi elemen yang lolos kondisi
const webProjects = projects.filter((p) => p.track === "webdev");

// .map() → array baru hasil transformasi setiap elemen
const titles = projects.map((p) => p.title);

// .find() → objek PERTAMA yang cocok (atau undefined)
const bloch = projects.find((p) => p.id === 2);

// .reduce() → mengakumulasi menjadi satu nilai (misal total stars)
const totalStars = projects.reduce((sum, p) => sum + p.stars, 0);
```

### 6. DOM Manipulation

Browser mengubah HTML menjadi pohon objek di memory bernama **DOM (*Document Object Model*)** yang dapat dibaca dan diubah JavaScript:

```text
document
 └── <html>
      ├── <head>
      └── <body>
           ├── <header> ──► <button id="theme-toggle">
           └── <main>   ──► <div id="project-grid">
```

```javascript
// 1. Memilih elemen (gunakan CSS selector)
const btn = document.querySelector("#theme-toggle");
const cards = document.querySelectorAll(".card");

// 2. Mengubah teks & class secara aman
btn.textContent = "🌙 Dark Mode";
document.body.classList.toggle("dark-theme");

// 3. Membuat elemen baru dari data
const li = document.createElement("li");
li.textContent = "Belajar DOM API";
li.classList.add("skill-item");
document.querySelector("#skills-list").append(li);
```

> [!CAUTION]
> **Keamanan XSS:** Selalu gunakan **`textContent`** ketika menyisipkan teks yang berasal dari input pengguna atau data eksternal. Jangan gunakan `innerHTML` pada input user karena tag `<script>` atau `<img onerror="...">` bisa dieksekusi di browser (*Cross-Site Scripting / XSS*).

### 7. Events & Event Handling

JavaScript di browser bersifat *event-driven*: ia menunggu aksi pengguna (`click`, `input`, `submit`, `keydown`), lalu menjalankan fungsi callback.

```javascript
const searchInput = document.querySelector("#search-input");
searchInput.addEventListener("input", (event) => {
  const keyword = event.target.value.trim().toLowerCase();
  console.log("User mengetik:", keyword);
});
```

**Event Delegation:** Jika Anda memiliki banyak tombol filter atau card yang dibuat secara dinamis, pasang **satu** listener di elemen induknya daripada memasang puluhan listener satu per satu:

```javascript
const filterBar = document.querySelector("#filter-bar");
filterBar.addEventListener("click", (event) => {
  const btn = event.target.closest("button[data-track]");
  if (!btn) return;
  const selectedTrack = btn.dataset.track;  // membaca atribut data-track="..."
  renderProjects(selectedTrack);
});
```

### 8. Form Validation Interaktif

Secara default, menekan tombol Submit di `<form>` akan me-refresh halaman. Cegah perilaku tersebut dengan `event.preventDefault()`, validasi isi input, lalu tampilkan pesan error tepat di bawah field terkait:

```javascript
const form = document.querySelector("#contact-form");
const nameInput = document.querySelector("#name");
const nameError = document.querySelector("#name-error");

form.addEventListener("submit", (event) => {
  event.preventDefault();
  const nameValue = nameInput.value.trim();

  if (nameValue.length < 3) {
    nameError.textContent = "Nama minimal terdiri dari 3 karakter.";
    nameInput.focus();
    return;
  }
  nameError.textContent = "";
  // Lanjutkan proses submit...
});
```

### 9. Web Storage (`localStorage`) & JSON

Variable JavaScript hilang saat halaman di-refresh. Untuk menyimpan preferensi (seperti tema Dark/Light atau daftar catatan sederhana) di browser pengguna, gunakan **`localStorage`** yang menyimpan pasangan key–value berupa **string**:

```javascript
// Simpan & baca string sederhana
localStorage.setItem("theme", "dark");
const savedTheme = localStorage.getItem("theme");  // "dark" atau null

// Untuk menyimpan Array atau Object, konversi ke string JSON dulu!
const settings = { theme: "dark", fontSize: 16 };
localStorage.setItem("userSettings", JSON.stringify(settings));

const raw = localStorage.getItem("userSettings");
const parsed = raw ? JSON.parse(raw) : { theme: "light", fontSize: 16 };
```

Anda dapat melihat, mengedit, dan menghapus isi `localStorage` di **DevTools → Application → Local Storage**.

### 10. Pengantar Asynchronous JS (`fetch` & `async/await`)

Mengambil data dari server/API membutuhkan waktu (tidak instan). JavaScript menggunakan **Promise** dan sintaks **`async/await`** agar halaman tidak membeku saat menunggu respons jaringan:

```javascript
async function loadGitHubUser(username) {
  try {
    const response = await fetch(`https://api.github.com/users/${username}`);
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    const data = await response.json();
    console.log(data.name, data.public_repos);
  } catch (error) {
    console.error("Gagal mengambil data:", error.message);
  }
}
```

Konsep ini akan menjadi jembatan utama menuju materi **Backend & REST API** di Lesson 05–06.

### 11. Debugging dengan Browser DevTools

- `console.log({ variable })` atau `console.table(arrayOfObjects)` untuk melihat struktur data rapi.
- Baca **stack trace** pesan error merah di Console: baris pertama menyebutkan jenis error (`TypeError: Cannot read properties of null`), dan file:baris di sisi kanan menunjukkan lokasi tepat kesalahannya.
- Gunakan tab **Sources** → klik nomor baris untuk memasang **breakpoint**, lalu jalankan kode langkah demi langkah (*Step Over*).

## Guided Practice

**Step 1 — Latihan array & object di Console (atau Node.js)**

Buka DevTools Console (atau jalankan `node` di terminal), ketik:

```javascript
const students = [
  { name: "Andi", track: "cluster", score: 85 },
  { name: "Budi", track: "quantum", score: 72 },
  { name: "Citra", track: "webdev", score: 92 },
  { name: "Dewi", track: "webdev", score: 88 },
];

const webNames = students
  .filter((s) => s.track === "webdev")
  .map((s) => s.name);
console.log(webNames);

const avg = students.reduce((acc, s) => acc + s.score, 0) / students.length;
console.log("Rata-rata:", avg);
```

**Step 2 — Siapkan folder `week03-practice/`**

Buat `index.html`, `style.css`, dan `script.js` di VS Code, hubungkan `<script src="script.js" defer></script>`, lalu buka via **Live Server**.

**Step 3 — Theme Toggle dengan `localStorage`**

Di `index.html`:

```html
<button id="theme-btn" type="button">🌙 Dark Mode</button>
<main>
  <h1>Project Showcase</h1>
  <div id="filter-bar">
    <button type="button" data-track="all">Semua</button>
    <button type="button" data-track="webdev">Web Dev</button>
    <button type="button" data-track="quantum">Quantum</button>
    <button type="button" data-track="cluster">Cluster</button>
  </div>
  <input id="search-box" type="search" placeholder="Cari project..." />
  <div id="project-list"></div>
</main>
```

Di `style.css`, definisikan `.dark { background: #0f172a; color: #e2e8f0; }`. Di `script.js`:

```javascript
const themeBtn = document.querySelector("#theme-btn");

function applyTheme(theme) {
  const isDark = theme === "dark";
  document.body.classList.toggle("dark", isDark);
  themeBtn.textContent = isDark ? "☀️ Light Mode" : "🌙 Dark Mode";
}

applyTheme(localStorage.getItem("theme") || "light");

themeBtn.addEventListener("click", () => {
  const next = document.body.classList.contains("dark") ? "light" : "dark";
  localStorage.setItem("theme", next);
  applyTheme(next);
});
```

Refresh browser dan periksa apakah tema tetap bertahan!

**Step 4 — Render dinamis, filter kategori, & live search**

Tambahkan di `script.js`:

```javascript
const projects = [
  { title: "Linux Monitor Script", track: "cluster", desc: "Monitoring CPU dan RAM." },
  { title: "Bloch Sphere Plotter", track: "quantum", desc: "Visualisasi 3D state qubit." },
  { title: "Personal Portfolio", track: "webdev", desc: "Website semantik & responsive." },
  { title: "SSH Sync Tool", track: "cluster", desc: "Otomatisasi rsync antar node." },
];

let currentTrack = "all";
const listEl = document.querySelector("#project-list");
const searchBox = document.querySelector("#search-box");

function renderProjects() {
  const query = searchBox.value.trim().toLowerCase();
  const filtered = projects.filter((p) => {
    const matchTrack = currentTrack === "all" || p.track === currentTrack;
    const matchQuery = p.title.toLowerCase().includes(query) || p.desc.toLowerCase().includes(query);
    return matchTrack && matchQuery;
  });

  listEl.replaceChildren();
  if (filtered.length === 0) {
    const empty = document.createElement("p");
    empty.textContent = "Tidak ada project yang cocok.";
    listEl.append(empty);
    return;
  }

  for (const item of filtered) {
    const card = document.createElement("article");
    const h2 = document.createElement("h2");
    const p = document.createElement("p");
    h2.textContent = `${item.title} [${item.track}]`;
    p.textContent = item.desc;
    card.append(h2, p);
    listEl.append(card);
  }
}

document.querySelector("#filter-bar").addEventListener("click", (e) => {
  const btn = e.target.closest("button[data-track]");
  if (!btn) return;
  currentTrack = btn.dataset.track;
  renderProjects();
});

searchBox.addEventListener("input", renderProjects);
renderProjects();
```

**Step 5 — Eksperimen `fetch` GitHub API**

Buka Console pada halaman Live Server Anda dan panggil fungsi `loadGitHubUser("<username-anda>")` dari Bagian 10, lalu lihat request HTTP yang terjadi di tab **Network**.

## Assignment (Referencing ke /Assignment)

Kerjakan **[Assignment 03 — JavaScript Fundamental](../Assignment/Assignment-03-JavaScript-Fundamental.md)**. Deadline: **28 Oktober 2026, 23:59 WIB**.

- [ ] Task 1 — JavaScript Logic & Array/Object Drills (`js-exercises.js`)
- [ ] Task 2 — Upgrade Portfolio: Theme Toggle (`localStorage`) & Mobile Menu
- [ ] Task 3 — Data-Driven Projects: Render, Filter, & Live Search
- [ ] Task 4 — Form Validation Interaktif
- [ ] Task 5 — Debugging, Clean Console, & `REPORT.md`

## Self-Reflection

1. Apa konsep utama yang dipelajari?
2. Apa kesulitan yang ditemukan?
3. Mengapa `textContent` dan `document.createElement` lebih disarankan daripada menyusun string HTML lalu memasukkannya ke `innerHTML` saat menampilkan data dari pengguna?
4. Bagaimana kombinasi `localStorage` + JSON membantu Anda membuat halaman web yang terasa "ingat" preferensi pengguna meskipun backend belum ada?
5. Apa yang ingin Anda tanyakan atau diskusikan pada Meeting 2 (5 November)?

## Further Reading

- [MDN Web Docs — JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [JavaScript.info — The Modern JavaScript Tutorial](https://javascript.info/) — Bagian 1 (The JavaScript Language) & Bagian 2 (Browser: Document, Events, Interfaces).
- [MDN — Introduction to the DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)
- [Eloquent JavaScript (4th ed., gratis online)](https://eloquentjavascript.net/)
- [Chrome DevTools — Debug JavaScript](https://developer.chrome.com/docs/devtools/javascript/)
