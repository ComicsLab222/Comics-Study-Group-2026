# Lesson 03 — Qubit & Quantum State

> 📅 **Self-study 3:** 23–28 Oktober 2026 · 💬 Dibahas pada **Meeting 2 (5 November)**

## Learning Objectives

Setelah menyelesaikan materi ini, peserta mampu:

- Membandingkan **classical bit**, **probabilistic bit**, dan **qubit** beserta peran interferensi amplitudo kompleks.
- Membedakan **global phase** (tidak teramati) dan **relative phase** (sumber interferensi kuantum).
- Memparameterisasi pure state 1-qubit pada **Bloch sphere** menggunakan sudut $(\theta, \phi)$ dan vektor Bloch $(x, y, z) = (\langle X\rangle, \langle Y\rangle, \langle Z\rangle)$.
- Mengenal beberapa realisasi fisik qubit dan konsep **decoherence** ($T_1$, $T_2$).
- Merepresentasikan sistem **multi-qubit** menggunakan **tensor product** dan menjelaskan pertumbuhan eksponensial ruang Hilbert $\mathbb{C}^{2^n}$.
- Membedakan **product (separable) state** dan **entangled state** (termasuk keempat **Bell states**).
- Membedakan **pure state** dan **mixed state** melalui **density matrix** $\rho$ dan purity $\text{Tr}(\rho^2)$.
- Membuktikan secara singkat dan menjelaskan implikasi **No-Cloning Theorem**.

## Prerequisites

**Materi prasyarat**

- [Lesson 01 — Introduction to Quantum Physics](Lesson-01-Intro-Quantum-Physics.md): superposition, Born rule, interferensi.
- [Lesson 02 — Linear Algebra for Quantum Mechanics](Lesson-02-Linear-Algebra-QM.md): bilangan kompleks, Dirac notation, basis $\{|0\rangle,|1\rangle\}$ & $\{|+\rangle,|-\rangle\}$, Pauli matrices, outer product, tensor product.

**Tools yang diperlukan**

