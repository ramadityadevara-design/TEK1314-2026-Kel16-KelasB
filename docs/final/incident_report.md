# Incident Report Final — Kelompok 16
## Simulated SOC Engagement: Mengamankan Infrastruktur Backend Sistem IoT "Bilicheck"
**Mata Kuliah:** TEK1314 — Keamanan Siber (D4 Teknologi Rekayasa Komputer, Sekolah Vokasi IPB)
**Kelompok:** 16 | **Subnet:** 192.168.16.0/24 | **Tanggal laporan:** 28 November 2026

---

## 1. Ringkasan Eksekutif

Kelompok 16 bertindak sebagai tim SOC yang bertanggung jawab mengamankan infrastruktur backend replika dari sistem IoT "Bilicheck" (aplikasi pemantauan jaundice bayi berbasis sensor). Infrastruktur yang dilindungi terdiri atas tiga node: Target Node (`SRV-WEB-KEL16B`, 192.168.16.5 — server Ubuntu yang menjalankan aplikasi web Flask dan database MySQL), Attacker Node (`ATTACKER-KEL16B`, 192.168.16.100 — Kali Linux), dan Monitoring Node (Security Onion, 192.168.16.200).

Sepanjang Fase 2 dan 3, Red Team mensimulasikan tiga skenario serangan dari kategori berbeda: (1) *reconnaissance* menggunakan Nmap, (2) SQL Injection pada form login, dan (3) *brute-force* kredensial SSH menggunakan Hydra. Seluruh skenario diuji mengikuti siklus Purple Team Loop (Serang → Deteksi → Analisis → Respons → Verifikasi).

**Hasil akhir:** dua dari tiga skenario (SQL Injection dan reconnaissance *information disclosure*) berhasil dieksploitasi pada percobaan awal namun berhasil dimitigasi dan diverifikasi tertutup. Skenario brute-force SSH gagal total sejak awal karena kontrol hardening preventif (key-based authentication) sudah diterapkan sebelum simulasi berjalan. Tidak ditemukan insiden yang menyebabkan gangguan layanan permanen atau kebocoran data produksi, karena seluruh pengujian dilakukan terhadap replika dengan data dummy/sintetis.

---

## 2. Deklarasi Tech Stack & Arsitektur

### Topologi
Tiga entitas utama sesuai desain Minggu ke-4 (`docs/design/topology.png`, `docs/design/ip_plan.md`), dipertahankan hingga Fase 3:

| Hostname | IP Address | Peran | OS |
|---|---|---|---|
| ATTACKER-KEL16B | 192.168.16.100 | Attacker Node | Kali Linux |
| SRV-WEB-KEL16B | 192.168.16.5 | Target Node (replika backend) | Ubuntu Server 24.04.5 LTS |
| Security Onion | 192.168.16.200 | Monitoring Node | Security Onion (sensor `seconion-eth1`) |

### Deklarasi Tech Stack (asli → replika), sesuai Bagian III Panduan Minggu ke-9

| Komponen | Proyek IoT Asli (Bilicheck) | Direplikasi sebagai (Target Node) |
|---|---|---|
| Sistem Operasi backend | Linux (server produksi) | Ubuntu Server 24.04.5 LTS |
| Database/penyimpanan data | MySQL | MySQL (database `iot_replica_db`, tabel `users`, `sensor_logs`) |
| Protokol komunikasi sensor | HTTP REST (endpoint `/api/sensor`) | HTTP REST, Flask + Werkzeug (port 5000) |
| Dashboard/monitoring | Web dashboard (Bilicheck) | Flask web app ("Bilicheck" replica), halaman login & dashboard |

Seluruh data yang dipakai pada simulasi adalah data dummy/sintetis (akun `hacker` yang dibuat Red Team, data sensor uji), bukan data operasional Mitra. Rekomendasi hardening pada laporan ini dapat diteruskan ke sistem IoT asli di luar lingkup penilaian PBL, atas inisiatif kelompok bersama pembimbing proyek.

---

## 3. Preparation

Sebelum simulasi insiden Fase 2–3 dimulai, Blue Team telah menerapkan **12 kontrol hardening** pada Target Node, tersebar pada tiga kategori sesuai standar minimum Bagian VIII Panduan Minggu ke-9 (rujukan lengkap: `docs/blueteam/hardening_checklist.md`):

