# Assignment 03 — SSH & Networking

> 📅 **Periode:** 23–28 Oktober 2026 · ⏰ **Deadline:** 28 Oktober 2026, 23:59 WIB
> 📚 **Materi terkait:** [Lesson 03 — SSH & Networking](../Resource/Lesson-03-SSH-Networking.md)

## Tujuan

Assignment ini menguji pemahaman Anda tentang konsep dasar jaringan komputer di Linux, diagnostik koneksi dengan command line, konfigurasi autentikasi SSH berbasis kunci, otomatisasi sinkronisasi file dengan `rsync`, serta penggunaan SSH port forwarding.

## Deliverables

Upload deliverables ke repository GitHub masing-masing dengan ketentuan:
- **Format nama repository:** `<nama>-CSG-2026` (contoh: `budi-CSG-2026`; CSG = *Comics Study Group*).
- **README.md:** Wajib menyertakan file `README.md` pada root repository yang berisi deskripsi repository (format dibebaskan).
- **Struktur folder:** Masukkan deliverables ke dalam folder:

```text
assignment-03/
├── answers.md          ← jawaban Task 1, 2, 3, 5 + refleksi
├── network_audit.txt   ← output diagnostik jaringan Task 2
├── ssh_config_sample   ← salinan konfigurasi ~/.ssh/config Task 3 (tanpa key sensitif)
├── sync_project.sh     ← script sinkronisasi Task 4
└── rsync_log.txt       ← log uji coba 2x sync Task 4
```

> [!CAUTION]
> **Dilarang keras** memasukkan file **private key** (`id_ed25519` atau sejenisnya) ke dalam repository GitHub. Yang dikumpulkan hanyalah konfigurasi `~/.ssh/config` (`ssh_config_sample`) dan output verifikasi di `answers.md`.

---

## Task 1 — Conceptual Questions

Jawab dengan kata-kata Anda sendiri (3–5 kalimat per soal) di `answers.md`.

1. Jelaskan perbedaan **private IP** dan **public IP**, serta mengapa sebuah jaringan dengan CIDR `/24` memiliki 254 alamat host yang dapat digunakan, sedangkan `/16` memiliki jauh lebih banyak host.
2. Bandingkan protokol **TCP** dan **UDP**. Mengapa SSH dan `rsync` harus menggunakan TCP, bukan UDP?
3. Jelaskan alur **public-key authentication** pada SSH. Mengapa server SSH menolak login jika permission direktori `~/.ssh` bukan `700` atau file private key/authorized_keys terlalu permisif (misal `644` pada private key)?
4. Apa fungsi file `~/.ssh/known_hosts` dan bahaya keamanan apa yang dicegahnya?
5. Jelaskan perbedaan cara kerja `scp` dan `rsync` saat Anda memperbarui 1 file kecil di dalam direktori proyek berukuran 2 GB.

## Task 2 — Network Inspection & Troubleshooting

Jalankan seluruh command inspeksi berikut di terminal Linux/WSL2 Anda dan simpan hasilnya secara rapi (diberi header pemisah per command) ke file `network_audit.txt`:

```bash
{
  echo "=== IP ADDR ==="; ip -br addr
  echo "=== IP ROUTE ==="; ip route
  echo "=== LISTENING SOCKETS ==="; ss -tulnp
  echo "=== ETC HOSTS ==="; cat /etc/hosts
  echo "=== DNS RESOLVE ==="; dig +short github.com
  echo "=== PING ==="; ping -c 4 1.1.1.1
  echo "=== TRACEPATH ==="; tracepath -n 1.1.1.1 | head -n 15
} > network_audit.txt
```

*(Jika `dig` atau `tracepath` belum terpasang, instal `dnsutils` dan `iputils-tracepath`, atau gunakan `nslookup` / `traceroute`.)*

Berdasarkan isi `network_audit.txt`, jawab di `answers.md`:

1. Sebutkan nama interface utama Anda (selain `lo`), IP address-nya, dan notasi CIDR-nya. Termasuk rentang IP private kelas apa alamat tersebut?
2. Apa alamat **default gateway** Anda pada output `ip route`?
3. Sebutkan minimal 2 port yang berstatus `LISTEN` pada `ss -tulnp` (jika hanya `ssh` yang aktif, nyalakan dulu service SSH dan uji dengan `python3 -m http.server` sesaat atau amati daemon sistem Anda).
4. Berapa rata-rata *round-trip time* (RTT / `avg`) dari hasil `ping -c 4 1.1.1.1`?

## Task 3 — SSH Keypair, Key-Based Login, & `~/.ssh/config`

Konfigurasikan akses SSH tanpa password ke `localhost` (atau ke remote server uji coba jika tersedia di lab Anda):

1. Buat pasangan kunci SSH baru bertipe `ed25519` (misal `~/.ssh/id_csg_2026`).
2. Pastikan service SSH berjalan (`sudo service ssh status` atau `systemctl status ssh`), lalu daftarkan public key ke `~/.ssh/authorized_keys` dengan permission yang benar (`700` untuk `~/.ssh`, `600` untuk private key dan `authorized_keys`).
3. Buat/perbarui `~/.ssh/config` dengan minimal dua blok konfigurasi:
   - `Host local-cluster`: terhubung ke `127.0.0.1` menggunakan user Anda, `IdentityFile ~/.ssh/id_csg_2026`, dan `ServerAliveInterval 60`.
   - `Host compute-node`: contoh konfigurasi node internal (`HostName 10.10.0.21`) yang melompat melalui `ProxyJump local-cluster`.
