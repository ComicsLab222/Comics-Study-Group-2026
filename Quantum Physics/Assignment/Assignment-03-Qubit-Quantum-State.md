# Assignment 03 — Qubit & Quantum State

> 📅 **Periode:** 23–28 Oktober 2026 · ⏰ **Deadline:** 28 Oktober 2026, 23:59 WIB
> 📚 **Materi terkait:** [Lesson 03 — Qubit & Quantum State](../Resource/Lesson-03-Qubit-Quantum-State.md)

## Tujuan

Assignment ini menguji pemahaman Anda tentang representasi geometri qubit pada Bloch sphere, perbedaan global vs relative phase, sistem multi-qubit (tensor product & separabilitas), density matrix, serta implementasi visualisasi dan analisis numeriknya menggunakan NumPy dan Matplotlib.

## Deliverables

Upload deliverables ke repository GitHub masing-masing dengan ketentuan:
- **Format nama repository:** `<nama>-CSG-2026` (contoh: `budi-CSG-2026`; CSG = *Comics Study Group*).
- **README.md:** Wajib menyertakan file `README.md` pada root repository yang berisi deskripsi repository (format dibebaskan).
- **Struktur folder:** Masukkan deliverables ke dalam folder:

```text
assignment-03/
├── answers.md / answers.pdf    ← Task 1–3 (langkah manual lengkap; scan tulisan tangan diperbolehkan)
└── bloch_multiqubit.ipynb      ← Task 4–5 + refleksi (notebook sudah dijalankan, output & plot terlihat)
```

> [!IMPORTANT]
> Task 1–3 **wajib dikerjakan manual** dengan langkah perhitungan lengkap. Anda boleh memverifikasi hasil angka dengan NumPy, tetapi nilai penuh hanya diberikan jika alur penurunannya dituliskan jelas.

---

## Task 1 — Conceptual Questions

Jawab dengan kata-kata Anda sendiri (3–5 kalimat per soal) di `answers.md`.

1. Jelaskan perbedaan utama antara **probabilistic bit** (seperti lemparan koin 50/50) dan **qubit** dalam hal representasi state dan kemampuan berinterferensi.
2. Apa perbedaan **global phase** dan **relative phase**? Berikan contoh dua state yang hanya berbeda relative phase, serta bagaimana cara membedakannya secara eksperimental.
3. Mengapa state yang ortogonal seperti $|0\rangle$ dan $|1\rangle$ (sudut $90^\circ$ di $\mathbb{C}^2$) digambarkan terpisah $180^\circ$ (antipodal) di permukaan Bloch sphere?
4. Jelaskan perbedaan fisis antara pure state $|+\rangle$ dan mixed state $\rho = \frac{1}{2}|0\rangle\langle 0| + \frac{1}{2}|1\rangle\langle 1|$. Di mana posisi masing-masing pada Bloch sphere?
5. Apa yang dinyatakan oleh **No-Cloning Theorem** dan mengapa hal ini penting untuk keamanan komunikasi kuantum?

## Task 2 — Bloch Sphere & Fase (Manual)

1. Ubah keempat state berikut ke bentuk standar $\cos\frac{\theta}{2}|0\rangle + e^{i\phi}\sin\frac{\theta}{2}|1\rangle$ (hilangkan global phase jika perlu), tentukan sudut $(\theta, \phi)$, lalu hitung **Bloch vector** $(x, y, z)$ masing-masing:
   - $|\psi_1\rangle = \frac{1}{\sqrt{2}}(|0\rangle - i|1\rangle)$
   - $|\psi_2\rangle = \frac{1}{2}|0\rangle + \frac{\sqrt{3}}{2}i|1\rangle$
   - $|\psi_3\rangle = \frac{i}{\sqrt{2}}(|0\rangle + |1\rangle)$
   - $|\psi_4\rangle = \cos\frac{\pi}{6}|0\rangle + e^{i\pi/3}\sin\frac{\pi}{6}|1\rangle$
2. Tunjukkan bahwa $|\psi_3\rangle$ menghasilkan Bloch vector yang **identik** dengan $|+\rangle$, dan jelaskan alasannya.
3. Tentukan state $|\psi_4^\perp\rangle$ yang **ortogonal** terhadap $|\psi_4\rangle$ ($\langle\psi_4|\psi_4^\perp\rangle = 0$), ubah ke bentuk standar Bloch, dan verifikasi bahwa Bloch vector-nya sama dengan $-\vec{r}_4$.

## Task 3 — Multi-Qubit, Separability, & Density Matrix (Manual)

1. Hitung vektor kolom 4-komponen secara eksplisit dari:
   - (a) $|+\rangle \otimes |1\rangle$
   - (b) $|-\rangle \otimes |+\rangle$
