# Assignment 04 — Quantum Measurement

> 📅 **Periode:** 29 Oktober–4 November 2026 · ⏰ **Deadline:** 4 November 2026, 23:59 WIB
> 📚 **Materi terkait:** [Lesson 04 — Quantum Measurement](../Resource/Lesson-04-Quantum-Measurement.md)

## Tujuan

Assignment ini menguji pemahaman Anda tentang formulasi projective measurement (projector, Born rule, collapse), expectation value dan Robertson uncertainty relation, partial measurement pada sistem multi-qubit, serta penerapannya dalam quantum state tomography dan protokol kriptografi kuantum BB84.

## Deliverables

Upload deliverables ke repository GitHub masing-masing dengan ketentuan:
- **Format nama repository:** `<nama>-CSG-2026` (contoh: `budi-CSG-2026`; CSG = *Comics Study Group*).
- **README.md:** Wajib menyertakan file `README.md` pada root repository yang berisi deskripsi repository (format dibebaskan).
- **Struktur folder:** Masukkan deliverables ke dalam folder:

```text
assignment-04/
├── answers.md / answers.pdf    ← Task 1–3 (langkah manual lengkap; scan tulisan tangan diperbolehkan)
└── measurement_lab.ipynb       ← Task 4–5 + refleksi (notebook sudah dijalankan, output & plot terlihat)
```

> [!IMPORTANT]
> Task 1–3 **wajib dikerjakan manual** dengan langkah perhitungan lengkap. Anda boleh memverifikasi angka dengan NumPy, tetapi penilaian utama ada pada langkah penurunan matematis.

---

## Task 1 — Conceptual Questions

Jawab dengan kata-kata Anda sendiri (3–5 kalimat per soal) di `answers.md`.

1. Apa perbedaan mendasar antara **evolusi unitary** (quantum gate) dan **quantum measurement** (collapse) dalam hal determinisme dan reversibilitas?
2. Jelaskan hasil eksperimen Stern–Gerlach berurutan $Z \to X \to Z$ pada partikel awal $|0\rangle$. Mengapa pengukuran $X$ di tengah mengubah distribusi hasil $Z$ terakhir?
3. Mengapa mengukur suatu qubit pada basis $X$ secara matematis dan statistik sama dengan menerapkan gate Hadamard $H$ lalu mengukur pada basis $Z$?
4. Alice dan Bob masing-masing memegang satu qubit dari pasangan Bell state $|\Phi^+\rangle$. Mengapa Alice tidak bisa mengirim sinyal 1 bit ("Ya"/"Tidak") ke Bob secara seketika (*faster-than-light*) hanya dengan memilih apakah ia mengukur qubit-nya atau tidak?
5. Bagaimana protokol **BB84** memanfaatkan konsep pengukuran pada basis tidak kompatibel untuk mendeteksi keberadaan penyadap (**Eve**)?

## Task 2 — Projector, Expectation Value, & Uncertainty (Manual)

Diberikan state 1-qubit:

$$
|\psi\rangle = \frac{3}{5}|0\rangle + \frac{4i}{5}|1\rangle
$$

1. Pastikan terlebih dahulu bahwa $|\psi\rangle$ ternormalisasi.
2. Untuk pengukuran dalam **basis $X$**:
   - (a) Konstruksikan matriks projector $P_+ = |+\rangle\langle +|$ dan $P_- = |-\rangle\langle -|$. Verifikasi bahwa $P_+^2 = P_+$, $P_+ P_- = 0$, dan $P_+ + P_- = I$.
   - (b) Hitung probabilitas $P(+)$ dan $P(-)$ menggunakan $p(k) = \langle\psi|P_k|\psi\rangle$.
   - (c) Tuliskan state sistem tepat setelah pengukuran jika hasil yang keluar adalah $+1$.
3. Hitung **expectation value** $\langle X\rangle, \langle Y\rangle, \langle Z\rangle$ dan **standard deviation** $\Delta X, \Delta Y, \Delta Z$ untuk state $|\psi\rangle$. *(Ingat: $X^2 = Y^2 = Z^2 = I$.)*
4. Verifikasi apakah **Robertson uncertainty relation** berlaku untuk pasangan $(X, Y)$ dan $(Z, X)$ pada state $|\psi\rangle$:
   $$
   \Delta A \, \Delta B \geq \frac{1}{2}\left|\langle\psi|[A, B]|\psi\rangle\right|
   $$
   Apakah pertidaksamaannya menjadi **persamaan** ($=$) untuk salah satu atau kedua pasangan tersebut?
5. Buktikan secara aljabar bahwa untuk **sembarang** state 1-qubit $|\chi\rangle$, berlaku:
   $$
   |\langle +|\chi\rangle|^2 = |\langle 0|H|\chi\rangle|^2
   $$

## Task 3 — Partial Measurement & Multi-Qubit Collapse (Manual)

