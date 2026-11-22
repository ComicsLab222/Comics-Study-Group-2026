# Lesson 04 — Quantum Measurement

> 📅 **Self-study 4:** 29 Oktober–4 November 2026 · 💬 Dibahas pada **Meeting 2 (5 November)**

## Learning Objectives

Setelah menyelesaikan materi ini, peserta mampu:

- Merumuskan **postulat pengukuran kuantum** (projective / von Neumann measurement) menggunakan **projection operators** $P_k$.
- Menghitung probabilitas hasil pengukuran (**Born rule**) dan **post-measurement state** (state collapse).
- Menjelaskan fenomena **measurement disturbance** pada pengukuran berurutan di basis tidak kompatibel (eksperimen **Stern–Gerlach**).
- Melakukan pengukuran di basis sembarang ($X$, $Y$) dengan merotasikan state terlebih dahulu sebelum diukur di computational basis ($Z$).
- Menghitung **expectation value** $\langle A\rangle$ dan **standard deviation** $\Delta A$ suatu observable.
- Menggunakan **Robertson uncertainty relation** untuk menghubungkan commutator $[A, B]$ dengan batas ketidakpastian $\Delta A\,\Delta B$.
- Menghitung hasil **partial measurement** pada sistem multi-qubit dan menganalisis korelasi pada Bell state (serta mengapa entanglement tidak memungkinkan komunikasi *faster-than-light*).
- Mengimplementasikan **quantum state tomography** 1-qubit dan menyimulasikan protokol kriptografi kuantum **BB84** dengan NumPy.

## Prerequisites

**Materi prasyarat**

- [Lesson 02 — Linear Algebra for Quantum Mechanics](Lesson-02-Linear-Algebra-QM.md): Hermitian, unitary, eigenvalue/eigenvector, commutator, outer product.
- [Lesson 03 — Qubit & Quantum State](Lesson-03-Qubit-Quantum-State.md): Bloch sphere, relative phase, multi-qubit, entanglement.

**Tools yang diperlukan**

- Python 3.10+ dengan `numpy` dan `matplotlib`, atau [Google Colab](https://colab.research.google.com/).

## Learning Materials

### 1. Postulat Pengukuran Kuantum (Projective Measurement)

Dalam mekanika kuantum, setiap besaran fisis yang dapat diukur (**observable**) direpresentasikan oleh operator **Hermitian** $A$. Berdasarkan *spectral theorem*, $A$ dapat didekomposisi ke dalam nilai eigen real $\lambda_k$ dan **projector** $P_k = |v_k\rangle\langle v_k|$:

$$
A = \sum_k \lambda_k P_k
$$

Himpunan projector $\{P_k\}$ memenuhi empat sifat kunci:

| Sifat | Persamaan | Makna |
| ----- | --------- | ----- |
| **Hermitian** | $P_k^\dagger = P_k$ | Operator proyeksi simetris (Hermitian) |
| **Idempotent** | $P_k^2 = P_k$ | Memproyeksi dua kali hasilnya sama dengan sekali |
| **Ortogonal** | $P_j P_k = 0 \quad (j \neq k)$ | Hasil pengukuran berbeda saling eksklusif |
| **Completeness** | $\sum_k P_k = I$ | Total seluruh probabilitas pasti $1$ |

Contoh untuk observable Pauli $Z = (+1)P_0 + (-1)P_1$:

$$
P_0 = |0\rangle\langle 0| = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}, \qquad
P_1 = |1\rangle\langle 1| = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}
$$

### 2. Probabilitas (Born Rule) & State Collapse

Jika sistem berada pada state $|\psi\rangle$ dan kita mengukur observable $A$:

1. **Hasil yang mungkin** hanyalah salah satu eigenvalue $\lambda_k$ dari $A$.
2. **Probabilitas** mendapatkan hasil $\lambda_k$ adalah:
   $$
   p(k) = \langle\psi|P_k|\psi\rangle = \|P_k|\psi\rangle\|^2
   $$
   *(Untuk eigenstate non-degenerate $|v_k\rangle$, ini menyederhanakan menjadi Born rule $|\langle v_k|\psi\rangle|^2$.)*
3. **State collapse:** Segera setelah hasil $\lambda_k$ terukur, state sistem berubah secara ireversibel menjadi:
   $$
   |\psi'\rangle = \frac{P_k|\psi\rangle}{\sqrt{p(k)}}
   $$