2. Gunakan kriteria separabilitas 2-qubit ($c_{00}c_{11} = c_{01}c_{10}$) untuk menentukan mana state di bawah ini yang **separable** dan mana yang **entangled**. Untuk yang separable, tuliskan faktorisasinya dalam bentuk $|\psi_A\rangle \otimes |\psi_B\rangle$:
   - (a) $\frac{1}{2}(|00\rangle + |01\rangle + |10\rangle + |11\rangle)$
   - (b) $\frac{1}{2}(|00\rangle + |01\rangle + |10\rangle - |11\rangle)$
   - (c) $\frac{1}{\sqrt{5}}|00\rangle + \frac{2}{\sqrt{5}}|11\rangle$
   - (d) $\frac{1}{\sqrt{2}}|01\rangle + \frac{i}{\sqrt{2}}|11\rangle$
3. Hitung matriks $2\times 2$ untuk $\rho_{\text{pure}} = |+\rangle\langle +|$ dan $\rho_{\text{mix}} = \frac{1}{2}|0\rangle\langle 0| + \frac{1}{2}|1\rangle\langle 1|$, lalu hitung purity $\text{Tr}(\rho^2)$ masing-masing.
4. Tuliskan ulang pembuktian lengkap **No-Cloning Theorem** dengan argumen inner product untuk sembarang state tidak ortogonal $|\psi\rangle$ dan $|\phi\rangle$.

## Task 4 — Notebook: 3D Bloch Sphere Visualizer & Relative Phase Explorer

Buat notebook `bloch_multiqubit.ipynb` menggunakan **NumPy & Matplotlib**:

1. Implementasikan fungsi `bloch_coords(psi)` yang menerima state 1-qubit (ternormalisasi otomatis) dan mengembalikan $(x, y, z)$, disertai minimal 3 `assert` test menggunakan state kardinal.
2. Implementasikan fungsi `plot_bloch_sphere(states_dict)` yang menggambar bola wireframe 3D beserta sumbu X, Y, Z dan mem-plot panah vektor dari dictionary label → ket.
3. Plot ke-6 state kardinal ($|0\rangle, |1\rangle, |+\rangle, |-\rangle, |+i\rangle, |-i\rangle$) **ditambah** state $|\psi_2\rangle, |\psi_4\rangle, |\psi_4^\perp\rangle$ dari Task 2 (boleh dalam 2 subplot agar tidak penuh sesak).
4. Untuk keluarga state $|\psi(\phi)\rangle = \frac{1}{\sqrt{2}}(|0\rangle + e^{i\phi}|1\rangle)$ dengan $\phi \in [0, 2\pi]$:
   - Hitung dan plot dalam satu grafik 2D: $P(0)$, $P(1)$, $P(+)$, $P(-)$, $P(+i)$, dan $P(-i)$ sebagai fungsi $\phi$.
   - Jelaskan pola grafik yang terlihat di markdown cell di bawah plot!

## Task 5 — Notebook: Multi-Qubit Scaling & Entanglement Checker

Masih di `bloch_multiqubit.ipynb`:

1. Implementasikan fungsi `is_separable_2qubit(psi)` dan uji dengan `assert` pada keempat state dari Task 3 no. 2 **serta** keempat Bell states ($|\Phi^\pm\rangle, |\Psi^\pm\rangle$).
2. Buat program untuk menghitung kebutuhan RAM jika kita menyimpan satu vector state $n$-qubit di Python menggunakan tipe data `complex128` (`16 byte` per amplitudo), untuk $n = 1, 2, \dots, 50$.
   - Plot kebutuhan memori (dalam GB, **sumbu-y log scale**) terhadap jumlah qubit $n$.
   - Gambar garis horizontal di `16 GB` dan `1 TB`, lalu cetak nilai **$n$ maksimum** yang masih muat di laptop ber-RAM 16 GB.
3. Di bagian paling akhir `bloch_multiqubit.ipynb` (atau di `answers.md`), jawab seluruh 5 pertanyaan **Self-Reflection** dari Lesson 03.

---

## Bonus (Opsional)

1. Implementasikan fungsi **partial trace** sederhana untuk state 2-qubit sehingga Anda dapat menghitung reduced density matrix $\rho_A = \text{Tr}_B(|\Psi\rangle\langle\Psi|)$ dan purity $\text{Tr}(\rho_A^2)$ untuk state separable vs $|\Phi^+\rangle$. Apa kesimpulan Anda tentang purity subsistem dari state ter-entangle?
2. Animasikan lintasan di Bloch sphere (atau plot jejak titik) saat $\theta$ tetap $\pi/2$ dan $\phi$ berputar $0 \to 2\pi$.

## Rubrik Penilaian

| Komponen | Bobot |
| -------- | ----- |
| Task 1 — Conceptual questions | 15% |
| Task 2 — Bloch sphere & fase (manual) | 25% |
| Task 3 — Multi-qubit, separability, & density matrix (manual) | 20% |
| Task 4 — Notebook: 3D Bloch sphere & phase explorer | 20% |
| Task 5 — Notebook: scaling, entanglement checker, & refleksi | 20% |
| Bonus | +10% |