- Python 3.10+ dengan `numpy` dan `matplotlib`, atau [Google Colab](https://colab.research.google.com/).

## Learning Materials

### 1. Classical Bit, Probabilistic Bit, vs Qubit

| Properti | Classical Bit | Probabilistic Bit (Koin) | Qubit |
| -------- | ------------- | ------------------------ | ----- |
| State | `0` atau `1` | $(p_0, p_1)^T$ dengan $p_0, p_1 \in [0,1]$, $p_0+p_1=1$ | $\alpha\lvert 0\rangle + \beta\lvert 1\rangle$ dengan $\alpha, \beta \in \mathbb{C}$, $\lvert\alpha\rvert^2+\lvert\beta\rvert^2=1$ |
| Bobot komponen | Deterministik | Probabilitas real non-negatif | **Amplitudo probabilitas kompleks** |
| Interferensi? | Tidak | Tidak (probabilitas hanya bertambah) | **Ya** (amplitudo bisa saling meniadakan!) |
| Ruang state | 2 titik diskrit | Segmen garis 1D | Permukaan bola 3D (**Bloch sphere**) |

### 2. Global Phase vs Relative Phase

Misalkan sebuah state dikalikan faktor fase menyeluruh $e^{i\gamma}$:

$$
|\psi'\rangle = e^{i\gamma}|\psi\rangle
$$

Jika kita mengukur $|\psi'\rangle$ pada **basis apa pun** $\{|b_k\rangle\}$, probabilitasnya adalah:

$$
P'(k) = |\langle b_k | \psi' \rangle|^2 = |e^{i\gamma}\langle b_k|\psi\rangle|^2 = |e^{i\gamma}|^2 |\langle b_k|\psi\rangle|^2 = |\langle b_k|\psi\rangle|^2 = P(k)
$$

Karena $|e^{i\gamma}| = 1$, **global phase $e^{i\gamma}$ tidak memiliki efek fisis yang dapat diamati** pada state terisolasi — misalnya $|0\rangle$, $-|0\rangle$, dan $i|0\rangle$ merepresentasikan state fisis yang sama.

Sebaliknya, **relative phase** $\phi$ antara komponen $|0\rangle$ dan $|1\rangle$ **sangat teramati**:

$$
|\psi(\phi)\rangle = \frac{1}{\sqrt{2}}\left(|0\rangle + e^{i\phi}|1\rangle\right)
$$

Keempat nilai $\phi \in \{0, \pi, \frac{\pi}{2}, \frac{3\pi}{2}\}$ menghasilkan probabilitas yang sama di computational basis ($P(0)=P(1)=0.5$), tetapi berbeda drastis saat diukur di basis $X$ atau $Y$:

- $\phi = 0 \to |+\rangle$
- $\phi = \pi \to |-\rangle$
- $\phi = \frac{\pi}{2} \to |+i\rangle$
- $\phi = \frac{3\pi}{2} \to |-i\rangle$

### 3. Parameterisasi Qubit & Bloch Sphere

State 1-qubit umum $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ memiliki dua bilangan kompleks ($4$ parameter real). Normalisasi $|\alpha|^2 + |\beta|^2 = 1$ mengurangi $1$ parameter, dan menghilangkan global phase mengurangi $1$ parameter lagi — tersisa **2 sudut real** $(\theta, \phi)$:

$$
|\psi(\theta, \phi)\rangle = \cos\left(\frac{\theta}{2}\right)|0\rangle + e^{i\phi}\sin\left(\frac{\theta}{2}\right)|1\rangle, \qquad 0 \leq \theta \leq \pi,\quad 0 \leq \phi < 2\pi
$$

Pasangan $(\theta, \phi)$ memetakan setiap pure state 1-qubit secara unik ke permukaan bola berjari-jari 1 yang disebut **Bloch sphere** dengan koordinat Kartesius (**Bloch vector** $\vec{r} = (x, y, z)$):

$$
x = \sin\theta\cos\phi = \langle\psi|X|\psi\rangle, \qquad
y = \sin\theta\sin\phi = \langle\psi|Y|\psi\rangle, \qquad
z = \cos\theta = \langle\psi|Z|\psi\rangle
$$

```text
                  |0> (z = +1, θ = 0)
                   │
                   │  • |ψ(θ,φ)>
                   │ ╱
                   │╱ θ
             ──────┼────────► y (|+i> di +y, |-i> di -y)
                  ╱│
                 ╱ φ
                ▼  │
        |+> (x = +1)
                  |1> (z = -1, θ = π)
```

**Enam state kardinal pada sumbu Bloch sphere:**

| State | Notasi Ket | $(\theta, \phi)$ | Bloch Vector $(x, y, z)$ |
| ----- | ---------- | ---------------- | ------------------------ |
| $\lvert 0\rangle$ | $\lvert 0\rangle$ | $(0, \text{bebas})$ | $(0, 0, +1)$ |
| $\lvert 1\rangle$ | $\lvert 1\rangle$ | $(\pi, \text{bebas})$ | $(0, 0, -1)$ |
| $\lvert +\rangle$ | $\tfrac{1}{\sqrt{2}}(\lvert 0\rangle + \lvert 1\rangle)$ | $(\pi/2, 0)$ | $(+1, 0, 0)$ |
| $\lvert -\rangle$ | $\tfrac{1}{\sqrt{2}}(\lvert 0\rangle - \lvert 1\rangle)$ | $(\pi/2, \pi)$ | $(-1, 0, 0)$ |
| $\lvert +i\rangle$ | $\tfrac{1}{\sqrt{2}}(\lvert 0\rangle + i\lvert 1\rangle)$ | $(\pi/2, \pi/2)$ | $(0, +1, 0)$ |
| $\lvert -i\rangle$ | $\tfrac{1}{\sqrt{2}}(\lvert 0\rangle - i\lvert 1\rangle)$ | $(\pi/2, 3\pi/2)$ | $(0, -1, 0)$ |

> [!IMPORTANT]
> Mengapa sudut pada formula state adalah $\theta/2$? Karena dua state yang **ortogonal** di ruang Hilbert (sudut $90^\circ$, misal $|0\rangle$ dan $|1\rangle$, atau $|+\rangle$ dan $|-\rangle$) terletak **berseberangan tepat $180^\circ$ (antipodal)** di Bloch sphere! Secara umum, state yang ortogonal dengan $|\psi(\theta, \phi)\rangle$ adalah $|\psi(\pi-\theta, \phi+\pi)\rangle$ dengan Bloch vector $-\vec{r}$.

### 4. Realisasi Fisik Qubit & Decoherence

Secara fisis, qubit adalah sistem kuantum dua-tingkat (*two-level system*) yang dapat dikontrol:

| Platform Fisik | Cara Merepresentasikan $\lvert 0\rangle$ dan $\lvert 1\rangle$ | Contoh Lembaga / Perusahaan |
| -------------- | -------------------------------------------------------------- | --------------------------- |
| **Superconducting Transmon** | Tingkat energi diskrit arus osilasi pada Josephson junction | IBM Quantum, Google Quantum AI |
| **Trapped Ion** | Dua tingkat energi elektronik internal ion terperangkap medan EM | IonQ, Quantinuum |
| **Photonic** | Polarisasi foton ($\lvert H\rangle, \lvert V\rangle$) atau lintasan (*dual-rail*) | Xanadu, PsiQuantum |
| **Spin / NV-Center** | Orientasi spin elektron ($\lvert\uparrow\rangle, \lvert\downarrow\rangle$) | QuTech, riset sensor kuantum |
| **Neutral Atom** | Tingkat energi atom netral yang ditahan *optical tweezers* | QuEra, Pasqal |

Di dunia nyata, qubit tidak pernah terisolasi sempurna; interaksinya dengan lingkungan menyebabkan **decoherence**:
- **$T_1$ (Relaxation time):** waktu peluruhan energi dari excited state $|1\rangle$ kembali ke ground state $|0\rangle$.
- **$T_2$ (Dephasing time):** waktu hilangnya koherensi / informasi **relative phase** $\phi$ pada superposisi.

### 5. Sistem Multi-Qubit & Tensor Product

Untuk $n$ qubit, ruang state gabungan adalah hasil **tensor product** $\mathbb{C}^{2^n}$ dengan $2^n$ basis komputasi. Untuk $n = 2$:

$$
|00\rangle = \begin{pmatrix}1\\0\\0\\0\end{pmatrix}, \quad
|01\rangle = \begin{pmatrix}0\\1\\0\\0\end{pmatrix}, \quad
|10\rangle = \begin{pmatrix}0\\0\\1\\0\end{pmatrix}, \quad
|11\rangle = \begin{pmatrix}0\\0\\0\\1\end{pmatrix}
$$

State umum 2-qubit berbentuk:

$$
|\Psi\rangle = c_{00}|00\rangle + c_{01}|01\rangle + c_{10}|10\rangle + c_{11}|11\rangle, \qquad \sum_{i,j\in\{0,1\}} |c_{ij}|^2 = 1
$$

**Ledakan eksponensial:** Menyimpan 1 state kompleks (`complex128`, 16 byte per amplitudo) untuk $n = 50$ qubit di komputer klasik membutuhkan $2^{50} \times 16\ \text{byte} \approx 18\ \text{petabyte}$ RAM!

### 6. Product (Separable) States vs Entangled States

Sebuah state 2-qubit $|\Psi\rangle$ disebut **separable (product state)** jika ia dapat ditulis sebagai tensor product dua state 1-qubit independen:

$$
|\Psi\rangle = |\psi_A\rangle \otimes |\psi_B\rangle = (\alpha_0|0\rangle + \alpha_1|1\rangle) \otimes (\beta_0|0\rangle + \beta_1|1\rangle)
$$

Jika dijabarkan, koefisiennya harus memenuhi $c_{ij} = \alpha_i \beta_j$, sehingga berlaku **kriteria separabilitas 2-qubit**:

$$
c_{00}\,c_{11} = c_{01}\,c_{10}
$$

Jika $c_{00}c_{11} \neq c_{01}c_{10}$, state tersebut **tidak dapat difaktorkan** dan disebut **entangled state**. Contoh terpenting adalah keempat **Bell states**:

$$
|\Phi^\pm\rangle = \frac{1}{\sqrt{2}}\left(|00\rangle \pm |11\rangle\right), \qquad
|\Psi^\pm\rangle = \frac{1}{\sqrt{2}}\left(|01\rangle \pm |10\rangle\right)
$$

**Bukti $|\Phi^+\rangle$ ter-entangle:** Di sini $c_{00} = c_{11} = \frac{1}{\sqrt{2}}$ dan $c_{01} = c_{10} = 0$. Maka $c_{00}c_{11} = \frac{1}{2} \neq 0 = c_{01}c_{10}$, sehingga tidak ada pilihan $\alpha_i, \beta_j$ yang dapat membentuk $|\Phi^+\rangle$.

### 7. Pure State vs Mixed State & Pengantar Density Matrix

Tidak semua state kuantum dapat ditulis sebagai satu vektor ket $|\psi\rangle$. Ketika sistem kehilangan fase akibat decoherence atau merupakan campuran statistik klasik dari beberapa state, kita memakai **density matrix** $\rho$:

- **Pure state** $|\psi\rangle$: $\rho = |\psi\rangle\langle\psi|$. Contoh untuk $|+\rangle$:
  $$
  \rho_{\text{pure}} = |+\rangle\langle +| = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}, \qquad \text{Tr}(\rho_{\text{pure}}^2) = 1
  $$