**Konsekuensi penting — Pengukuran berurutan (Stern–Gerlach):**
- Jika Anda mengukur $Z$ dan mendapat $+1$ (state menjadi $|0\rangle$), lalu mengukur $Z$ lagi → **100% pasti** mendapat $+1$ lagi (*reproducible*).
- Namun jika di tengah Anda menyisipkan pengukuran $X$, hasil $+1$ atau $-1$ meruntuhkan state ke $|+\rangle$ atau $|-\rangle$, sehingga ingatan tentang nilai $Z$ sebelumnya **hancur**!

```text
  |ψ> ──[ Ukur Z ]──(pilih +1: |0>)──[ Ukur X ]──(50% |+> atau |->)──[ Ukur Z ]──► 50% +1, 50% -1!
                                                                      (informasi Z awal hilang)
```

### 3. Mengukur dalam Basis Sembarang (Rotasi ke Basis $Z$)

Pada hardware quantum computer nyata, detektor fisik umumnya hanya bisa mengukur di **computational basis ($Z$)**. Lalu bagaimana cara mengukur di basis $X$ atau $Y$? Kita cukup memutar state menggunakan **unitary gate** sebelum melakukan pengukuran $Z$:

| Basis Pengukuran | State yang Diukur | Unitary Sebelum Ukur $Z$ | Verifikasi |
| ---------------- | ----------------- | ------------------------ | ---------- |
| **$Z$** | $\lvert 0\rangle, \lvert 1\rangle$ | $I$ (langsung ukur) | — |
| **$X$** | $\lvert +\rangle, \lvert -\rangle$ | $H$ | $H\lvert +\rangle = \lvert 0\rangle$, $H\lvert -\rangle = \lvert 1\rangle$ |
| **$Y$** | $\lvert +i\rangle, \lvert -i\rangle$ | $H S^\dagger$ | $HS^\dagger\lvert +i\rangle = \lvert 0\rangle$, $HS^\dagger\lvert -i\rangle = \lvert 1\rangle$ |

Secara matematis, karena $H = H^\dagger$:

$$
P(+) = |\langle +|\psi\rangle|^2 = |\langle 0|H|\psi\rangle|^2
$$

Artinya, mengukur $|\psi\rangle$ di basis $X$ secara statistik **ekivalen** dengan menerapkan $H$ pada $|\psi\rangle$ lalu mengukur di basis $Z$!

### 4. Observable, Expectation Value, & Standard Deviation

**Expectation value** $\langle A\rangle$ adalah nilai rata-rata matematis hasil pengukuran jika Anda menyiapkan dan mengukur banyak salinan identik state $|\psi\rangle$:

$$
\langle A\rangle_\psi = \langle\psi|A|\psi\rangle = \sum_k \lambda_k\, p(k)
$$

**Standard deviation (ketidakpastian)** $\Delta A$ mengukur sebaran hasil:

$$
\Delta A = \sqrt{\langle A^2\rangle - \langle A\rangle^2}
$$

- Jika $|\psi\rangle$ adalah **eigenstate** dari $A$, maka $\Delta A = 0$ (hasil pengukuran deterministik, tanpa ketidakpastian).
- Untuk Pauli matrices $X, Y, Z$ (yang memenuhi $X^2 = Y^2 = Z^2 = I$), perhatikan hubungannya dengan koordinat Bloch sphere dari Lesson 03:

$$
\langle X\rangle = x, \qquad \langle Y\rangle = y, \qquad \langle Z\rangle = z, \qquad \Delta Z = \sqrt{1 - \langle Z\rangle^2}
$$

### 5. Komutator, Compatible Observables, & Robertson Uncertainty Relation

Dua observable $A$ dan $B$ disebut **kompatibel** jika mereka komut: $[A, B] = AB - BA = 0$. Jika $[A, B] = 0$, mereka memiliki himpunan eigenstate bersama sehingga dapat diukur bersamaan tanpa saling mengganggu.

Sebaliknya, jika $[A, B] \neq 0$, berlaku **Robertson Uncertainty Relation**:

$$
\Delta A \, \Delta B \geq \frac{1}{2} \left| \langle\psi|[A, B]|\psi\rangle \right|
$$

**Contoh — Pauli $X$ dan $Y$:** Karena $[X, Y] = 2iZ$, maka untuk setiap state 1-qubit $|\psi\rangle$:

