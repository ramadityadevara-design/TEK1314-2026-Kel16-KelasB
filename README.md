# TEK1314-2026-Kel16-KelasB
Kelompok 16 Siber Security TEK61-B

## Skenario Proyek

Proyek ini mensimulasikan skenario SOC (Security Operations Center) dalam mengamankan infrastruktur backend dari sistem IoT kelompok, dalam lingkungan lab yang terisolasi (subnet `192.168.16.0/24`). Sesuai ketentuan Minggu ke-9, Target Node **mengadopsi tech stack asli proyek IoT (Bilicheck)** untuk simulasi (bukan sistem produksi) — lihat `docs/presentation-minggu9/tech_stack_declaration.md` untuk pemetaan lengkap.

- **Red Team**: menjalankan reconnaissance dan simulasi eksploitasi terhadap Target Node menggunakan **Kali Linux** (`192.168.16.100`). Rencana skenario serangan ada di `docs/redteam/attack_plan.md`, eksekusi lengkap di `docs/purple-team-log.md`.
- **Blue Team**: menyiapkan **Target Node** berbasis **Ubuntu Server 24.04.5 LTS + Flask + MySQL 8.0.46** (`192.168.16.5`), serta mengonfigurasi **Security Onion** (`192.168.16.200`) sebagai Monitoring Node untuk mendeteksi dan menganalisis aktivitas serangan. Checklist hardening ada di `docs/blueteam/hardening_checklist.md`.
- **Lead**: mengoordinasikan desain topologi, deklarasi tech stack, dan memastikan seluruh dokumentasi tersimpan sesuai struktur folder di bawah.

## Ringkasan Akhir Proyek (Fase 1–3)

- **Fase 1 (Minggu 1–7):** topologi 3 node, deklarasi tech stack, hardening awal (12 kontrol, kategori Access & Authentication / Service & Attack Surface / Data & Application), baseline monitoring Security Onion.
- **Fase 2 (Minggu 9–11):** penyusunan Attack Plan (3 skenario: Reconnaissance/Nmap, SQL Injection, Brute Force SSH), mulai eksekusi Purple Team Loop.
- **Fase 3 (Minggu 12–15):** eksekusi penuh Purple Team Loop (Serang → Deteksi → Analisis → Respons → Verifikasi) untuk ketiga skenario, forensik & Incident Report final (NIST SP 800-61r2), video demo, dan presentasi akhir.

**Hasil akhir:** 2 dari 3 skenario (Reconnaissance information-disclosure dan SQL Injection) berhasil dieksploitasi pada percobaan awal, kemudian berhasil dimitigasi dan diverifikasi tertutup. Skenario Brute Force SSH gagal total sejak awal karena kontrol hardening preventif (SSH key-based authentication) sudah diterapkan sejak Fase 1. Detail lengkap ada di `docs/final/incident_report.pdf`.

## Struktur Dokumentasi

- `docs/design/` — topologi jaringan & IP plan (Minggu ke-4)
- `docs/presentation-minggu9/` — slide & deklarasi tech stack (Minggu ke-9)
- `docs/blueteam/` — hardening checklist (kategori A/B/C) beserta evidence before/after
- `docs/redteam/` — attack plan & evidence hasil eksekusi serangan
- `docs/purple-team-log.md` — log 5 tahap Purple Team Loop untuk ketiga skenario (Fase 2–3)
- `docs/final/incident_report.pdf` — Incident Report final (NIST SP 800-61r2, 8 bagian)
- `docs/final/video_demo.mp4` — video demo 1 siklus penuh Purple Team Loop (Skenario SQL Injection)
- `docs/presentation-final/slides.pdf` — slide presentasi final (Minggu ke-14/15)
- `LOGBOOK.md` — catatan progres mingguan

## Catatan Teknis

- Seluruh node (Kali, Ubuntu Server, Security Onion) disinkronkan ke zona waktu **Asia/Jakarta (WIB, UTC+7)**. Tampilan Sguil tetap GMT (perilaku bawaan tool) — konversi: **WIB = GMT + 7 jam**. Lihat evidence di `docs/blueteam/evidence/sinkronisasi-waktu/`.
- Seluruh pengujian dilakukan pada **replika** backend dengan **data dummy/sintetis**, bukan sistem produksi Mitra, sesuai Rules of Engagement proyek.
