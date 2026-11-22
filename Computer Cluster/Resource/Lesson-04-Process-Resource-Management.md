# Lesson 04 — Process & Resource Management

> 📅 **Self-study 4:** 29 Oktober–4 November 2026 · 💬 Dibahas pada **Meeting 2 (5 November)**

## Learning Objectives

Setelah menyelesaikan materi ini, peserta mampu:

- Menjelaskan konsep **process**, **PID**, **PPID**, dan hierarki **process tree** di Linux.
- Mengidentifikasi **process state** (`R`, `S`, `D`, `T`, `Z`) dan membedakan zombie vs orphan process.
- Memantau process yang berjalan menggunakan `ps`, `top`, `htop`, `pgrep`, dan direktori `/proc`.
- Mengirim **signal** (`SIGINT`, `SIGTERM`, `SIGKILL`, `SIGSTOP`, `SIGCONT`) dengan `kill` dan `pkill` secara tepat.
- Mengelola job di terminal dengan **foreground/background job control** (`&`, `Ctrl+Z`, `jobs`, `bg`, `fg`, `nohup`) serta **terminal multiplexer** (`tmux`).
- Mengatur prioritas penjadwalan CPU process menggunakan `nice` dan `renice`.
- Membaca penggunaan CPU, **load average**, memory (`free` vs `available` + OOM Killer), dan disk (`df` vs `du`).
- Menghubungkan manajemen resource manual pada satu mesin dengan konsep **resource allocation** pada scheduler cluster (SLURM).

## Prerequisites

**Materi prasyarat**

- [Lesson 01 — Linux Fundamental](Lesson-01-Linux-Fundamental.md): filesystem (`/proc`), permission, command dasar.
- [Lesson 02 — Linux & Shell](Lesson-02-Linux-Shell.md): pipe, shell scripting, exit code.
- [Lesson 03 — SSH & Networking](Lesson-03-SSH-Networking.md): bekerja melalui sesi SSH ke mesin remote.

**Tools yang diperlukan**

- Environment Linux (WSL2 / VM / native Ubuntu) dengan utilitas `procps` (`ps`, `top`, `free`, `vmstat`), `htop`, `tmux`, dan `python3`.

```bash
sudo apt update && sudo apt install -y procps htop tmux psmisc
```

## Learning Materials

### 1. Apa itu Process? PID, PPID, & Process Tree

- **Program** adalah file executable yang tersimpan pasif di disk (misal `/usr/bin/python3`).
- **Process** adalah instansi dari program yang sedang berjalan di memory beserta resource-nya (memory, file terbuka, environment variable, register CPU).

Setiap process memiliki nomor identifikasi unik **PID (*Process ID*)** dan **PPID (*Parent Process ID*)** — yaitu process yang melahirkannya. Seluruh process membentuk sebuah pohon yang berakar pada **PID 1** (`systemd` atau `init`):

```text
PID 1 (systemd)
 ├── PID 412 (sshd)
 │    └── PID 1805 (sshd: budi@pts/0)
 │         └── PID 1810 (bash)
 │              ├── PID 2044 (python3 sim.py)
 │              └── PID 2051 (ps aux)
 └── PID 520 (cron)
```

Saat Anda menjalankan command dari `bash`, shell melakukan *fork* (menduplikasi diri) lalu *exec* (mengganti isi dengan program baru), sehingga `bash` menjadi parent bagi command tersebut.

### 2. Process States

Di kolom `STAT` pada `ps` atau `S` pada `top`, Linux melaporkan kondisi setiap process:

| Kode | Nama | Arti |
| ---- | ---- | ---- |
| `R` | **Running / Runnable** | Sedang berjalan di CPU atau siap menunggu giliran CPU |
| `S` | **Interruptible Sleep** | Menunggu event/input (misal menunggu ketikan atau data jaringan) |
| `D` | **Uninterruptible Sleep** | Menunggu operasi I/O disk/network (NFS hang); **tidak bisa di-kill** sampai I/O selesai |
| `T` | **Stopped** | Dijeda sementara (misal dengan `Ctrl+Z` atau `SIGSTOP`) |
| `Z` | **Zombie** | Sudah selesai berjalan, tetapi parent-nya belum mengambil exit code-nya |

