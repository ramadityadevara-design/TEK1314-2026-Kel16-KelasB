# Purple Team Log — Kelompok 16

Sesuai Bagian X, Panduan PBL Pertemuan ke-9. Log 5 tahap (Serang → Deteksi → Analisis → Respons → Verifikasi) untuk setiap skenario di `docs/redteam/attack_plan.md`. Diisi bertahap mulai Minggu ke-10, dimutakhirkan hingga Minggu ke-11, dan disintesis ulang pada Fase 3 (Minggu ke-14/15) untuk Incident Report final.

## Catatan Waktu (berlaku untuk seluruh log)

- Seluruh node (Kali `ATTACKER-KEL16B` 192.168.16.100, Ubuntu `SRV-WEB-KEL16B` 192.168.16.5, Security Onion 192.168.16.200) menggunakan zona waktu **Asia/Jakarta (WIB, UTC+7)** dengan NTP aktif. Bukti: `docs/blueteam/evidence/` (screenshot `timedatectl` ketiga node).
- **Sguil menampilkan waktu event dalam GMT** (perilaku bawaan tool). Konversi: **WIB = GMT + 7 jam**. Contoh: 06:26 GMT di Sguil = 13:26 WIB di terminal Kali.
- Seluruh waktu pada log ini ditulis dalam WIB, dengan padanan GMT bila berasal dari Sguil.

---

## Skenario 1 — Reconnaissance (Nmap Scan)

**Tools:** Nmap 7.99 (`nmap -sS -sV -O`), curl. **Target:** Target Node replika `192.168.16.5` (port 22 SSH, port 5000 Flask). **Tanggal:** 28 November 2026.

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | Dari Kali (192.168.16.100) dijalankan `nmap -sS -sV -O 192.168.16.5` (13:26 WIB, durasi 17,14 detik). Hasil: 998 port *filtered*; **22/tcp open** OpenSSH 9.6p1 Ubuntu 3ubuntu13.20; **5000/tcp open** Werkzeug httpd 3.1.9 (Python 3.12.3). Pemeriksaan header `curl -i http://192.168.16.5:5000/health` (13:35 WIB) menampilkan `Server: Werkzeug/3.1.9 Python/3.12.3`. Serangan **berhasil** memperoleh daftar service dan versi. | Memantau Security Onion (sensor `seconion-eth1`) selama scan berjalan. | `docs/redteam/evidence/skenario1-nmap-before.png`, `docs/redteam/evidence/skenario1-curl-before.png` |
| 2. Deteksi | — | **Terdeteksi** di Sguil (06:26:42–06:26:52 GMT = 13:26 WIB): `ET SCAN Suspicious inbound` ke port 3306, 5432, 1433, 1521; `ET SCAN Potential VNC Scan` (port 5815); `ET SCAN Potential SSH Scan` (port 22); `ET SCAN NMAP OS Detection Probe`. Alert pada port yang berstatus *filtered* (mis. 3306) muncul karena Snort membaca paket probe yang masuk, bukan karena port tersebut terbuka. | `docs/blueteam/evidence/skenario1-sguil-before.png` |
| 3. Analisis | Teknik: SYN scan dengan deteksi versi dan OS untuk memetakan *attack surface* sebelum eksploitasi. Informasi yang diperoleh: port terbuka, versi OpenSSH, serta versi Werkzeug dan Python pada port 5000. | **Akar masalah:** (a) firewall (UFW) sudah membatasi port dengan baik (998 *filtered*) dan IDS sudah mendeteksi scan, tetapi (b) service pada port 5000 membocorkan versi lewat header `Server`, yang dapat dipakai penyerang untuk mencari CVE yang sesuai. Kontrol yang kurang: penyembunyian banner versi. Scan itu sendiri hanya terdeteksi, tidak diblokir. | Catatan analisis ini; dilampirkan pada Incident Report |
| 4. Respons (Mitigasi) | — | **Percobaan 1 (gagal):** menambahkan `@app.after_request` yang menetapkan `Server: webserver`. Hasil `curl`: header `Server` **ganda** (`Werkzeug/3.1.9 Python/3.12.3` dan `webserver`), karena server Werkzeug menambahkan header bawaannya di lapisan bawah. **Percobaan 2 (berhasil):** fungsi `after_request` dihapus dan diganti `class QuietHandler(WSGIRequestHandler)` dengan `version_string()` yang mengembalikan `"webserver"`, lalu `app.run(..., request_handler=QuietHandler)`. Berkas yang diubah: `~/iot-replica-app/app.py` (cadangan `app.py.bak-skenario1`), kemudian `sudo systemctl restart iot-replica`. Verifikasi cepat dengan `curl` (13:43 WIB): hanya satu header `Server: webserver`. | `docs/blueteam/evidence/skenario1-curl-percobaan1-header-ganda.png`, `docs/blueteam/evidence/skenario1-curl-after.png`. Diff gabungan Skenario 1+2 (diambil belakangan, setelah mitigasi Skenario 2 juga diterapkan di atas cadangan yang sama): `docs/blueteam/evidence/skenario1-dan-skenario2-diff-app-py-gabungan.png` |
| 5. Verifikasi | Perintah yang **sama persis** diulang: `nmap -sS -sV -O 192.168.16.5` (13:45 WIB, durasi 104,24 detik). Hasil: port 22 tetap **OpenSSH 9.6p1**; port 5000 kini terbaca `upnp?` (service tidak dikenali), **versi Werkzeug dan Python tidak lagi diperoleh**. Nmap tetap mencetak *fingerprint* mentah yang memuat `Server: webserver` dan isi halaman login (judul "Bilicheck - Sign In"), tetapi tanpa informasi versi. | Sguil menangkap alert **baru** pada port 5000 (06:45–06:46 GMT = 13:45–13:46 WIB): `ET SCAN MS Terminal Server` (3.1001), `ET POLICY RMI Request Outbound` (3.1002), `ET POLICY Outbound MSS...` (3.1003), `ET POLICY GIOP/IIOP Request` (3.1004). Kemungkinan alert ini dipicu probe `-sV` tambahan yang dikirim Nmap karena service tidak dikenali. | `docs/redteam/evidence/skenario1-nmap-after.png`, `docs/blueteam/evidence/skenario1-sguil-after.png` |