- **Mixed state** (campuran statistik 50% $|0\rangle$ dan 50% $|1\rangle$):
  $$
  \rho_{\text{mix}} = \frac{1}{2}|0\rangle\langle 0| + \frac{1}{2}|1\rangle\langle 1| = \frac{1}{2}\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \qquad \text{Tr}(\rho_{\text{mix}}^2) = \frac{1}{2} < 1
  $$

Perhatikan perbedaannya! Pada Bloch sphere:
- **Pure state** selalu berada **di permukaan** bola ($\|\vec{r}\| = 1$, $\text{Tr}(\rho^2) = 1$).
- **Mixed state** berada **di dalam** bola ($\|\vec{r}\| < 1$, $\text{Tr}(\rho^2) < 1$); pusat bola $(0,0,0)$ adalah *maximally mixed state* $\frac{1}{2}I$.
- Di basis $Z$, $|+\rangle$ dan $\rho_{\text{mix}}$ sama-sama memberi $50\%\ |0\rangle$ dan $50\%\ |1\rangle$, tetapi di basis $X$, $|+\rangle$ selalu memberi hasil $+$ (100%), sedangkan $\rho_{\text{mix}}$ memberi 50% $+$ dan 50% $-$.

### 8. No-Cloning Theorem

Bisakah kita membangun mesin fotokopi kuantum — operator unitary $U$ yang menyalin **sembarang** qubit tak dikenal $|\psi\rangle$ ke target $|0\rangle$ sehingga $U(|\psi\rangle \otimes |0\rangle) = |\psi\rangle \otimes |\psi\rangle$? **Tidak mungkin!**