> [!NOTE]
> **Zombie vs Orphan:**
> - **Zombie (`Z`)** tidak memakan CPU maupun RAM lagi (hanya menyisakan satu entri kecil di process table). Anda tidak bisa membunuh zombie dengan `kill -9` karena ia sudah mati — yang perlu dihentikan/diperbaiki adalah **parent process**-nya (PPID).
> - **Orphan** adalah child process yang masih hidup ketika parent-nya mati; kernel otomatis mengadopsinya ke PID 1 (`systemd`).

### 3. Inspeksi Process

| Command | Fungsi | Contoh |
| ------- | ------ | ------ |
| `ps aux` | Daftar seluruh process semua user (format BSD) | `ps aux \| grep python` |
| `ps -ef` | Daftar seluruh process dengan PPID | `ps -ef \| head -n 15` |
| `ps -eo ...` | Kolom kustom + sorting | `ps -eo pid,ppid,ni,stat,pcpu,pmem,cmd --sort=-%cpu \| head` |
| `pgrep` | Cari PID berdasarkan nama/pola | `pgrep -af python3` |
| `pstree` | Visualisasi pohon process | `pstree -p $$` |
| `top` / `htop` | Monitor interaktif real-time (`q` keluar, `P` sort CPU, `M` sort RAM) | `htop -u "$USER"` |

Seluruh data tersebut sebenarnya dibaca dari filesystem virtual `/proc/<PID>/`:

```bash
ls /proc/$$/                   # $$ adalah PID shell Anda saat ini
cat /proc/$$/status | head     # metadata process (State, Pid, PPid, VmRSS)
```

### 4. Signals & Menghentikan Process

**Signal** adalah notifikasi asinkron dari kernel atau user ke sebuah process. Daftar signal penting:

| Nomor | Nama | Shortcut / Fungsi | Dapat Diabaikan (`trap`)? |
| ----- | ---- | ----------------- | ------------------------- |
| `1` | `SIGHUP` | Terminal terputus / reload konfigurasi daemon | Ya |
| `2` | `SIGINT` | Interupsi dari keyboard (`Ctrl+C`) | Ya |
| `9` | `SIGKILL` | Paksa bunuh oleh kernel seketika | **Tidak** |
| `15` | `SIGTERM` | Permintaan berhenti secara baik-baik (**default `kill`**) | Ya |
| `18` | `SIGCONT` | Lanjutkan process yang di-stop | Tidak (lanjutkan) |
| `19` | `SIGSTOP` | Bekukan/pause process sementara | **Tidak** |

```bash
kill 2044             # kirim SIGTERM (15) — beri kesempatan program simpan checkpoint
kill -SIGTERM 2044    # sama dengan di atas
kill -9 2044          # kirim SIGKILL (9) — pilihan TERAKHIR jika SIGTERM gagal
pkill -u "$USER" -f "python3 sim.py"   # hentikan berdasarkan nama command
```

> [!IMPORTANT]
> Selalu gunakan `SIGTERM` (`kill <PID>`) terlebih dahulu sebelum `SIGKILL` (`kill -9 <PID>`). Dalam simulasi ilmiah, `SIGTERM` memberi kesempatan program untuk menutup file hasil atau menulis *checkpoint*, sedangkan `SIGKILL` langsung memotong eksekusi dan berisiko merusak file output yang sedang ditulis.

### 5. Foreground, Background, & Job Control

Secara default, command berjalan di **foreground** dan mengunci prompt shell Anda sampai selesai.

```bash
python3 long_sim.py &          # jalankan langsung di background
jobs                           # lihat daftar job di shell saat ini
```

Jika program sudah terlanjur berjalan di foreground:

1. Tekan **`Ctrl+Z`** → mengirim `SIGTSTP` (pause job).
2. Ketik **`bg %1`** → melanjutkan job nomor 1 di background.
3. Ketik **`fg %1`** → membawa kembali job nomor 1 ke foreground.
4. Ketik **`wait`** → di dalam bash script, menunggu semua background job selesai sebelum lanjut.

**Masalah saat bekerja lewat SSH:** Jika Anda menutup terminal atau koneksi SSH putus, shell mengirim `SIGHUP` ke seluruh child job-nya sehingga simulasi Anda ikut mati! Untuk mencegahnya pada pekerjaan singkat di satu mesin, gunakan `nohup`:

```bash
nohup python3 long_sim.py > sim.log 2>&1 &
```

### 6. Terminal Multiplexer: `tmux`

Daripada hanya mengandalkan `nohup`, pengguna cluster dan server hampir selalu memakai **`tmux`**. `tmux` menjaga sesi terminal tetap hidup di server meskipun SSH Anda terputus (*detach* → *reattach*), dan memungkinkan banyak jendela/panel dalam satu koneksi SSH.

