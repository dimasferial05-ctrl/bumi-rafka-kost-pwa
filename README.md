# Sistem Manajemen Operasional Bumi Rafka Kost (PWA)

![Status](https://img.shields.io/badge/Status-Tahap%20Proposal%20TA-blue)
![Next.js](https://img.shields.io/badge/Next.js-App%20Router-black)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-GiST%20%7C%20ACID-336791)
![Prisma](https://img.shields.io/badge/ORM-Prisma-2D3748)
![Testing](https://img.shields.io/badge/Testing-Vitest%20%7C%20Black--Box%20%7C%20UAT-6E9F18)

Repositori resmi pengembangan **Sistem Manajemen Operasional Bumi Rafka Kost** berbasis *Progressive Web App* (PWA) sebagai luaran Tugas Akhir Program Studi Sistem Informasi, Politeknik Negeri Subang.

Sistem ini dirancang untuk mengintegrasikan seluruh proses operasional kos dari hulu ke hilir—mulai dari katalog 11 unit kamar (2 tipe fasilitas) secara *real-time*, antrean *waitlist* FIFO, penjadwalan survei berkapasitas, penguncian kamar berbatas waktu (*auto-release DP lock*), pengelolaan masa sewa anti-bentrok, pembayaran ganda (daring & manual) beserta e-kuitansi ber-QR, hingga pelacakan tiket pemeliharaan, *maintenance ledger* per kamar, dan *checklist* serah terima kamar.

---

## Cakupan Fungsional (15 *Use Case*)

| Peran / Lapisan | Antarmuka | Cakupan Fungsional |
| :--- | :---: | :--- |
| **Calon Penyewa** | *Mobile-First* (PWA) | Registrasi & Autentikasi RBAC (`UC-01`), Katalog 11 Kamar *Real-Time* & Estimasi Jarak POI *Haversine* (`UC-02`), Pendaftaran Antrean *Waitlist* FIFO (`UC-03`), Pengajuan/Ubah/Batal Jadwal Survei Berkapasitas (`UC-04`), Pembayaran Uang Muka dengan *Countdown Auto-Release DP Lock* (`UC-05`). |
| **Penghuni Aktif** | *Mobile-First* (PWA) | Pemantauan Masa Sewa, Tagihan & Riwayat e-Kuitansi QR (`UC-06`), Pembayaran Tagihan Bulanan Daring/Manual (`UC-07`), Pelaporan Keluhan Fasilitas & Pelacakan 4 Status Tiket (`UC-08`). |
| **Pengelola Kos** | *Desktop* | Manajemen Profil Konfigurabel, 2 Tipe & 11 Kamar serta Data POI (`UC-09`), Manajemen Slot Survei, Seleksi (*Approved/Cut-off* + *DP Lock*) & *Waitlist* (`UC-10`), Manajemen Penghuni, Validasi Sewa, Verifikasi Manual & Kalkulasi *Refund* Bersyarat (`UC-11`), Penanganan Tiket, *Maintenance Ledger* per Kamar & *Checklist Check-In/Check-Out* (`UC-12`), *Dashboard* KPI & Laporan Operasional (`UC-13`). |
| **Layanan Sistem** | *Backend* / Otomasi | Verifikasi Pembayaran (*Webhook* Midtrans SHA-512 Idempoten & Manual) + Penerbitan e-Kuitansi PDF ber-QR (`UC-14`), Notifikasi Otomatis *Web Push* (*Push API*) & Surel Cadangan (*Resend*) (`UC-15`). |

---

## Arsitektur & Mekanisme Transaksi Kritis

1. **Pengendalian Kuota Survei & *Auto-Release DP Lock*:** Transaksi ACID dengan *row-level locking* (`SELECT ... FOR UPDATE` dan `FOR UPDATE SKIP LOCKED`) serta *partial unique index* pada `reservation_dp_locks` guna mencegah *double-lock* dan melepaskan otomatis kunci kamar kedaluwarsa sekaligus memicu notifikasi antrean *waitlist* FIFO.
2. **Validasi Anti-Bentrok Periode Sewa (*Dual-Layer*):** Pemeriksaan irisan rentang tanggal pada lapisan aplikasi yang diperkuat tipe data `daterange` batas setengah terbuka `[mulai, akhir)` dan *exclusion constraint* berbasis indeks GiST (`btree_gist`) pada PostgreSQL.
3. **Verifikasi *Webhook* Midtrans & Idempotensi:** Validasi *signature key* SHA-512 secara *constant-time*, pengecekan status final untuk mengabaikan *duplicate webhook*, serta penerbitan tepat satu e-kuitansi PDF ber-QR per transaksi lunas.
4. **Kalkulasi Jarak POI & *Refund* Bersyarat:** Perhitungan jarak lurus ke titik strategis sekitar Kecamatan Cibogo menggunakan formula *Haversine*, serta perhitungan prorata *refund* bersyarat berbasis parameter konfigurabel properti.

---

## *Tech Stack*

* **Frontend & PWA:** Next.js (*App Router*), React, TypeScript, Tailwind CSS, *Web App Manifest*, *Service Worker*
* **Backend & Basis Data:** Next.js Route Handlers / Server Actions, PostgreSQL (`btree_gist`), Prisma ORM
* **Pembayaran & Notifikasi:** Midtrans (*Snap* & HTTP Webhook), Web *Push API*, Resend REST API
* **Pengujian & *Deployment*:** Vitest (*automated unit & integration testing*), Vercel Cloud Infrastructure

---

## Peta Rencana Pengembangan (*Roadmap*)

- [x] Analisis kebutuhan operasional Bumi Rafka Kost (observasi, wawancara, survei kebutuhan awal)
- [x] Perancangan sistem (BPMN *As-Is/To-Be*, 15 *Use Case*, 15 *Activity Diagram*, *Class Diagram*, ERD 18 tabel, spesifikasi logika transaksi kritis)
- [x] Perancangan antarmuka *low-fidelity wireframe* (*Mobile* & *Desktop*)
- [ ] Inisialisasi proyek Next.js PWA, migrasi skema Prisma ORM & *exclusion constraint* GiST PostgreSQL
- [ ] Implementasi modul hulu & data master (`UC-01` s.d. `UC-04`, `UC-09`, `UC-10`)
- [ ] Implementasi modul inti transaksi, sewa, e-kuitansi QR & notifikasi (`UC-05` s.d. `UC-07`, `UC-11`, `UC-14`, `UC-15`)
- [ ] Implementasi modul hilir pemeliharaan, *maintenance ledger*, *checklist* & *dashboard* (`UC-08`, `UC-12`, `UC-13`)
- [ ] Pengujian berlapis (*Black-Box Testing*, *Automated White-Box Testing* berbasis Vitest, dan *User Acceptance Testing*/UAT)
- [ ] *Deployment* produksi & penyusunan Laporan Akhir Tugas Akhir

---

## Tautan Aset Perancangan

* **Purwarupa *Low-Fidelity Wireframe* (Figma):** `https://www.figma.com/design/j8rTNqO0Hg3rYv4Hoy3uPM/TA?node-id=0-1&t=62phqq1VxaYgYJwz-1 `
* **Arsip Diagram Perancangan (draw.io):** `https://drive.google.com/file/d/1CoEWj-t07USOyQSlgxTdlXkcYmoO4JfF/view?usp=sharing `

---

## Informasi Akademik

* **Penulis:** Dimas Ferial Hidayat (`10601011`)
* **Program Studi:** Sistem Informasi — Politeknik Negeri Subang
* **Dosen Pembimbing:** `Nurfitria Khoirunnisa, S.Tr.Kom., M.Kom. | Lani Nurlani, M.Kom.`
* **Objek Penelitian:** Bumi Rafka Kost, Kp. Sukamulya, Kec. Cibogo, Kabupaten Subang
