# Lesson 03 — SSH & Networking

> 📅 **Self-study 3:** 23–28 Oktober 2026 · 💬 Dibahas pada **Meeting 2 (5 November)**

## Learning Objectives

Setelah menyelesaikan materi ini, peserta mampu:

- Menjelaskan peran jaringan komputer dan **SSH (Secure Shell)** dalam arsitektur computer cluster.
- Membedakan **IP address** (IPv4/IPv6, public vs private, loopback), **subnet mask / CIDR**, dan **gateway**.
- Menjelaskan cara kerja resolusi nama dengan **DNS** dan file lokal `/etc/hosts`.
- Membedakan protokol **TCP vs UDP** serta fungsi **port** dan **socket**.
- Menggunakan tool diagnostik jaringan Linux (`ip`, `ping`, `traceroute`/`tracepath`, `ss`, `dig`, `curl`, `nc`).
- Membuat **SSH keypair (`ed25519`)**, mengatur permission direktori `~/.ssh`, dan melakukan passwordless login.
- Mengelola banyak remote host (termasuk **ProxyJump** / bastion) secara rapi melalui `~/.ssh/config`.
- Mentransfer dan menyinkronkan file secara efisien menggunakan `scp` dan `rsync`, serta membuat **SSH tunnel** (port forwarding).

## Prerequisites

**Materi prasyarat**

- [Lesson 01 — Linux Fundamental](Lesson-01-Linux-Fundamental.md): navigasi command line, path, file permission (`chmod 700` / `600`).
- [Lesson 02 — Linux & Shell](Lesson-02-Linux-Shell.md): redirection, pipe, text processing, environment variable, bash scripting.

**Tools yang diperlukan**

- Environment Linux dari Lesson 01 (WSL2 / VM / native Ubuntu).
- Paket jaringan & SSH:

```bash
sudo apt update && sudo apt install -y iproute2 openssh-client openssh-server rsync dnsutils curl netcat-openbsd traceroute
```

> [!NOTE]
> `openssh-server` diinstal agar Anda dapat mempraktikkan SSH login, `scp`, `rsync`, dan port forwarding secara aman ke mesin sendiri (`localhost`) sebelum terhubung ke cluster sungguhan.

## Learning Materials

### 1. Mengapa Networking & SSH Penting di Cluster?

Sebuah computer cluster bukanlah satu komputer tunggal, melainkan puluhan hingga ribuan node yang saling terhubung melalui jaringan berkecepatan tinggi. Sebagai pengguna, Anda hampir **tidak pernah** duduk di depan monitor node cluster secara fisik — seluruh akses dilakukan dari laptop Anda melalui jaringan menggunakan **SSH**.

```text
┌──────────────┐    SSH (Port 22)     ┌──────────────┐    Jaringan Internal    ┌───────────────┐
│ Laptop Anda  │ ───────────────────► │  Login Node  │ ──────────────────────► │ Compute Nodes │
│  (WSL/Linux) │ ◄─────────────────── │ (Head/Jump)  │ ◄────────────────────── │ node01..nodeN │
└──────────────┘   Terminal & Tunnel  └──────────────┘     SLURM / MPI / NFS   └───────────────┘
```

- **Login node:** Pintu masuk utama tempat Anda mengedit kode, mengelola data, dan mengirim job.
- **Compute nodes:** Mesin pekerja tempat komputasi berat dijalankan; sering kali berada di jaringan privat dan hanya dapat dijangkau melalui login node.

### 2. Konsep Dasar Jaringan: IP Address, Subnet, & Loopback

Setiap perangkat (atau network interface) di jaringan membutuhkan alamat unik yang disebut **IP address**.

- **IPv4:** Terdiri dari 32 bit yang ditulis dalam 4 oktet desimal (0–255), misalnya `192.168.1.10`.
- **IPv6:** Terdiri dari 128 bit dalam format heksadesimal, misalnya `2001:db8::1` atau loopback `::1`.
- **MAC Address vs IP Address:** MAC address (`aa:bb:cc:dd:ee:ff`) adalah alamat fisik permanen milik network card untuk komunikasi di jaringan lokal (Layer 2), sedangkan IP address adalah alamat logis untuk perutean antar-jaringan (Layer 3).