```text
Laptop (SSH putus) ──X──► Server tetap menjalankan sesi tmux [comics-sim]
Laptop (SSH lagi)  ─────► tmux attach -t comics-sim  ──► lanjut tepat di posisi terakhir!
```

| Aksi | Command / Shortcut |
| ---- | ------------------ |
| Buat sesi baru bernama `work` | `tmux new -s work` |
| Lihat daftar sesi aktif | `tmux ls` |
| **Detach** (tinggalkan berjalan) | Tekan `Ctrl+b` lalu lepas, tekan `d` |
| Masuk kembali ke sesi `work` | `tmux attach -t work` |
| Buat window baru / pindah window | `Ctrl+b c` / `Ctrl+b n` (atau angka `0..9`) |
| Split pane vertikal / horizontal | `Ctrl+b %` / `Ctrl+b "` |
| Pindah antar pane | `Ctrl+b` + tombol panah |
| Tutup sesi / pane | `exit` atau `Ctrl+d` |

> [!TIP]
> Prefix default `tmux` adalah **`Ctrl+b`**: tekan `Ctrl` dan `b` bersamaan, **lepas kedua tombol**, baru tekan tombol perintah (misalnya `d`).

### 7. Prioritas Process: `nice` & `renice`

Linux memberi nilai **niceness (`NI`)** dari **`-20`** (prioritas tertinggi / paling "egois") hingga **`+19`** (prioritas terendah / paling "baik hati" mengalah ke process lain). Default-nya adalah **`0`**.

- User biasa **hanya** bisa menurunkan prioritas (`0` → `+19`), tidak bisa membuat negatif tanpa `root`.

```bash
nice -n 15 python3 heavy_calc.py     # jalankan dari awal dengan niceness +15
renice -n 10 -p 2044                 # ubah niceness process PID 2044 yang sedang berjalan
```

> [!WARNING]
> **Etika Login Node di Cluster:** Login node dipakai bersama puluhan pengguna lain. Jangan pernah menjalankan simulasi berat di login node (bahkan dengan `nice -n 19`) — simulasi berat wajib dikirim ke compute node melalui **SLURM**.

### 8. Monitoring Resource Sistem: CPU, Memory, Disk, & Load Average

**1. CPU & Load Average (`nproc`, `lscpu`, `uptime`)**

```bash
$ nproc
4
$ uptime
 14:22:08 up 3 days, 2 users, load average: 1.85, 1.40, 0.95
```

Tiga angka **load average** menunjukkan rata-rata jumlah process yang **sedang berjalan (`R`) atau menunggu I/O (`D`)** dalam **1, 5, dan 15 menit terakhir**:
- Pada mesin **4 core**, load `2.00` berarti ~50% kapasitas dipakai.
- Load `4.00` berarti seluruh 4 core penuh terpakai.
- Load `12.00` pada 4 core berarti mesin **overloaded** (antrean panjang / bottleneck I/O).

**2. Memory (`free -h`)**

```text
               total        used        free      shared  buff/cache   available
Mem:            15Gi       4.2Gi       1.1Gi       210Mi        10Gi        10Gi
Swap:          2.0Gi          0B       2.0Gi
```

- Jangan panik jika kolom `free` terlihat kecil! Linux menggunakan RAM kosong sebagai **cache disk (`buff/cache`)** agar akses file cepat, dan otomatis melepasnya jika aplikasi butuh RAM.
- Lihatlah kolom **`available`** untuk mengetahui berapa RAM yang benar-benar masih tersedia.
- Jika RAM + swap habis total, kernel memicu **OOM Killer (*Out-Of-Memory Killer*)** yang akan menembak mati process pemakan RAM terbesar (biasanya simulasi Anda!) dengan sinyal `SIGKILL` (`Exit code 137`).

**3. Disk (`df -h` vs `du -sh`)**

```bash
df -h ~                  # sisa kapasitas filesystem / partisi (disk free)
du -sh ~/*               # ukuran tiap folder/file (disk usage)
du -sh ~/* 2>/dev/null | sort -hr | head -n 5   # 5 folder terbesar
```

### 9. Resource Limits (`ulimit -a`) & Jembatan ke SLURM

