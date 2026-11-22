# Assignment 04 — Process & Resource Management

> 📅 **Periode:** 29 Oktober–4 November 2026 · ⏰ **Deadline:** 4 November 2026, 23:59 WIB
> 📚 **Materi terkait:** [Lesson 04 — Process & Resource Management](../Resource/Lesson-04-Process-Resource-Management.md)

## Tujuan

Assignment ini melatih kemampuan Anda menginspeksi dan mengendalikan process Linux, memahami sinyal (`SIGTERM` vs `SIGKILL`), menulis script monitoring resource sistem, menjaga job tetap berjalan melalui `tmux`, serta mengaudit penggunaan disk.

## Deliverables

Upload deliverables ke repository GitHub masing-masing dengan ketentuan:
- **Format nama repository:** `<nama>-CSG-2026` (contoh: `budi-CSG-2026`; CSG = *Comics Study Group*).
- **README.md:** Wajib menyertakan file `README.md` pada root repository yang berisi deskripsi repository (format dibebaskan).
- **Struktur folder:** Masukkan deliverables ke dalam folder:

```text
assignment-04/
├── answers.md          ← jawaban Task 1, 2, 3 (analisis), 4, 5 + refleksi
├── cpu_worker.sh       ← script worker Task 2
├── monitor.sh          ← script monitoring Task 3
├── monitor_sample.csv  ← hasil sampling minimal 5 baris data Task 3
└── tmux_session.txt    ← bukti & log sesi tmux Task 4
```

---

## Task 1 — Conceptual Questions

Jawab dengan kata-kata Anda sendiri (3–5 kalimat per soal) di `answers.md`.

1. Jelaskan perbedaan antara **program** dan **process**. Apa peran **PID** dan **PPID** dalam sebuah process tree?
2. Jelaskan arti kode process state `R`, `S`, `D`, dan `Z`. Mengapa zombie process (`Z`) tidak dapat dibunuh langsung dengan `kill -9 <PID>`?
3. Jelaskan perbedaan mekanisme dan dampak `SIGTERM` (`kill`) vs `SIGKILL` (`kill -9`) bagi program komputasi yang sedang menulis file hasil/checkpoint.
4. Pada output `free -h`, jelaskan perbedaan kolom `free`, `buff/cache`, dan `available`. Apa yang dilakukan **OOM Killer** jika RAM dan swap benar-benar habis?
5. Anda menjalankan `uptime` dan melihat `load average: 4.20, 3.80, 2.50`. Bagaimana interpretasi kondisi tersebut jika mesin memiliki **2 CPU core** dibandingkan jika mesin memiliki **8 CPU core**?

## Task 2 — Process Inspection & Signal Lab

Buat script `cpu_worker.sh` untuk mempraktikkan *signal handling* (`trap`), prioritas (`nice`), dan perbedaan `SIGTERM` vs `SIGKILL`.

**Spesifikasi `cpu_worker.sh`:**

- Memiliki shebang `#!/bin/bash` dan `set -euo pipefail`.
- Menerima argumen opsional label worker (`NAME=${1:-"worker"}`).
- Mencetak PID-nya sendiri (`$$`) saat mulai berjalan ke file log atau stdout.
- Memasang `trap` untuk `SIGTERM` dan `SIGINT` yang mencetak pesan cleanup (misal: `"[<NAME>] SIGTERM diterima, menyimpan state & keluar dengan aman..."`) lalu melakukan `exit 0`.
- Menjalankan loop ringan (misalnya menghitung iterasi dan `sleep 1` tiap langkah) hingga dihentikan.

**Langkah eksperimen (dokumentasikan command & output-nya di `answers.md`):**

1. Jalankan **dua** instance `cpu_worker.sh` di background:
   ```bash
   ./cpu_worker.sh alpha > alpha.log 2>&1 &
   PID_A=$!
   nice -n 15 ./cpu_worker.sh beta > beta.log 2>&1 &
   PID_B=$!
   ```
2. Inspeksi kedua process sekaligus menggunakan `ps`:
   ```bash
   ps -eo pid,ppid,ni,stat,pcpu,pmem,cmd -p "$PID_A,$PID_B"
   ```
   Catat perbedaan kolom `NI` dan arti setiap kolom.
3. Hentikan `alpha` dengan `kill -SIGTERM "$PID_A"`, dan hentikan `beta` dengan `kill -SIGKILL "$PID_B"`.
4. Periksa isi `alpha.log` dan `beta.log` serta `wait` / exit status-nya. Jelaskan mengapa pesan cleanup muncul pada `alpha.log` tetapi **tidak** pada `beta.log`.

## Task 3 — Resource Monitoring Script (`monitor.sh`)

Buat bash script `monitor.sh` yang merekam kondisi resource sistem secara berkala ke dalam file CSV.

**Spesifikasi:**

- Memiliki shebang `#!/bin/bash` dan `set -euo pipefail`.
- Penggunaan: `./monitor.sh <interval_detik> <jumlah_sampel> <output_csv>`
- Validasi input:
  - Jika argumen kurang dari 3 → tampilkan usage ke **stderr** dan `exit 1`.
  - Jika `<interval_detik>` atau `<jumlah_sampel>` bukan bilangan bulat positif (`> 0`) → tampilkan error ke **stderr** dan `exit 2`.