**Rentang IP Khusus yang Wajib Dikenali:**

| Rentang IP (CIDR) | Jenis | Keterangan |
| ----------------- | ----- | ---------- |
| `127.0.0.0/8` (`127.0.0.1`) | **Loopback (`localhost`)** | Merujuk ke mesin itu sendiri; traffic tidak keluar ke kartu jaringan fisik |
| `10.0.0.0/8` | **Private IP** | Jaringan internal besar (kampus, kantor, jaringan internal cluster) |
| `172.16.0.0/12` | **Private IP** | Jaringan internal menengah (sering dipakai Docker & WSL2) |
| `192.168.0.0/16` | **Private IP** | Jaringan rumah/lab kecil (WiFi router) |
| Selain di atas | **Public IP** | Dapat dirutekan langsung di internet global |

**Notasi CIDR & Subnet Mask:**

Notasi `/24` pada `192.168.1.10/24` berarti **24 bit pertama** (`192.168.1`) adalah identitas jaringan (*network prefix*), dan **8 bit sisanya** (`.10`) adalah identitas host:

```text
IP Address : 192.168.1.10 / 24   (subnet mask: 255.255.255.0)
             └────┬────┘ └┬┘
           Network (24b) Host (8b) → tersedia 2^8 - 2 = 254 alamat host (.1 s/d .254)
```

Jika tujuan berada di subnet yang **sama**, paket dikirim langsung. Jika berada di subnet **berbeda**, paket dikirim ke **default gateway** (router) untuk diteruskan keluar jaringan.

### 3. DNS & `/etc/hosts`

Menghafal IP seperti `10.42.0.17` atau `140.82.121.4` tidak praktis. Linux menerjemahkan *hostname* menjadi IP address dengan urutan (diatur di `/etc/nsswitch.conf`):

1. **File `/etc/hosts`** — pemetaan statis lokal pada mesin Anda. Sangat umum dipakai di cluster untuk memberi nama node internal (`10.10.0.11 node01`).
2. **DNS (Domain Name System)** — server penerjemah terdistribusi; alamat DNS resolver yang dipakai sistem tercatat di `/etc/resolv.conf`.

```bash
cat /etc/hosts               # lihat pemetaan statis lokal
cat /etc/resolv.conf         # lihat DNS server yang digunakan
getent hosts localhost       # uji resolusi nama sesuai urutan nsswitch
dig +short github.com        # query DNS detail
nslookup github.com          # alternatif query DNS
```

### 4. Port, TCP vs UDP, & Socket

Satu komputer dengan satu IP address dapat menjalankan banyak layanan sekaligus (web server, SSH, database, Jupyter). **Port** (angka `0–65535`) membedakan layanan-layanan tersebut. Kombinasi `IP:Port` disebut **socket** (contoh: `127.0.0.1:22`).

| Port | Layanan | Protokol | Keterangan |
| ---- | ------- | -------- | ---------- |
| `22` | SSH / SCP / SFTP | TCP | Remote login & transfer file terenkripsi |
| `53` | DNS | UDP/TCP | Translasi nama domain ↔ IP |
| `80` | HTTP | TCP | Web tanpa enkripsi |
| `443` | HTTPS | TCP/UDP | Web terenkripsi (TLS) |
| `5432` | PostgreSQL | TCP | Database server |
| `8888` | Jupyter Notebook | TCP | Web UI notebook komputasi |

> [!NOTE]
> Port `0–1023` disebut *well-known ports* dan membutuhkan hak `root` untuk dibuka. User biasa di cluster umumnya memakai port di atas `1024` (misalnya `8000–9999`) saat menjalankan Jupyter atau dashboard lokal.

**Perbandingan TCP vs UDP:**