**Hasil Skenario 1: sebagian berhasil (celah *information disclosure* versi tertutup dan terverifikasi).**

- Celah yang ditargetkan mitigasi (kebocoran versi Werkzeug/Python pada port 5000) pada Tahap 1 berhasil dieksploitasi dan pada Tahap 5 **tidak lagi berhasil**.
- Keterbatasan (*residual risk*): (1) banner OpenSSH 9.6p1 pada port 22 masih terlihat; (2) reconnaissance secara umum tidak diblokir, hanya terdeteksi, dan penyerang tetap mengetahui port 22 dan 5000 terbuka; (3) *fingerprint* Nmap masih memuat isi halaman login.
- Catatan: pada Tahap 5 jumlah alert Sguil meningkat, dan durasi scan naik dari 17 detik menjadi 104 detik. Penyebab pastinya belum diverifikasi secara terpisah.
- Catatan Sguil: kolom CNT pada alert lama ikut bertambah karena Sguil menggabungkan event dengan signature dan IP yang sama. Pembeda scan pertama dan kedua adalah Alert ID dan waktu event.
- Catatan: scan pertama sempat dijalankan pukul 13:05 WIB sebelum zona waktu node disinkronkan. Scan diulang pukul 13:26 WIB agar seluruh bukti memakai waktu yang seragam.

---

## Skenario 2 — Web/API (SQL Injection pada Login)

**Tools:** Browser (Firefox di Kali), payload UNION-based SQLi manual. **Target:** Endpoint login `POST /` pada `http://192.168.16.5:5000` (aplikasi "Bilicheck"). **Tanggal:** 28 November 2026.