$$
\Delta X \, \Delta Y \geq \frac{1}{2} |\langle\psi|2iZ|\psi\rangle| = |\langle Z\rangle|
$$

Uji untuk eigenstate $|0\rangle$: di sini $\langle Z\rangle = +1$, $\Delta X = 1$, $\Delta Y = 1$, sehingga $1 \cdot 1 \geq 1$ terpenuhi! Anda tidak mungkin menyiapkan state dengan ketidakpastian nol sekaligus pada $X$ dan $Y$ selama $\langle Z\rangle \neq 0$.

### 6. Partial Measurement pada Multi-Qubit & Korelasi Entanglement

Bagaimana jika kita hanya mengukur **qubit pertama** dari sistem 2-qubit $|\Psi\rangle$ di basis $Z$, sementara qubit kedua dibiarkan tidak diukur? Projector-nya adalah:

$$
P_0^{(1)} = |0\rangle\langle 0| \otimes I, \qquad P_1^{(1)} = |1\rangle\langle 1| \otimes I
$$

**Bandingkan dua kasus berikut:**

1. **Product state** $|\Psi_{\text{prod}}\rangle = |+\rangle \otimes |0\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |10\rangle)$:
   - Mengukur qubit 1 menghasilkan `0` (50%, state menjadi $|00\rangle$) atau `1` (50%, state menjadi $|10\rangle$).
   - Dalam **kedua** kasus, qubit 2 tetap berada di $|0\rangle$ — tidak terpengaruh sama sekali oleh qubit 1.

2. **Entangled Bell state** $|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$:
   - Mengukur qubit 1 menghasilkan `0` dengan $p(0) = \frac{1}{2}$, dan **seluruh** state runtuh menjadi $|00\rangle$ → qubit 2 langsung menjadi $|0\rangle$!
   - Jika qubit 1 menghasilkan `1` ($p(1) = \frac{1}{2}$), state runtuh menjadi $|11\rangle$ → qubit 2 langsung menjadi $|1\rangle$!

> [!IMPORTANT]
> **Mengapa entanglement tidak memungkinkan komunikasi lebih cepat dari cahaya (*No-Signaling*)?**
> Meski hasil Alice (`0` atau `1`) dan Bob selalu 100% berkorelasi di Bell state $|\Phi^+\rangle$, hasil yang diterima Alice maupun Bob secara lokal tetap **acak sempurna 50/50**. Bob tidak dapat mengetahui apakah Alice sudah mengukur atau belum tanpa menunggu pesan klasik biasa (kecepatan $\leq c$) dari Alice untuk membandingkan hasilnya.

### 7. Quantum State Tomography (Intuisi)

Jika seseorang memberi Anda mesin yang memproduksi banyak salinan identik suatu qubit tak dikenal $|\psi\rangle$, bagaimana cara mengetahui vector state-nya? Karena satu kali pengukuran meruntuhkan state, kita tidak bisa mengetahuinya dari 1 salinan.

Sebaliknya, dengan **Quantum State Tomography**, kita membagi $3N$ salinan menjadi tiga kelompok:
- Ukur $N$ salinan di basis $Z$ → estimasi $\langle Z\rangle \approx \frac{n_0 - n_1}{N}$
- Ukur $N$ salinan di basis $X$ (terapkan $H$ lalu ukur $Z$) → estimasi $\langle X\rangle \approx \frac{n_+ - n_-}{N}$
- Ukur $N$ salinan di basis $Y$ (terapkan $HS^\dagger$ lalu ukur $Z$) → estimasi $\langle Y\rangle \approx \frac{n_{+i} - n_{-i}}{N}$

Ketiga angka estimasi $(\hat{x}, \hat{y}, \hat{z})$ tersebut merekonstruksi posisi **Bloch vector** dari $|\psi\rangle$!

### 8. Aplikasi Nyata: Protokol BB84 (Quantum Key Distribution)

Protokol **BB84** (Bennett & Brassard, 1984) memanfaatkan sifat pengukuran tidak kompatibel ($[X, Z] \neq 0$) untuk mendeteksi penyadap (**Eve**) secara fisik:

| Langkah | Aksi Alice | Aksi Bob | Jika Basis Sama (50% kasus) | Jika Basis Berbeda (50% kasus) |
| ------- | ---------- | -------- | --------------------------- | ------------------------------ |
| 1 | Pilih bit acak (`0`/`1`) & basis acak (`Z`/`X`) → kirim qubit | Pilih basis pengukuran acak (`Z`/`X`) | Hasil Bob **100% cocok** dengan bit Alice | Hasil Bob **acak 50/50** |
| 2 (Sifting) | Umumkan daftar basis di saluran publik (tanpa bit-nya) | Bandingkan basis; buang bit saat basis berbeda | Tersisa *sifted key* | Dibuang |