| Aspek | TCP (*Transmission Control Protocol*) | UDP (*User Datagram Protocol*) |
| ----- | ------------------------------------- | ------------------------------ |
| Koneksi | *Connection-oriented* (3-way handshake) | *Connectionless* (kirim langsung) |
| Keandalan | Menjamin paket sampai, berurutan, dan di-resend jika hilang | *Best-effort*, paket bisa hilang atau tidak berurutan |
| Overhead | Lebih tinggi | Sangat rendah (latensi kecil) |
| Contoh | SSH, HTTP, transfer file (`rsync`/`scp`) | DNS query, streaming video, game online |

### 5. Command Diagnostik Jaringan di Linux

Saat koneksi ke cluster atau aplikasi web bermasalah, gunakan toolkit berikut secara berurutan (dari lokal → jalur → layanan):

| Command | Fungsi | Contoh Praktis |
| ------- | ------ | -------------- |
| `ip addr` (`ip a`) | Melihat network interface & IP address | `ip -br a` (ringkas) |
| `ip route` (`ip r`) | Melihat tabel routing & default gateway | `ip r` |
| `ping` | Menguji keterjangkauan host (ICMP) & latensi | `ping -c 4 8.8.8.8` |
| `tracepath` / `traceroute` | Melacak hop router menuju tujuan | `tracepath github.com` |
| `ss` | Melihat socket/port yang sedang listening | `ss -tulnp` |
| `nc` (`netcat`) | Menguji apakah port TCP tertentu terbuka | `nc -zv localhost 22` |
| `curl` | Menguji endpoint HTTP/HTTPS dari terminal | `curl -I https://example.com` |

Arti flag `ss -tulnp`: `-t` (TCP), `-u` (UDP), `-l` (listening), `-n` (tampilkan angka port bukan nama layanan), `-p` (tampilkan nama & PID process).

### 6. SSH (Secure Shell): Cara Kerja & Public-Key Authentication

**SSH** mengenkripsi seluruh sesi terminal, password, dan data yang melewati jaringan. Alih-alih mengetik password setiap kali login, standar di cluster adalah **public-key authentication** menggunakan pasangan kunci kriptografi asimetris:

```text
┌───────────────────────────┐                   ┌───────────────────────────┐
│       Mesin Lokal         │                   │      Remote Server        │
│                           │                   │                           │
│  ~/.ssh/id_ed25519        │  (TIDAK PERNAH    │  ~/.ssh/authorized_keys   │
│  (Private Key - RAHASIA)  │   dikirim keluar) │  (berisi Public Key Anda) │
│                           │                   │                           │
│  ~/.ssh/id_ed25519.pub    │ ── disalin ke ──► │  Server verifikasi tanda  │
│  (Public Key - boleh bagikan)                 │  tangan digital via key   │
└───────────────────────────┘                   └───────────────────────────┘
```

**Langkah membuat & memasang SSH key (`ed25519`):**

```bash
# 1. Buat pasangan kunci Ed25519 (modern, cepat, aman)
ssh-keygen -t ed25519 -C "nama@comics-sg"

# 2. Salin public key ke remote server (akan meminta password 1 kali terakhir)
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host

# Atau secara manual di mesin lokal/server:
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
```

**Permission `~/.ssh` sangat ketat!** SSH server akan **menolak** key-based login jika file kunci terlalu terbuka dibaca user lain:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519 ~/.ssh/authorized_keys
chmod 644 ~/.ssh/id_ed25519.pub
```

> [!CAUTION]
> **Jangan pernah** membagikan atau meng-commit **private key** (`id_ed25519`) ke GitHub. Selain itu, saat pertama kali terhubung ke host baru, SSH menampilkan fingerprint dan menyimpannya di `~/.ssh/known_hosts`. Jika suatu hari muncul peringatan **`WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`**, jangan asal menghapus barisnya tanpa memastikan dengan admin cluster bahwa server memang baru di-reinstall (bisa menjadi indikasi serangan *Man-in-the-Middle*).

### 7. Konfigurasi SSH dengan `~/.ssh/config`

Mengetik `ssh -i ~/.ssh/id_cluster -p 2222 budi@10.20.30.40` berulang kali melelahkan. Simpan semua parameter di `~/.ssh/config` (permission `chmod 600 ~/.ssh/config`):

```sshconfig
# ~/.ssh/config
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3