**Bukti singkat:** Misalkan $U$ dapat menyalin dua state sebarang $|\psi\rangle$ dan $|\phi\rangle$:

$$
U(|\psi\rangle \otimes |0\rangle) = |\psi\rangle \otimes |\psi\rangle, \qquad
U(|\phi\rangle \otimes |0\rangle) = |\phi\rangle \otimes |\phi\rangle
$$

Ambil inner product kedua persamaan. Karena operator unitary menjaga inner product ($\langle u|U^\dagger U|v\rangle = \langle u|v\rangle$):

$$
\text{LHS} = \langle\psi|\phi\rangle \langle 0|0\rangle = \langle\psi|\phi\rangle, \qquad
\text{RHS} = (\langle\psi|\phi\rangle)^2
$$

Agar $\langle\psi|\phi\rangle = (\langle\psi|\phi\rangle)^2$, hanya mungkin jika $\langle\psi|\phi\rangle = 0$ (ortogonal, seperti bit klasik $|0\rangle, |1\rangle$) atau $\langle\psi|\phi\rangle = 1$ (state sama). Jadi **state kuantum tak dikenal yang tidak ortogonal tidak dapat diduplikasi**! Ini menjadi fondasi keamanan *Quantum Key Distribution* (QKD) dan alasan kode koreksi error kuantum bekerja berbeda dari replikasi klasik.

## Guided Practice

Jalankan seluruh kode berikut di Jupyter Notebook atau Google Colab.

**Step 1 — Konversi parameter Bloch $(\theta, \phi)$ ↔ ket ↔ Bloch vector**

```python
import numpy as np
import matplotlib.pyplot as plt

I = np.eye(2, dtype=complex)
X = np.array([[0, 1], [1, 0]], dtype=complex)
Y = np.array([[0, -1j], [1j, 0]], dtype=complex)
Z = np.array([[1, 0], [0, -1]], dtype=complex)

def state_from_bloch(theta, phi):
    return np.array([[np.cos(theta / 2)],
                     [np.exp(1j * phi) * np.sin(theta / 2)]], dtype=complex)

def bloch_vector(psi):
    psi = psi / np.linalg.norm(psi)
    return np.array([
        np.real((psi.conj().T @ X @ psi).item()),
        np.real((psi.conj().T @ Y @ psi).item()),
        np.real((psi.conj().T @ Z @ psi).item()),
    ])

for name, (th, ph) in [("|0>", (0, 0)), ("|1>", (np.pi, 0)),
                       ("|+>", (np.pi/2, 0)), ("|+i>", (np.pi/2, np.pi/2))]:
    psi = state_from_bloch(th, ph)
    print(f"{name:4s} → Bloch = {np.round(bloch_vector(psi), 3)}")
```

**Step 2 — Eksperimen global phase vs relative phase**

```python
ket_plus = state_from_bloch(np.pi / 2, 0)
ket_plus_global = np.exp(1j * 1.23) * ket_plus
ket_minus = state_from_bloch(np.pi / 2, np.pi)

print("Bloch |+>       :", np.round(bloch_vector(ket_plus), 4))
print("Bloch e^ig |+>  :", np.round(bloch_vector(ket_plus_global), 4))  # identik!
print("Bloch |->       :", np.round(bloch_vector(ket_minus), 4))        # berlawanan di X!
```