**Konteks aplikasi:** Tabel `users` (`id`, `username`, `password_hash`, `role`). Kueri rentan: `query = f"SELECT * FROM users WHERE username = '{u}'"` — input `username` digabung langsung ke string SQL. Password diverifikasi terpisah lewat `bcrypt.checkpw()` di Python (bukan di SQL), sehingga payload klasik `' OR '1'='1' --` tidak cukup; diperlukan teknik **UNION-based** yang menyisipkan baris palsu berikut hash bcrypt yang plaintext-nya diketahui penyerang. Aplikasi sudah memiliki deteksi pola `SQLI_REGEX = re.compile(r"('|--|;|\bOR\b|\bUNION\b|\bSELECT\b|\bDROP\b)")` yang mencatat `ALERT [SQLi-Pattern]` ke `security.log`, namun sifatnya hanya logging, tidak memblokir.

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | Hash bcrypt disiapkan dari plaintext `hacked123` (`$2b$12$/VYESbkgHUUABaDyXy5QZeoMZkguprZvvYdkSmkElFmLKAHJUwXRC`). Payload pada field **Username**: `' UNION SELECT 1,'hacker','$2b$12$/VYESbkgHUUABaDyXy5QZeoMZkguprZvvYdkSmkElFmLKAHJUwXRC','admin'-- -`, field Password: `hacked123` (28 Nov 2026, 17:43:51 WIB). Kueri tergabung menjadi `SELECT * FROM users WHERE username = '' UNION SELECT 1,'hacker','<hash>','admin'-- -'`, menyisipkan baris palsu `username='hacker', role='admin'` dengan hash yang diketahui plaintext-nya. `bcrypt.checkpw()` lolos karena hash cocok. **Serangan berhasil**: login tanpa akun terdaftar, masuk sebagai "hacker" dengan role admin (redirect ke `/dashboard`, tampil "Hello, hacker"). | Tidak ada pemblokiran real-time; aplikasi memproses payload sebagai query sah. | `docs/redteam/evidence/skenario2-dashboard-success.png`, `docs/redteam/evidence/skenario2-payload-form.png` |
| 2. Deteksi | — | **Terdeteksi melalui log aplikasi**, bukan Sguil/Security Onion. `security.log`: `17:43:51,811 [WARNING] ALERT [SQLi-Pattern] ip=192.168.16.100 endpoint=POST / username="' UNION SELECT 1,'hacker',...'admin'-- -"`, diikuti `17:43:52,552 [INFO] Auth-Success ip=192.168.16.100 user='hacker'`. Payload dikirim dalam body HTTP POST sehingga tidak tertangkap signature jaringan Suricata standar; deteksi mengandalkan validasi pola di level aplikasi (`SQLI_REGEX`). | `docs/blueteam/evidence/skenario2-security-log-before.png` |
| 3. Analisis | Teknik: SQL Injection UNION-based pada parameter `username`, menyisipkan baris hasil query palsu untuk melewati pengecekan `bcrypt.checkpw()`. Tujuan: bypass autentikasi tanpa kredensial valid, memperoleh akses dengan role `admin`. | **Akar masalah:** input `username` digabungkan langsung ke string SQL (*string formatting*, bukan parameterized query) sehingga payload SQL ikut dieksekusi oleh database. Kontrol deteksi (`SQLI_REGEX`) sudah ada, tetapi hanya mencatat log, tidak menolak request — payload tetap diteruskan ke `cur.execute()`. | Catatan analisis ini; dilampirkan pada Incident Report |
| 4. Respons (Mitigasi) | — | Kueri diganti menjadi **parameterized query**: `query = "SELECT * FROM users WHERE username = %s"` dan `cur.execute(query, (u,))`, menggantikan `f"...WHERE username = '{u}'"` dan `cur.execute(query)`. Berkas: `~/iot-replica-app/app.py` (cadangan `app.py.bak-skenario2`), lalu `sudo systemctl restart iot-replica`. Dengan placeholder `%s`, nilai `u` dikirim driver MySQL sebagai **data**, bukan bagian dari teks perintah SQL, sehingga payload UNION tidak lagi dieksekusi sebagai kueri tambahan. | `docs/blueteam/evidence/skenario2-diff-app-py.png` |
| 5. Verifikasi | Payload dan password **yang sama persis** dicoba ulang (28 Nov 2026, 18:12:03 dan 18:12:23 WIB). Hasil: halaman menampilkan **"Email atau password salah."** (login gagal), bukan masuk ke dashboard — konsisten pada dua kali percobaan ulang. | `security.log` mencatat `ALERT [SQLi-Pattern]` tetap muncul (deteksi pola tidak diubah), tetapi kini diikuti **`Auth-Failed`**, bukan `Auth-Success`. Deteksi dan pencegahan kini bekerja bersama: payload tetap terdeteksi dan sekaligus diblokir. | `docs/redteam/evidence/skenario2-login-failed-after.png`, `docs/blueteam/evidence/skenario2-security-log-after.png` |

**Hasil Skenario 2: berhasil dimitigasi dan terverifikasi (loop tertutup).**

- Serangan yang pada Tahap 1 berhasil membypass autentikasi, pada Tahap 5 dengan payload identik **konsisten gagal**.
- Deteksi untuk skenario ini bersumber dari log aplikasi (`security.log`), bukan Sguil — perlu dicantumkan di Incident Report sebagai catatan metodologi (cakupan deteksi jaringan vs aplikasi).
- Keterbatasan: `SQLI_REGEX` tetap bersifat pendeteksi, bukan pemblokir; pencegahan sesungguhnya berasal dari parameterized query. Validasi input tambahan (whitelist karakter pada `username`) belum diterapkan dan dapat menjadi rekomendasi lanjutan.

---

## Skenario 3 — Exploitation/Akses (Brute Force SSH)

**Tools:** Hydra v9.7. **Target:** SSH `kelompok16-user@192.168.16.5:22`. **Tanggal:** 28 November 2026.