**A. Access & Authentication (4 kontrol)**
1. Nonaktifkan login root langsung (`PermitRootLogin no`, `AllowUsers kelompok16-user`).
2. SSH key-based authentication (`PasswordAuthentication no`, kunci Ed25519).
3. Port SSH dipertahankan di 22 sebagai keputusan desain — konsisten dengan skema IP Minggu ke-4 dan skenario pengujian Red Team, dengan kontrol substitusi (key-based auth, rate-limit, `ufw limit`) yang lebih efektif daripada sekadar mengganti nomor port.
4. Rate-limit percobaan login (`MaxAuthTries 3`, `MaxStartups`, `ufw limit`, fail2ban jail `sshd` dengan `maxretry=3`, `bantime=10m`).

**B. Service & Attack Surface (4 kontrol)**
1. Nonaktifkan service tidak dipakai (`ModemManager`, `multipathd`, `open-iscsi`, `udisks2`) dan isolasi MySQL ke `127.0.0.1`.
2. Firewall UFW *default deny*, whitelist hanya port 22 (dibatasi subnet) dan 5000; hasil scan Nmap menunjukkan port terbuka berkurang dari 4 menjadi 2.
3. Update & patch OS (20 paket diperbarui, `unattended-upgrades` aktif).
4. Hapus akun/kredensial default (audit `mysql.user`, akun `root` OS dikunci).

**C. Data & Application (4 kontrol)**
1. Kredensial tidak *hardcoded* (dipindah ke `.env`, permission `600`).
2. Validasi input pada endpoint `POST /api/sensor` (skema JSON, format `device_id`, rentang nilai).
3. *Least-privilege* pada user database (`flaskapp@localhost`, tanpa privilege administratif).
4. Logging aktivitas mencurigakan (`logs/security.log` di level aplikasi; Security Onion di level jaringan).

**Keterbatasan yang sudah teridentifikasi sejak tahap Preparation** (dan menjadi dasar skenario serangan Fase 2–3): endpoint form login (`POST /`) belum menerapkan parameterized query saat baseline disusun — celah ini secara sengaja dipertahankan sebagai target Skenario 2 (lihat Bagian 4 dan 5).

Infrastruktur monitoring (Security Onion, sensor `seconion-eth1`) telah diverifikasi aktif sejak Minggu ke-9 (dokumentasi setup detail sempat ada namun tidak lagi tersedia di repository). Pada Fase 3, seluruh node (Kali, Ubuntu, Security Onion) disinkronkan ke zona waktu Asia/Jakarta (WIB); tampilan Sguil tetap menggunakan GMT (perilaku bawaan tool), sehingga seluruh waktu kejadian pada laporan ini dikonversi dengan rumus **WIB = GMT + 7 jam**.

---

## 4. Detection & Analysis

### 4.1 Skenario 1 — Reconnaissance (Nmap Scan)
**Kategori insiden:** Information Disclosure (pra-eksploitasi). **Dampak fungsional:** tidak ada (tidak mengganggu layanan). **Dampak informasi:** rendah-sedang (kebocoran versi perangkat lunak).

Red Team menjalankan `nmap -sS -sV -O 192.168.16.5` (28 Nov 2026, 13:26 WIB). Hasil: 998 port *filtered* oleh UFW; dua port terbuka — 22/tcp (OpenSSH 9.6p1) dan 5000/tcp (Werkzeug httpd 3.1.9, Python 3.12.3, dikonfirmasi lewat header HTTP `Server`). **Metode deteksi:** Security Onion/Sguil mencatat rangkaian alert `ET SCAN` (NMAP OS Detection, Potential SSH Scan, Suspicious inbound ke beberapa port umum database) pada 06:26 GMT (13:26 WIB), bersamaan dengan waktu eksekusi serangan.

**Analisis akar masalah:** firewall dan IDS sudah berfungsi (scan terdeteksi, sebagian besar port tertutup), namun service pada port 5000 membocorkan versi perangkat lunak secara eksplisit lewat header `Server`, informasi yang dapat dipakai penyerang untuk mencari CVE yang relevan pada tahap eksploitasi selanjutnya.

### 4.2 Skenario 2 — Web/API (SQL Injection pada Login)
**Kategori insiden:** Unauthorized Access (bypass autentikasi). **Dampak fungsional:** tinggi (akses tanpa otorisasi ke fungsi admin). **Dampak informasi:** tinggi (potensi akses ke seluruh data pada tabel yang dapat dijangkau UNION).

Red Team mengeksploitasi kueri `SELECT * FROM users WHERE username = '{u}'` yang membangun SQL dari input mentah. Karena verifikasi password dilakukan terpisah lewat `bcrypt.checkpw()`, Red Team menggunakan teknik **UNION-based SQL Injection**: payload pada field Username menyisipkan baris hasil query palsu berikut hash bcrypt yang plaintext-nya ( `hacked123`) diketahui penyerang, sehingga pengecekan bcrypt ikut lolos. Serangan berhasil (28 Nov 2026, 17:43:51 WIB): login diterima sebagai pengguna palsu "hacker" dengan role `admin`, tanpa kredensial yang sah.