**Step 3 — Visualisasi 3D Bloch sphere sederhana**

```python
fig = plt.figure(figsize=(6, 6))
ax = fig.add_subplot(111, projection="3d")

u = np.linspace(0, 2 * np.pi, 40)
v = np.linspace(0, np.pi, 20)
ax.plot_wireframe(np.outer(np.cos(u), np.sin(v)),
                  np.outer(np.sin(u), np.sin(v)),
                  np.outer(np.ones_like(u), np.cos(v)),
                  color="lightgray", alpha=0.35, linewidth=0.6)

samples = {
    "|0>": state_from_bloch(0, 0),
    "|1>": state_from_bloch(np.pi, 0),
    "|+>": state_from_bloch(np.pi/2, 0),
    "|+i>": state_from_bloch(np.pi/2, np.pi/2),
    "|psi>": state_from_bloch(np.pi/3, np.pi/4),
}
for label, st in samples.items():
    x, y, z = bloch_vector(st)
    ax.quiver(0, 0, 0, x, y, z, arrow_length_ratio=0.12, linewidth=2)
    ax.text(x * 1.12, y * 1.12, z * 1.12, label)

ax.set_xlabel("X"); ax.set_ylabel("Y"); ax.set_zlabel("Z")
ax.set_box_aspect([1, 1, 1])
plt.title("Bloch Sphere")
plt.show()
```

**Step 4 — Multi-qubit & uji separabilitas**

```python
ket0 = state_from_bloch(0, 0)
ket1 = state_from_bloch(np.pi, 0)

phi_plus = (np.kron(ket0, ket0) + np.kron(ket1, ket1)) / np.sqrt(2)
prod_state = np.kron(ket_plus, ket1)

def is_separable(psi2):
    c00, c01, c10, c11 = psi2.ravel()
    return np.isclose(c00 * c11, c01 * c10)

print("|Phi+> separable?     ", is_separable(phi_plus))
print("|+> x |1> separable?  ", is_separable(prod_state))
```

**Step 5 — Pure state vs mixed state (density matrix & purity)**

```python
rho_pure = ket_plus @ ket_plus.conj().T
rho_mix = 0.5 * (ket0 @ ket0.conj().T) + 0.5 * (ket1 @ ket1.conj().T)

print("Purity |+>      :", np.real(np.trace(rho_pure @ rho_pure)))  # 1.0
print("Purity mixed    :", np.real(np.trace(rho_mix @ rho_mix)))    # 0.5
```

## Assignment (Referencing ke /Assignment)

Kerjakan **[Assignment 03 — Qubit & Quantum State](../Assignment/Assignment-03-Qubit-Quantum-State.md)**. Deadline: **28 Oktober 2026, 23:59 WIB**.

- [ ] Task 1 — Conceptual Questions
- [ ] Task 2 — Bloch Sphere & Fase (Manual)
- [ ] Task 3 — Multi-Qubit, Separability, & Density Matrix (Manual)
- [ ] Task 4 — Notebook: 3D Bloch Sphere Visualizer & Relative Phase Explorer
- [ ] Task 5 — Notebook: Multi-Qubit Scaling & Entanglement Checker

## Self-Reflection

1. Apa konsep utama yang dipelajari?
2. Apa kesulitan yang ditemukan?
3. Mengapa dua state yang saling ortogonal ($90^\circ$ di ruang Hilbert) terletak berseberangan $180^\circ$ di permukaan Bloch sphere?
4. Bagaimana Anda membedakan state superposisi $|+\rangle$ dengan campuran statistik 50% $|0\rangle$ dan 50% $|1\rangle$ jika keduanya menghasilkan statistik identik saat diukur di computational basis?
5. Apa yang ingin Anda tanyakan atau diskusikan pada Meeting 2 (5 November)?

## Further Reading

- [IBM Quantum Learning — Basics of Quantum Information (Single & Multiple Systems)](https://learning.quantum.ibm.com/course/basics-of-quantum-information)
- [Quantum Country — Quantum Computing for the Very Curious](https://quantum.country/qcvc)
- [Grokking the Bloch Sphere (Interactive Visualizer)](https://javafxpert.github.io/grok-bloch/)
- M. A. Nielsen & I. L. Chuang, *Quantum Computation and Quantum Information*, Chapter 1 & Section 2.4 (Density Operator).
- [MIT OCW 8.05 — Quantum Physics II](https://ocw.mit.edu/courses/8-05-quantum-physics-ii-fall-2013/)