**Konteks:** Sebelum eksekusi, verifikasi konfigurasi (`sudo sshd -T`) menunjukkan server sudah dikeraskan oleh Blue Team: `port 22`, `permitrootlogin no`, **`passwordauthentication no`** (`/etc/ssh/sshd_config.d/00-hardening-kel16.conf`). fail2ban aktif dengan satu jail (`sshd`), status awal 0 failed / 0 banned.

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | Dari Kali dijalankan `hydra -l kelompok16-user -P passlist.txt ssh://192.168.16.5 -t 4 -V` (28 Nov 2026, 18:20:15 WIB) dengan 5 kandidat password umum (`password`, `123456`, `admin`, `kelompok16`, `toor`). **Serangan gagal total**: Hydra berhenti dengan `[ERROR] target ssh://192.168.16.5:22/ does not support password authentication (method reply 4)` — tidak satu password pun sempat dicoba ke server. | Tidak ada kegagalan login yang tercatat untuk diblokir, karena metode password ditolak sebelum tahap autentikasi. | `docs/redteam/evidence/skenario3-hydra-output.png` |
| 2. Deteksi | — | `auth.log` mencatat: `Connection from 192.168.16.100 port 45896 on 192.168.16.5 port 22`, diikuti `Received disconnect ... Bye Bye [preauth]` dan `Disconnected from authenticating user kelompok16-user ... [preauth]`. Tag `[preauth]` menandakan koneksi diputus **sebelum** proses autentikasi selesai — tidak ada baris `Failed password` karena metode tersebut tidak pernah ditawarkan server. `fail2ban-client status sshd` tetap menunjukkan 0 currently/total failed. | `docs/blueteam/evidence/skenario3-auth-log.png` |
| 3. Analisis | Teknik: dictionary/brute-force attack terhadap kredensial SSH. | **Akar masalah / temuan:** kontrol hardening preventif Kategori A (`PasswordAuthentication no`, key-based auth only) menutup total vektor brute force **sebelum** insiden sempat terjadi secara fungsional — server menolak metode password di level protokol, bukan menolak password yang salah. Ini membuktikan efektivitas pertahanan berlapis: pencegahan (hardening) bekerja lebih dulu daripada deteksi/respons (fail2ban), sehingga fail2ban tidak sempat teruji pada skenario ini. | Catatan analisis ini; dilampirkan pada Incident Report |
| 4. Respons (Mitigasi) | — | Tidak diperlukan mitigasi tambahan untuk menutup celah SSH (sudah tercegah sejak awal oleh hardening yang ada). Sebagai langkah defense-in-depth, jail fail2ban `sshd` tetap dipertahankan aktif sebagai lapis kedua, untuk berjaga-jaga apabila `PasswordAuthentication` suatu saat diaktifkan kembali secara tidak sengaja (mis. saat maintenance). Tidak ada perubahan konfigurasi pada tahap ini — dicatat sebagai *no-op mitigation* yang disengaja. | `docs/blueteam/evidence/skenario3-fail2ban-status.png` |
| 5. Verifikasi | Hydra dijalankan ulang persis sama (28 Nov 2026, 18:59:39 WIB): `hydra -l kelompok16-user -P passlist.txt ssh://192.168.16.5 -t 4 -V`. Hasil identik: gagal total, `does not support password authentication (method reply 4)`, konsisten dengan Tahap 1. | Tidak ada perubahan perilaku server karena tidak ada mitigasi baru yang diterapkan (sesuai catatan Tahap 4). | `docs/redteam/evidence/skenario3-hydra-verifikasi.png` |

**Hasil Skenario 3: celah tidak pernah terbuka (pencegahan preventif efektif sejak Tahap 1).**

- Berbeda dengan Skenario 1 dan 2, pada skenario ini serangan sudah gagal sejak Tahap 1 karena kontrol hardening diterapkan **sebelum** simulasi dimulai (bukan sebagai respons terhadap insiden ini).
- Ditulis di Incident Report sebagai bukti bahwa Kategori A (Access & Authentication) sudah efektif sejak Fase 1 (baseline hardening Minggu ke-7/9), dan sebagai catatan metodologis mengapa Tahap 4 pada skenario ini bersifat *no-op* (bukan kelalaian Blue Team).

---

**Status infrastruktur monitoring (prasyarat Purple Team Loop):** Security Onion (sensor `seconion-eth1`) sudah terverifikasi aktif memantau trafik ke Target Node sejak Minggu ke-9 (detail setup pernah didokumentasikan terpisah, namun berkasnya tidak lagi tersedia di repository).