**Metode deteksi:** bukan dari Security Onion/Sguil, melainkan dari **log aplikasi** (`logs/security.log`), yang memiliki validasi pola `SQLI_REGEX` dan mencatat `ALERT [SQLi-Pattern]` tepat sebelum `Auth-Success` tercatat. Payload dikirim dalam body HTTP POST sehingga tidak tertangkap oleh signature jaringan Suricata standar — ini menjadi catatan metodologis penting: cakupan deteksi jaringan (Security Onion) perlu dilengkapi deteksi di level aplikasi untuk serangan pada lapisan ini.

**Analisis akar masalah:** input `username` digabungkan langsung ke string SQL (*string formatting*), bukan *parameterized query*. Kontrol deteksi pola sudah ada namun bersifat pasif (hanya logging, tidak menolak request), sehingga payload tetap diteruskan ke eksekusi database.

### 4.3 Skenario 3 — Exploitation/Akses (Brute Force SSH)
**Kategori insiden:** Attempted Access (upaya, tanpa keberhasilan). **Dampak fungsional:** tidak ada. **Dampak informasi:** tidak ada.

Red Team menjalankan Hydra (`hydra -l kelompok16-user -P passlist.txt ssh://192.168.16.5 -t 4 -V`, 28 Nov 2026, 18:20:15 WIB) dengan lima kandidat password umum. **Serangan gagal total sejak awal**: Hydra menghentikan proses sendiri dengan pesan `does not support password authentication (method reply 4)` — tidak satu password pun sempat diuji ke server.

**Metode deteksi:** `auth.log` mencatat percobaan koneksi yang diputus dengan tag `[preauth]` (sebelum tahap autentikasi), bukan `Failed password`. `fail2ban-client status sshd` tetap menunjukkan 0 percobaan gagal tercatat, karena mekanisme deteksi fail2ban bergantung pada baris log kegagalan password yang memang tidak pernah dihasilkan server.

**Analisis akar masalah / temuan:** kontrol preventif Kategori A (`PasswordAuthentication no`, key-based authentication) yang diterapkan sejak Fase 1 (baseline hardening Minggu ke-7–9) menutup total vektor serangan ini sebelum insiden sempat terjadi secara fungsional. Kontrol fail2ban yang sebelumnya terverifikasi berfungsi pada pengujian awal Minggu ke-9/11 tidak sempat teruji pada skenario Fase 3 ini, karena penolakan di level protokol SSH terjadi lebih dulu daripada mekanisme deteksi kegagalan password fail2ban. Ini menggambarkan prinsip *defense-in-depth*: lapisan pencegahan (prevention) yang efektif dapat membuat lapisan deteksi-respons (detection) di belakangnya tidak pernah teruji dalam praktik — bukan berarti lapisan tersebut tidak berfungsi.

---

## 5. Containment, Eradication & Recovery

| Skenario | Containment | Eradication | Recovery |
|---|---|---|---|
| 1. Reconnaissance | Tidak diperlukan containment aktif (scan tidak mengganggu layanan) | Penyembunyian versi: kelas `QuietHandler(WSGIRequestHandler)` dengan `version_string()` dikembalikan sebagai `"webserver"`, diterapkan pada `app.run(request_handler=QuietHandler)` di `app.py` (menggantikan percobaan awal `@app.after_request` yang gagal karena menghasilkan header `Server` ganda) | Service `iot-replica.service` di-restart tanpa downtime signifikan; endpoint tetap berfungsi normal setelah perubahan |
| 2. SQL Injection | Tidak ada sesi "hacker" yang bersifat permanen (data dummy, bukan transaksi nyata) | Kueri `f"...WHERE username = '{u}'"` diganti *parameterized query* `"...WHERE username = %s"` dengan `cur.execute(query, (u,))`, sehingga input diperlakukan sebagai data, bukan bagian perintah SQL | Service di-restart; fungsi login kembali normal untuk pengguna sah, payload SQLi tidak lagi diterima |
| 3. Brute Force SSH | Tidak diperlukan (serangan gagal sejak awal) | Tidak ada perubahan konfigurasi tambahan (*no-op mitigation* yang disengaja) — kontrol yang sudah ada (key-based auth) dinilai sudah memadai | Tidak relevan; tidak ada gangguan layanan |

Seluruh perubahan konfigurasi dicadangkan sebelum diterapkan (`app.py.bak-skenario1`, `app.py.bak-skenario2`) dan diverifikasi lewat `diff` sebagai bukti before/after, sesuai ketentuan Purple Team Loop Tahap 4.