User memiliki batas resource per shell yang dapat dicek dengan `ulimit -a` (misalnya jumlah file terbuka `-n` atau ukuran stack `-s`). Namun di lingkungan cluster multi-user, mengelola process dengan `nohup`, `nice`, dan `tmux` secara manual tidak lagi cukup karena tidak ada koordinasi antar-pengguna atau antar-node.

Mulai **Lesson 05 & 06**, Anda akan melihat bagaimana **SLURM** mengambil alih seluruh konsep minggu ini — memilih node yang idle, membatasi CPU/RAM agar terhindar dari OOM, dan menjadwalkan ribuan job secara adil.

## Guided Practice

**Step 1 — Jelajahi process tree & `/proc`**

```bash
ps -ef | head -n 15
pstree -p $$
cat /proc/$$/status | grep -E "Name|State|Pid|PPid|VmRSS"
```

**Step 2 — Job control di terminal**

```bash
sleep 120 &
sleep 180 &
jobs -l
fg %1
# Tekan Ctrl+Z untuk menjeda, lalu lanjutkan di background:
bg %1
jobs -l
kill %1 %2
jobs
```

**Step 3 — Uji beban CPU ringan + `nice` dan pantau di `top`/`htop`**

Jalankan worker Python ringan di background dengan niceness normal (`0`) dan niceness rendah (`15`):

```bash
python3 -c "import time; t=time.time()+20; x=0
while time.time()<t: x+=1" &
PID1=$!

nice -n 15 python3 -c "import time; t=time.time()+20; x=0
while time.time()<t: x+=1" &
PID2=$!

ps -eo pid,ni,stat,pcpu,pmem,comm -p "$PID1,$PID2"
```

Buka `htop` (atau `top -p "$PID1,$PID2"`) untuk melihat nilai `NI` dan `%CPU` secara live, lalu tekan `q` untuk keluar setelah 20 detik selesai.

**Step 4 — Inspeksi resource sistem**

```bash
nproc
uptime
free -h
df -h ~
du -sh ~/* 2>/dev/null | sort -hr | head -n 5
```

**Step 5 — Latihan dasar `tmux`**

```bash
tmux new -s latihan
```

Di dalam sesi `tmux`, jalankan loop kecil:

```bash
for i in {1..30}; do echo "Tick $i - $(date +%T)"; sleep 1; done
```

Saat loop masih berjalan, tekan **`Ctrl+b`** lalu **`d`** untuk detach. Anda kembali ke shell normal, sementara loop terus berjalan:

```bash
tmux ls
tmux attach -t latihan
```

Tunggu selesai atau hentikan dengan `Ctrl+C`, lalu ketik `exit` untuk menutup sesi `tmux`.

## Assignment (Referencing ke /Assignment)

Kerjakan **[Assignment 04 — Process & Resource Management](../Assignment/Assignment-04-Process-Resource-Management.md)**. Deadline: **4 November 2026, 23:59 WIB**.

- [ ] Task 1 — Conceptual Questions
- [ ] Task 2 — Process Inspection & Signal Lab
- [ ] Task 3 — Resource Monitoring Script (`monitor.sh`)
- [ ] Task 4 — `tmux` & Persistent Background Job
- [ ] Task 5 — Disk Usage Audit & Self-Reflection

## Self-Reflection

1. Apa konsep utama yang dipelajari?
2. Apa kesulitan yang ditemukan?
3. Mengapa `free -h` sering menunjukkan kolom `free` sangat kecil padahal sistem masih lancar, dan kolom mana yang seharusnya Anda periksa sebelum menjalankan komputasi besar?
4. Mengapa `SIGTERM` harus dicoba lebih dulu daripada `SIGKILL` (`kill -9`) ketika menghentikan program simulasi yang sedang berjalan?
5. Apa yang ingin Anda tanyakan atau diskusikan pada Meeting 2 (5 November)?

## Further Reading

- [The Linux Command Line (William Shotts) — Chapter 10: Processes](https://linuxcommand.org/lc3_lts0100.php)
- [Julia Evans — Understanding Linux Process & Memory Tools](https://jvns.ca/categories/linux/)
- [tmux Cheat Sheet & Quick Reference](https://tmuxcheatsheet.com/)
- [Brendan Gregg — Linux Performance Analysis in 60,000 Milliseconds](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55)
- [Ubuntu Server Documentation — Monitoring & System Resources](https://ubuntu.com/server/docs)
- [GNU/Linux `proc(5)` Manual Page](https://man7.org/linux/man-pages/man5/proc.5.html)