**Apa yang terjadi jika Eve menyadap di tengah jalan?**
Eve harus mengukur qubit dengan memilih basis secara acak (`Z` atau `X`), lalu mengirim ulang qubit hasil collapse-nya ke Bob:
- Setengah waktu, tebakan basis Eve **salah** (misal Alice kirim $|+\rangle$, Eve ukur di $Z$ → state runtuh ke $|0\rangle$ atau $|1\rangle$).
- Ketika Bob kemudian mengukur di basis yang benar ($X$), ia mendapat hasil salah dengan peluang **50%**!
- Maka total tingkat error (**QBER**, *Quantum Bit Error Rate*) pada sifted key ketika Eve menyadap 100% qubit adalah $0.5 \times 0.5 = \mathbf{25\%}$! Alice & Bob cukup membandingkan sebagian kecil sifted key secara publik: jika error muncul di atas ambang noise, mereka langsung tahu ada penyadap.

## Guided Practice

**Step 1 — Verifikasi sifat projector di NumPy**

```python
import numpy as np

ket0 = np.array([[1], [0]], dtype=complex)
ket1 = np.array([[0], [1]], dtype=complex)
ket_plus = (ket0 + ket1) / np.sqrt(2)
ket_minus = (ket0 - ket1) / np.sqrt(2)

P_plus = ket_plus @ ket_plus.conj().T
P_minus = ket_minus @ ket_minus.conj().T

print("Idempotent P+^2 == P+:", np.allclose(P_plus @ P_plus, P_plus))
print("Ortogonal P+ P- == 0 :", np.allclose(P_plus @ P_minus, 0))
print("Completeness == I    :", np.allclose(P_plus + P_minus, np.eye(2)))
```

**Step 2 — Simulasi pengukuran berurutan ($Z \to X \to Z$)**

```python
rng = np.random.default_rng(42)

def projective_measure(state, projectors, labels, rng):
    probs = [np.real((state.conj().T @ P @ state).item()) for P in projectors]
    idx = rng.choice(len(labels), p=probs)
    collapsed = (projectors[idx] @ state) / np.sqrt(probs[idx])
    return labels[idx], collapsed

P0, P1 = ket0 @ ket0.conj().T, ket1 @ ket1.conj().T

# Ukur Z -> Ukur Z (selalu konsisten)
same_basis_hits = 0
for _ in range(1000):
    _, st = projective_measure(ket0, [P0, P1], ["0", "1"], rng)
    out, _ = projective_measure(st, [P0, P1], ["0", "1"], rng)
    same_basis_hits += (out == "0")

# Ukur Z -> Ukur X -> Ukur Z (informasi Z hancur!)
disturbed_hits = 0
for _ in range(1000):
    _, st = projective_measure(ket0, [P0, P1], ["0", "1"], rng)
    _, st = projective_measure(st, [P_plus, P_minus], ["+", "-"], rng)
    out, _ = projective_measure(st, [P0, P1], ["0", "1"], rng)
    disturbed_hits += (out == "0")

print(f"Z -> Z mendapat '0'     : {same_basis_hits}/1000")
print(f"Z -> X -> Z mendapat '0': {disturbed_hits}/1000")
```

**Step 3 — Cek Robertson uncertainty relation secara numerik**

```python
X = np.array([[0, 1], [1, 0]], dtype=complex)
Y = np.array([[0, -1j], [1j, 0]], dtype=complex)
Z = np.array([[1, 0], [0, -1]], dtype=complex)

def exp_and_std(A, psi):
    mean = np.real((psi.conj().T @ A @ psi).item())
    mean2 = np.real((psi.conj().T @ (A @ A) @ psi).item())
    return mean, np.sqrt(max(0.0, mean2 - mean**2))

violations = 0
comm_XY = X @ Y - Y @ X
for _ in range(1000):
    v = rng.normal(size=(2, 1)) + 1j * rng.normal(size=(2, 1))
    v /= np.linalg.norm(v)
    _, dx = exp_and_std(X, v)
    _, dy = exp_and_std(Y, v)
    bound = 0.5 * abs((v.conj().T @ comm_XY @ v).item())
    if dx * dy + 1e-12 < bound:
        violations += 1
print("Pelanggaran Robertson inequality:", violations)
```