4. Uji login non-interaktif dengan mode verbose terbatas:
   ```bash
   ssh -v local-cluster "whoami; hostname; date" 2>&1 | grep -E "Offering|Authenticated|local-cluster" -A 1 || ssh local-cluster "whoami; hostname; date"
   ```
   *(Anda juga dapat menjalankan `ssh -o PasswordAuthentication=no local-cluster "echo OK"` untuk membuktikan login benar-benar menggunakan key, bukan password.)*
5. Salin isi `~/.ssh/config` ke file `ssh_config_sample` (pastikan tidak ada informasi sensitif), dan tempelkan output verifikasi `ls -la ~/.ssh` serta hasil command langkah 4 ke `answers.md`.

## Task 4 — File Transfer & Sync Script (`sync_project.sh`)

Buat bash script `sync_project.sh` untuk mengotomasi sinkronisasi direktori proyek lokal ke remote target (menggunakan alias `local-cluster` atau argumen host).

**Spesifikasi:**

- Memiliki shebang `#!/bin/bash` dan `set -euo pipefail`.
- Format pemakaian: `./sync_project.sh [--dry-run] <source_dir> <remote_target>`
  - Contoh: `./sync_project.sh ./sim_project local-cluster:/tmp/comics_backup/`
  - Jika jumlah argumen tidak sesuai → tampilkan pesan usage ke **stderr** dan `exit 1`.
  - Jika `<source_dir>` bukan direktori yang valid → tampilkan pesan error ke **stderr** dan `exit 2`.
- Mendukung flag opsional `--dry-run` (meneruskan `-n` ke `rsync`).
- Menjalankan `rsync -avz --delete --stats` dengan mengabaikan file/folder berikut:
  - `*.tmp`
  - `*.log`
  - `__pycache__/`
- Pastikan path sumber diakhiri `/` secara konsisten (atau dokumentasikan perilakunya) dan tampilkan ringkasan status sukses/gagal.

**Pengujian yang wajib dilakukan (simpan seluruh output ke `rsync_log.txt`):**

1. Buat direktori uji `sim_project/` berisi minimal 4 file (termasuk `main.py`, `data.csv`, `notes.tmp`, dan `run.log`).
2. Jalankan `--dry-run` terlebih dahulu dan catat ke `rsync_log.txt`.
3. Jalankan sinkronisasi pertama (tanpa `--dry-run`) ke `local-cluster:/tmp/comics_backup/` dan catat ke `rsync_log.txt`.
4. Modifikasi hanya 1 file (`main.py`), lalu jalankan sinkronisasi kedua dan simpan ke `rsync_log.txt`. Buktikan melalui bagian `Number of regular files transferred` / `sent ... bytes` bahwa `rsync` hanya mentransfer file yang berubah dan mengabaikan `.tmp`/`.log`.

## Task 5 — SSH Port Forwarding & Self-Reflection

1. Buat direktori `web_demo/` dengan file `index.html` sederhana (`<h1>Halo dari Port Forwarding!</h1>`).
2. Jalankan web server lokal pada port `8080`:
   ```bash
   python3 -m http.server 8080 --directory web_demo --bind 127.0.0.1
   ```
3. Dari terminal lain, buka SSH local port forwarding dari port `9090` ke `127.0.0.1:8080` melalui `local-cluster`:
   ```bash
   ssh -N -L 9090:127.0.0.1:8080 local-cluster
   ```
4. Dari terminal ketiga, verifikasi koneksi tunnel berhasil:
   ```bash
   curl -i http://127.0.0.1:9090/
   ss -tulnp | grep -E "8080|9090"
   ```
5. Di `answers.md`:
   - Tempelkan output `curl` dan `ss -tulnp`.
   - Gambarkan diagram alur traffic singkat (Client `curl` → port `9090` → SSH tunnel → port `8080`).
   - Jawab seluruh 5 pertanyaan **Self-Reflection** dari Lesson 03.

---

## Bonus (Opsional)

1. Setup **SSH Agent** (`eval "$(ssh-agent -s)"` dan `ssh-add`) dengan kunci ber-passphrase, lalu jelaskan manfaat passphrase + agent dibandingkan private key tanpa passphrase.
2. Tambahkan logging ber-timestamp otomatis dan flag `--help` pada `sync_project.sh`, lalu uji dengan `shellcheck sync_project.sh` hingga 0 warning.

## Rubrik Penilaian

| Komponen | Bobot |
| -------- | ----- |
| Task 1 — Conceptual questions | 15% |
| Task 2 — Network inspection & troubleshooting | 20% |
| Task 3 — SSH keypair, login, & `~/.ssh/config` | 25% |
| Task 4 — `sync_project.sh` & verifikasi delta sync | 25% |
| Task 5 — Port forwarding & self-reflection | 15% |
| Bonus | +10% |

**Kriteria script yang baik:** shebang jelas, `set -euo pipefail`, validasi argumen dan direktori lengkap, variable di-quote, serta tidak ada private key yang ikut terunggah.