---

## 6. Verifikasi

| Skenario | Serangan identik diulang | Hasil setelah mitigasi |
|---|---|---|
| 1. Reconnaissance | `nmap -sS -sV -O 192.168.16.5` (parameter sama) | Port 5000 tidak lagi menampilkan versi Werkzeug/Python (terbaca `upnp?`, tidak dikenali); port 22 tetap menampilkan versi OpenSSH (residual risk, lihat Bagian 7) |
| 2. SQL Injection | Payload dan password identik dengan Tahap 1 Skenario 2 | Konsisten gagal (`Auth-Failed`) pada dua kali percobaan ulang; `ALERT [SQLi-Pattern]` tetap tercatat (terdeteksi), namun kini diikuti kegagalan otentikasi, bukan keberhasilan |
| 3. Brute Force SSH | Hydra dijalankan ulang dengan parameter sama | Hasil identik: gagal total, `does not support password authentication` |

Dua dari tiga skenario (1 dan 2) menunjukkan siklus Purple Team Loop yang tertutup penuh: serangan yang semula berhasil pada Tahap 1 menjadi gagal/tidak lagi efektif pada Tahap 5 dengan payload identik. Skenario 3 tidak memerlukan verifikasi perubahan perilaku karena sudah gagal sejak awal.

---

## 7. Post-Incident Activity / Lessons Learned

**Yang dipelajari tim:**
- Validasi pola (regex) yang hanya bersifat *logging* tidak cukup untuk mencegah serangan; pencegahan sesungguhnya memerlukan kontrol struktural (parameterized query), bukan sekadar deteksi.
- Cakupan deteksi jaringan (Security Onion/Sguil) dan deteksi aplikasi (log aplikasi) saling melengkapi — Skenario 1 terdeteksi oleh Sguil, Skenario 2 hanya terdeteksi oleh log aplikasi. Mengandalkan satu lapisan saja menyisakan titik buta.
- Kontrol pencegahan yang kuat pada satu titik (SSH key-only auth) dapat membuat kontrol deteksi-respons di belakangnya (fail2ban) tidak pernah teruji secara praktis — bukan berarti tidak berguna, melainkan berfungsi sebagai lapisan cadangan.

**Kontrol yang masih perlu diperkuat (residual risk):**
1. Banner versi OpenSSH pada port 22 masih terlihat saat Nmap scan — dapat diperkecil dengan membatasi `Banner`/versi string di level konfigurasi SSH lanjutan atau pembatasan akses jaringan tambahan.
2. Reconnaissance secara umum (pemetaan port terbuka) hanya terdeteksi, belum diblokir/dilambatkan; dapat dipertimbangkan rate-limiting koneksi baru di level firewall (`ufw limit` pada lebih banyak port, atau `fail2ban` jail khusus untuk pola scan).
3. Validasi input pada endpoint login web belum mencakup *whitelist* karakter yang ketat (saat ini mengandalkan parameterized query saja); lapisan validasi tambahan dapat memperkuat pertahanan berlapis.
4. `SQLI_REGEX` sebaiknya ditingkatkan dari sekadar mencatat log menjadi menolak request secara aktif (defense-in-depth tambahan di atas parameterized query).

**Rekomendasi lanjutan untuk proyek IoT asli (di luar lingkup penilaian PBL ini):** seluruh kontrol hardening dan mitigasi pada laporan ini (parameterized query, penyembunyian versi service, key-based SSH auth, firewall whitelist) dapat dipertimbangkan untuk diterapkan pada infrastruktur backend produksi Bilicheck, atas inisiatif kelompok bersama pembimbing proyek IoT, di luar penilaian PBL ini.

---

## 8. Lampiran

Tautan ke seluruh berkas pendukung pada repository GitHub kelompok:
- `docs/design/topology.png`, `docs/design/ip_plan.md` — arsitektur & skema IP (Minggu ke-4)
- `docs/presentation-minggu9/tech_stack_declaration.md` — deklarasi tech stack (Minggu ke-9)
- `docs/blueteam/hardening_checklist.md` — checklist hardening lengkap kategori A/B/C beserta bukti before/after
- `docs/redteam/attack_plan.md` — rencana skenario serangan
- `docs/purple-team-log.md` — log lengkap 5 tahap Purple Team Loop untuk ketiga skenario (rujukan utama Bagian 4–6 laporan ini)
- `docs/final/video_demo.mp4` — video demo siklus Purple Team Loop
- `docs/presentation-final/slides.pdf` — slide presentasi final

---

*Disusun oleh Kelompok 16, TEK1314 — Keamanan Siber, D4 Teknologi Rekayasa Komputer, Sekolah Vokasi IPB.*