1. Diberikan state 2-qubit:
   $$
   |\Psi\rangle = \frac{1}{2}|00\rangle + \frac{1}{2}|01\rangle + \frac{1}{\sqrt{2}}|10\rangle
   $$
   - (a) Verifikasi bahwa $|\Psi\rangle$ ternormalisasi.
   - (b) Kita hanya mengukur **qubit 1** di computational basis ($Z$) menggunakan projector $P_0^{(1)} = |0\rangle\langle 0| \otimes I$ dan $P_1^{(1)} = |1\rangle\langle 1| \otimes I$. Hitung probabilitas $p(0)$ dan $p(1)$, serta state gabungan $|\Psi'\rangle$ setelah collapse untuk masing-masing hasil.
   - (c) Jika qubit 1 terukur bernilai `0`, lalu kita lanjut mengukur **qubit 2** di **basis $X$**, berapa probabilitas mendapat hasil $+$ dan $-$?
2. Sekarang tinjau **singlet Bell state**:
   $$
   |\Psi^-\rangle = \frac{1}{\sqrt{2}}\left(|01\rangle - |10\rangle\right)
   $$
   - Hitung probabilitas dan post-measurement state jika **qubit 1** diukur di basis $Z$. Apa hubungan hasil qubit 2 terhadap hasil qubit 1?

## Task 4 — Notebook: Measurement Simulator & 1-Qubit State Tomography

Buat notebook `measurement_lab.ipynb` menggunakan **NumPy & Matplotlib**:

1. Buat fungsi `measure_in_basis(state, projectors, labels, rng)` yang mengembalikan `(hasil, collapsed_state)`.
2. Verifikasi secara statistik ($10{,}000$ pengulangan) perbedaan eksperimen Stern–Gerlach $Z \to Z$ vs $Z \to X \to Z$ dimulai dari $|0\rangle$, dan tampilkan perbandingannya dalam bar chart.
3. Implementasikan fungsi **1-qubit quantum state tomography** `tomography(psi_true, shots_per_basis, rng)`:
   - Tidak boleh langsung membaca elemen `psi_true` untuk menebak jawabannya — fungsi hanya boleh memanggil simulasi pengukuran di basis $Z$, $X$ (terapkan $H$ lalu ukur $Z$), dan $Y$ (terapkan $H S^\dagger$ lalu ukur $Z$).
   - Kembalikan estimasi Bloch vector $\vec{r}_{\text{est}} = (\hat{x}, \hat{y}, \hat{z})$.
4. Uji fungsi tomography tersebut pada state rahasia:
   $$
   |\psi_{\text{secret}}\rangle = \cos\left(\frac{\pi}{5}\right)|0\rangle + e^{i 2\pi/3}\sin\left(\frac{\pi}{5}\right)|1\rangle
   $$
   untuk $N \in \{50, 100, 500, 1000, 5000, 10000\}$ shots per basis. Plot error rekonstruksi $\|\vec{r}_{\text{est}} - \vec{r}_{\text{true}}\|$ terhadap $N$ (sumbu-x log scale) dan beri interpretasi singkat.

## Task 5 — Notebook: Simulasi Protokol BB84 (QKD) & Self-Reflection

Masih di `measurement_lab.ipynb`:

1. Buat simulator protokol **BB84** untuk $N = 500$ qubit yang mendukung parameter `eve_intercept_rate` $\in [0.0, 1.0]$ (probabilitas Eve menyadap tiap qubit yang lewat).
2. Variasikan `eve_intercept_rate` pada $[0.0, 0.25, 0.5, 0.75, 1.0]$ (rata-ratakan masing-masing minimal 20 trial agar kurva mulus).
3. Plot **QBER (Quantum Bit Error Rate)** hasil simulasi terhadap `eve_intercept_rate`, lalu tambahkan garis kurva teoritis $\text{QBER}_{\text{theory}} = 0.25 \times p_{\text{eve}}$ pada grafik yang sama.
4. Jelaskan di markdown cell mengapa kemiringan garisnya adalah $0.25$ (25% error ketika $p_{\text{eve}} = 1.0$).
5. Di bagian paling akhir `measurement_lab.ipynb` (atau di `answers.md`), jawab seluruh 5 pertanyaan **Self-Reflection** dari Lesson 04.

---

## Bonus (Opsional)

1. Implementasikan variasi protokol **E91 / Bell correlation**: buat state $|\Phi^+\rangle$, ukur qubit 1 di sudut $\theta_A$ dan qubit 2 di sudut $\theta_B$ pada bidang X-Z, lalu verifikasi secara numerik bahwa korelasi $E(\theta_A, \theta_B) = -\cos(\theta_A - \theta_B)$ atau $+\cos(\theta_A - \theta_B)$ (sesuai definisi basis yang Anda pilih) untuk $|\Phi^+\rangle$.
2. Pada tomography Task 4, tambahkan fungsi untuk merekonstruksi **density matrix** $\hat{\rho} = \frac{1}{2}(I + \hat{x}X + \hat{y}Y + \hat{z}Z)$ dan cek apakah kadang $\|\vec{r}_{\text{est}}\| > 1$ akibat fluktuasi statistik *finite shots*.

## Rubrik Penilaian

| Komponen | Bobot |
| -------- | ----- |
| Task 1 — Conceptual questions | 15% |
| Task 2 — Projector, expectation value, & uncertainty (manual) | 25% |
| Task 3 — Partial measurement & collapse (manual) | 20% |
| Task 4 — Notebook: simulator & state tomography | 20% |
| Task 5 — Notebook: BB84 simulation & self-reflection | 20% |
| Bonus | +10% |