Host comics-login
    HostName 10.20.30.40
    User budi
    Port 22
    IdentityFile ~/.ssh/id_ed25519

# Contoh node internal yang hanya bisa diakses lewat login node (bastion)
Host comics-node01
    HostName 10.20.31.11
    User budi
    ProxyJump comics-login
```

Dengan konfigurasi ini, Anda cukup mengetik `ssh comics-login` atau langsung melompat ke node internal dengan `ssh comics-node01`. `ServerAliveInterval 60` mengirim sinyal kecil setiap 60 detik agar koneksi SSH tidak diputus otomatis saat sesi idle.

### 8. Transfer File ke/dari Remote Server: `scp` vs `rsync`

| Fitur | `scp` (*Secure Copy*) | `rsync` (*Remote Sync*) |
| ----- | --------------------- | ----------------------- |
| Cara kerja | Menyalin seluruh file dari awal | **Delta transfer**: hanya mengirim bagian file yang berubah |
| Resume / efisiensi | Lambat untuk folder besar berulang | Sangat cepat & hemat bandwidth untuk sinkronisasi proyek |
| Filter file | Terbatas | Kaya (`--exclude`, `--include`) |
| Simulasi aman | Tidak ada | `--dry-run` (`-n`) |

```bash
# scp: salin file lokal ke remote, atau sebaliknya
scp data.csv comics-login:~/project/
scp -r comics-login:~/project/results ./local_results

# rsync: sinkronisasi direktori dengan kompresi (-z), archive (-a), verbose (-v)
rsync -avz --progress --dry-run ~/project/ comics-login:~/project/
rsync -avz --progress --exclude='*.tmp' --exclude='__pycache__/' ~/project/ comics-login:~/project/
```

> [!IMPORTANT]
> **Perhatikan tanda garis miring akhir (`/`) pada `rsync`!**
> - `rsync -avz src/ dest/` → menyalin **isi** di dalam `src` langsung ke dalam `dest/`.
> - `rsync -avz src dest/` → menyalin **folder `src` itu sendiri** sehingga menjadi `dest/src/`.
> Selalu jalankan `--dry-run` terlebih dahulu jika Anda memakai opsi `--delete`.

### 9. SSH Port Forwarding (Tunneling)

Banyak tool di cluster (Jupyter Lab, TensorBoard, dashboard monitoring) hanya mendengarkan koneksi di `localhost` pada server dan diblokir oleh firewall dari luar. **Local port forwarding (`-L`)** membuat terowongan terenkripsi dari port laptop Anda ke port di remote host:

```text
Browser Anda ──► localhost:9000 ══════(SSH Tunnel Terenkripsi)══════► remote:8000
                  (Laptop)                                           (Server/Cluster)
```

```bash
# Teruskan localhost:9000 di laptop ke localhost:8000 di remote host
ssh -N -L 9000:localhost:8000 comics-login
```

- `-L <local_port>:<target_host_dari_sisi_server>:<target_port>`: port lokal dan port tujuan tidak harus sama.
- `-N`: jangan buka shell interaktif, cukup buka tunnel saja (hentikan dengan `Ctrl+C`).

## Guided Practice

Jalankan seluruh langkah berikut di terminal Linux/WSL2 Anda secara berurutan.

**Step 1 — Inspeksi jaringan lokal**

```bash
ip -br addr
ip route
ss -tulnp
```

Amati interface yang aktif (biasanya `lo` untuk loopback dan `eth0`/`wlan0` untuk jaringan utama) serta default gateway Anda.

**Step 2 — Uji DNS dan konektivitas**

```bash
cat /etc/hosts
dig +short github.com
ping -c 3 1.1.1.1
curl -I https://example.com
```

**Step 3 — Buat pasangan kunci SSH Ed25519**

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/id_comics_lab -C "comics-lab"
ls -l ~/.ssh/id_comics_lab*
```

**Step 4 — Siapkan lab SSH lokal (`localhost`)**

Aktifkan SSH server lokal dan daftarkan public key Anda agar bisa login tanpa password ke `localhost`:

```bash
sudo service ssh start || sudo systemctl start ssh
sudo service ssh status || sudo systemctl status ssh --no-pager

cat ~/.ssh/id_comics_lab.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

ssh -i ~/.ssh/id_comics_lab "$USER@localhost" "hostname && whoami"
```

**Step 5 — Konfigurasi `~/.ssh/config` dan uji `scp` & `rsync`**

Tambahkan blok berikut ke `~/.ssh/config` (ganti `<username_anda>` sesuai output `whoami`):

```bash
cat >> ~/.ssh/config << EOF

Host local-cluster
    HostName 127.0.0.1
    User $USER
    IdentityFile ~/.ssh/id_comics_lab
    ServerAliveInterval 60
EOF
chmod 600 ~/.ssh/config
```

Uji transfer file ke `/tmp/lab_sync`:

```bash
mkdir -p ~/comics-sg/week03/src
echo "alpha=1" > ~/comics-sg/week03/src/config.txt
echo "temp" > ~/comics-sg/week03/src/debug.tmp

ssh local-cluster "mkdir -p /tmp/lab_sync"
rsync -avz --dry-run --exclude='*.tmp' ~/comics-sg/week03/src/ local-cluster:/tmp/lab_sync/
rsync -avz --exclude='*.tmp' ~/comics-sg/week03/src/ local-cluster:/tmp/lab_sync/
ls -la /tmp/lab_sync/
```

**Step 6 — Uji SSH Port Forwarding**

Buka **Terminal 1** dan jalankan web server Python sederhana di port `8000`:

```bash
python3 -m http.server 8000 --directory ~/comics-sg/week03/src --bind 127.0.0.1
```

Buka **Terminal 2** dan buat tunnel dari port `9000` ke port `8000`:

```bash
ssh -f -N -L 9000:127.0.0.1:8000 local-cluster
curl -I http://127.0.0.1:9000/config.txt
ss -tulnp | grep -E "8000|9000"
```

Matikan server di Terminal 1 dengan `Ctrl+C` dan hentikan proses tunnel SSH di Terminal 2 (`pkill -f "ssh -f -N -L 9000"`).

## Assignment (Referencing ke /Assignment)

Kerjakan **[Assignment 03 — SSH & Networking](../Assignment/Assignment-03-SSH-Networking.md)**. Deadline: **28 Oktober 2026, 23:59 WIB**.

- [ ] Task 1 — Conceptual Questions
- [ ] Task 2 — Network Inspection & Troubleshooting
- [ ] Task 3 — SSH Keypair, Key-Based Login, & `~/.ssh/config`
- [ ] Task 4 — File Transfer & Sync Script (`sync_project.sh`)
- [ ] Task 5 — SSH Port Forwarding & Self-Reflection

## Self-Reflection

1. Apa konsep utama yang dipelajari?
2. Apa kesulitan yang ditemukan?
3. Mengapa file `~/.ssh/id_ed25519` wajib memiliki permission `600`, dan apa risiko jika file tersebut dapat dibaca oleh pengguna lain di mesin yang sama?
4. Dalam skenario apa Anda akan memilih `rsync` dibandingkan `scp` saat bekerja di computer cluster?
5. Apa yang ingin Anda tanyakan atau diskusikan pada Meeting 2 (5 November)?

## Further Reading

- [The Missing Semester of Your CS Education (MIT) — Command-Line Environment (SSH & Multiplexers)](https://missing.csail.mit.edu/2020/command-line/)
- [OpenSSH Manual Pages — `ssh_config(5)` & `ssh(1)`](https://man.openbsd.org/ssh_config)
- [ArchWiki — OpenSSH](https://wiki.archlinux.org/title/OpenSSH) — referensi lengkap konfigurasi key, agent, dan ProxyJump.
- [ArchWiki — rsync](https://wiki.archlinux.org/title/Rsync)
- [Julia Evans (Wizard Zines) — Networking & `ss` / `dig` Guides](https://jvns.ca/categories/networking/)
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) — praktik langsung koneksi SSH ke server remote.