- Menulis header CSV (jika file baru dibuat atau ditimpa):
  ```text
  timestamp,load_1m,mem_used_mb,mem_avail_mb,disk_home_pct,top_proc_name,top_proc_mem
  ```
- Untuk setiap sampel (`1..N`):
  - `timestamp`: format ISO `YYYY-MM-DD HH:MM:SS` (`date '+%F %T'`).
  - `load_1m`: load average 1 menit terakhir (dari `/proc/loadavg` atau `uptime`).
  - `mem_used_mb` & `mem_avail_mb`: nilai `used` dan `available` dalam MB dari `free -m`.
  - `disk_home_pct`: persentase penggunaan disk pada `~` tanpa simbol `%` atau dengan `%` (konsisten), dari `df -h ~`.
  - `top_proc_name` & `top_proc_mem`: nama command (`comm`) dan `%MEM` dari process dengan konsumsi memory tertinggi (`ps -eo comm,%mem --sort=-%mem --no-headers | head -n 1`).
  - Tidur selama `<interval_detik>` antar sampel (tidak perlu sleep setelah sampel terakhir).

**Uji script:**

1. Jalankan: `./monitor.sh 2 5 monitor_sample.csv`
2. Tampilkan isi `monitor_sample.csv` dan jelaskan secara singkat kondisi sistem Anda selama sampling (apakah RAM cukup, load wajar, dan process apa yang paling banyak memakai memory) di `answers.md`.

## Task 4 — `tmux` & Persistent Background Job

Simulasikan menjalankan tugas jangka panjang melalui SSH menggunakan `tmux`:

1. Buat sesi `tmux` baru bernama `comics-job`:
   ```bash
   tmux new -s comics-job
   ```
2. Di dalam sesi tersebut, jalankan loop yang menulis *heartbeat* ke `/tmp/heartbeat.log` setiap 2 detik:
   ```bash
   i=1; while true; do echo "$(date '+%F %T') | heartbeat #$i" | tee -a /tmp/heartbeat.log; i=$((i+1)); sleep 2; done
   ```
3. **Detach** dari sesi (`Ctrl+b` lalu `d`) sehingga Anda kembali ke shell luar.
4. Dari shell luar, buktikan sesi dan process masih berjalan dengan menyimpan output ke `tmux_session.txt`:
   ```bash
   {
     echo "=== TMUX LS ==="; tmux ls
     echo "=== SLEEP/LOOP PROCESS ==="; pgrep -af "heartbeat" || ps aux | grep sleep
     sleep 5
     echo "=== HEARTBEAT TAIL ==="; tail -n 5 /tmp/heartbeat.log
   } > tmux_session.txt
   ```
5. Lakukan `tmux attach -t comics-job`, hentikan loop dengan `Ctrl+C`, lalu ketik `exit` untuk menutup sesi. Verifikasi `tmux ls` sudah kosong.
6. Di `answers.md`, jelaskan mengapa `tmux` jauh lebih aman daripada sekadar menambahkan `&` di akhir command saat terhubung melalui SSH.

## Task 5 — Disk Usage Audit & Self-Reflection

1. Jalankan audit disk pada home directory Anda:
   ```bash
   df -h ~
   du -sh ~/* ~/.[!.]* 2>/dev/null | sort -hr | head -n 5
   ```
   Catat output dan sebutkan 3 direktori/file terbesar di home directory Anda di `answers.md`.
2. **Studi kasus troubleshooting:** Misalkan `df -h` menunjukkan partisi `/var` penuh 100%, tetapi saat Anda menjalankan `du -sh /var/*`, total ukuran file yang terlihat hanya 40% dari kapasitas partisi. Jelaskan penyebab klasik di Linux untuk perbedaan antara `df` dan `du` ini (kaitkan dengan file yang sudah di-`rm` tetapi masih dibuka oleh suatu process) dan bagaimana command `lsof +L1` membantu menemukannya.
3. Jawab seluruh 5 pertanyaan **Self-Reflection** dari Lesson 04 di bagian akhir `answers.md`.

---

## Bonus (Opsional)

1. Modifikasi `monitor.sh` agar mencetak peringatan `[WARN] High memory/load!` ke `stderr` jika `mem_avail_mb` di bawah ambang tertentu (misal `< 512` MB) atau `load_1m` melebihi jumlah `nproc`.
2. Buka `tmux` dengan **2 pane** sekaligus (kiri menjalankan worker/loop, kanan menjalankan `htop` atau `watch -n 1 free -h`) dan lampirkan screenshot-nya ke folder `assignment-04/`.

## Rubrik Penilaian

| Komponen | Bobot |
| -------- | ----- |
| Task 1 — Conceptual questions | 15% |
| Task 2 — Process inspection & signal lab (`cpu_worker.sh`) | 20% |
| Task 3 — Resource monitoring script (`monitor.sh` + CSV) | 30% |
| Task 4 — `tmux` & persistent background job | 20% |
| Task 5 — Disk usage audit & self-reflection | 15% |
| Bonus | +10% |

**Kriteria script yang baik:** shebang jelas, `set -euo pipefail`, validasi input tepat, penanganan CSV rapi (tanpa spasi berlebih), komentar singkat, dan variable diberi quote.