**Step 4 — Partial measurement pada Bell state $|\Phi^+\rangle$**

```python
phi_plus = (np.kron(ket0, ket0) + np.kron(ket1, ket1)) / np.sqrt(2)
I2 = np.eye(2, dtype=complex)
P0_q1 = np.kron(P0, I2)
P1_q1 = np.kron(P1, I2)

out_q1, collapsed = projective_measure(phi_plus, [P0_q1, P1_q1], ["0", "1"], rng)
print("Qubit 1 terukur:", out_q1)
print("State gabungan setelah collapse:", np.round(collapsed.ravel().real, 3))
```

**Step 5 — Mini simulasi BB84 (tanpa Eve vs dengan Eve)**

```python
H = np.array([[1, 1], [1, -1]], dtype=complex) / np.sqrt(2)

def run_bb84(n_qubits=1000, eve_active=False, seed=7):
    r = np.random.default_rng(seed)
    alice_bits = r.integers(0, 2, size=n_qubits)
    alice_bases = r.integers(0, 2, size=n_qubits)  # 0: Z, 1: X
    bob_bases = r.integers(0, 2, size=n_qubits)

    sifted_a, sifted_b = [], []
    for i in range(n_qubits):
        st = ket0 if alice_bits[i] == 0 else ket1
        if alice_bases[i] == 1:
            st = H @ st
        if eve_active:
            eve_b = r.integers(0, 2)
            projs = [P0, P1] if eve_b == 0 else [P_plus, P_minus]
            _, st = projective_measure(st, projs, [0, 1], r)
        projs_b = [P0, P1] if bob_bases[i] == 0 else [P_plus, P_minus]
        bob_bit, _ = projective_measure(st, projs_b, [0, 1], r)
        if alice_bases[i] == bob_bases[i]:
            sifted_a.append(alice_bits[i])
            sifted_b.append(bob_bit)
    qber = np.mean(np.array(sifted_a) != np.array(sifted_b))
    return len(sifted_a), qber

print("Tanpa Eve (sifted, QBER):", run_bb84(1000, eve_active=False))
print("Dengan Eve (sifted, QBER):", run_bb84(1000, eve_active=True))
```

## Assignment (Referencing ke /Assignment)

Kerjakan **[Assignment 04 — Quantum Measurement](../Assignment/Assignment-04-Quantum-Measurement.md)**. Deadline: **4 November 2026, 23:59 WIB**.

- [ ] Task 1 — Conceptual Questions
- [ ] Task 2 — Projector, Expectation Value, & Uncertainty (Manual)
- [ ] Task 3 — Partial Measurement & Multi-Qubit Collapse (Manual)
- [ ] Task 4 — Notebook: Measurement Simulator & 1-Qubit State Tomography
- [ ] Task 5 — Notebook: Simulasi Protokol BB84 (QKD) & Self-Reflection

## Self-Reflection

1. Apa konsep utama yang dipelajari?
2. Apa kesulitan yang ditemukan?
3. Mengapa pengukuran di basis $X$ dapat disimulasikan dengan menerapkan Hadamard gate $H$ sebelum pengukuran di basis $Z$?
4. Jelaskan dengan kata-kata Anda sendiri mengapa korelasi sempurna pada Bell state $|\Phi^+\rangle$ tidak dapat dimanfaatkan untuk mengirim pesan lebih cepat dari cahaya.
5. Apa yang ingin Anda tanyakan atau diskusikan pada Meeting 2 (5 November)?

## Further Reading

- M. A. Nielsen & I. L. Chuang, *Quantum Computation and Quantum Information*, Section 2.2 (Postulates of Quantum Mechanics).
- D. J. Griffiths & D. F. Schroeter, *Introduction to Quantum Mechanics* (3rd ed.), Chapter 3 (Formalism).
- [The Feynman Lectures on Physics, Vol. III — Chapter 5 & 6: Stern–Gerlach Experiments](https://www.feynmanlectures.caltech.edu/III_05.html)
- [IBM Quantum Learning — Quantum Measurements & BB84](https://learning.quantum.ibm.com/course/basics-of-quantum-information)
- [Wikipedia — Quantum Tomography & BB84 Protocol](https://en.wikipedia.org/wiki/BB84)
