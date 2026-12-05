---
doc_id: KB-03
judul: Panduan Tools Sistem dan Daftar Form Resmi
perusahaan: PT Astra Digital Nusantara
versi: 2.1
berlaku_sejak: 1 Januari 2026
pemilik_dokumen: IT & Security bersama People & Culture
klasifikasi: Internal Umum
kata_kunci: Slack, Jira, Confluence, HR Portal, AstraPeople, form cuti, form lembur, form reimbursement, form resign, form sertifikasi, link download, template
catatan: Seluruh tautan bersifat MOCK (fiktif) untuk keperluan pengembangan RAG.
---

# Panduan Tools Sistem dan Daftar Form Resmi
**PT Astra Digital Nusantara**

## Daftar Isi
1. Ikhtisar Ekosistem Tools
2. Akun, Login, dan Keamanan
3. Slack
4. Jira
5. Confluence
6. HR Portal (AstraPeople)
7. Daftar Form Resmi dan Link Download
8. Panduan Mengisi Setiap Form
9. Troubleshooting Umum

---

## 1. Ikhtisar Ekosistem Tools

| Tool | Fungsi Utama | URL (mock) | Pemilik |
|---|---|---|---|
| Slack | Komunikasi harian | https://astradigital.slack.com | IT |
| Jira | Manajemen tugas & proyek, tiket IT | https://astradigital.atlassian.net/jira | Delivery/PMO |
| Confluence | Dokumentasi & wiki | https://astradigital.atlassian.net/wiki | Delivery/PMO |
| HR Portal "AstraPeople" | Cuti, lembur, slip gaji, reimbursement, data pribadi | https://hr.astradigital.co.id | HR |
| AstraPresence | Absensi | https://presence.astradigital.co.id | HR |
| AstraDesk | Booking meja, ruang, catering | https://desk.astradigital.co.id | General Affairs |
| AstraVPN | Akses aman dari luar kantor | https://vpn.astradigital.co.id | IT & Security |
| Google Workspace | Email, Kalender, Drive, Meet | https://workspace.google.com (SSO) | IT |

**Prinsip:** *single source of truth*. Dokumen kerja di Confluence, tugas di Jira, komunikasi cepat di Slack, urusan kepegawaian di HR Portal.

---

## 2. Akun, Login, dan Keamanan

### 2.1 Single Sign-On (SSO)
Semua tool utama memakai SSO akun Google Workspace perusahaan (`nama@astradigital.co.id`). Aktifkan **MFA** (Google Authenticator atau security key) pada hari pertama.

### 2.2 Kebijakan Password
- Minimal 12 karakter, kombinasi huruf besar/kecil, angka, dan simbol.
- Diganti bila ada indikasi kebocoran; tidak wajib rotasi berkala bila MFA aktif.
- Dilarang menggunakan password yang sama dengan akun pribadi.
- Gunakan *password manager* perusahaan (lisensi disediakan IT).
- **Jangan pernah membagikan password melalui Slack, email, atau chat AI.**

### 2.3 Lupa Password / Akun Terkunci
1. Coba reset mandiri di halaman login Google.
2. Jika gagal, buat tiket di IT Helpdesk kategori "Account Access", atau hubungi ext. 1100.
3. IT akan memverifikasi identitas (lewat atasan atau video call) sebelum reset.

### 2.4 Akses Berdasarkan Peran
Akses diberikan menurut prinsip *least privilege*. Permintaan akses tambahan diajukan via tiket "Access Request" dan disetujui pemilik sistem dan Atasan.

---

## 3. Slack

### 3.1 Struktur Channel
| Pola Nama | Fungsi | Contoh |
|---|---|---|
| `#general` | Pengumuman umum & percakapan santai | |
| `#announcements` | Pengumuman resmi (hanya admin yang boleh posting) | |
| `#hr-info` | Info HR, kebijakan, tanya jawab | |
| `#it-helpdesk` | Bantuan IT non-urgent | |
| `#it-urgent` | Insiden kritis | |
| `#div-[nama]` | Channel divisi | `#div-engineering` |
| `#proj-[kode]` | Channel proyek | `#proj-nusa-bank` |
| `#social-[topik]` | Minat non-kerja | `#social-badminton` |
| `#help-[topik]` | Tanya jawab teknis | `#help-frontend` |

### 3.2 Etika dan Tata Cara Komunikasi
1. **Gunakan thread** untuk membalas agar channel tetap rapi.
2. Gunakan `@nama` untuk meminta perhatian spesifik; `@channel`/`@here` hanya untuk hal mendesak yang relevan bagi semua anggota.
3. **Respons ekspektasi:** pesan langsung dibalas dalam core hours (10.00-16.00) maksimal 2 jam; permintaan mendesak ditandai `[URGENT]`.
4. Hindari komunikasi kerja di luar jam kerja, kecuali insiden. Gunakan fitur *Schedule Send*.
5. Atur status: 🏠 WFH, 🏢 WFO, 🌴 Cuti, 🤒 Sakit, 🎧 Fokus.
6. **Jangan** membagikan data klien sensitif, password, atau data pribadi karyawan di Slack.
7. Keputusan penting dari diskusi Slack wajib diringkas ke Confluence atau tiket Jira.

### 3.3 Fitur yang Direkomendasikan
- `/remind` untuk pengingat, `/huddle` untuk diskusi suara cepat, *Workflow Builder* untuk formulir sederhana, dan integrasi Jira (`/jira`) serta Google Calendar.
- Retensi pesan: 2 tahun; pesan langsung (DM) tunduk pada kebijakan pengawasan yang sah bila terjadi investigasi.

### 3.4 Slack Connect
Dengan klien: hanya melalui channel bertajuk `#ext-[klien]` yang dibuat IT dan disetujui PM. Dilarang mengundang akun pribadi.

---

## 4. Jira

### 4.1 Proyek dan Kunci
| Kunci | Proyek | Jenis |
|---|---|---|
| ITH | IT Helpdesk | Jira Service Management |
| GA | General Affairs Request | Jira Service Management |
| HRS | HR Service Desk | Jira Service Management |
| PLAT | Platform Internal | Scrum |
| NUSA | Proyek klien contoh | Scrum/Kanban |

### 4.2 Hierarki Isu
`Epic > Story > Task > Sub-task`, dan `Bug` untuk cacat. Setiap Story wajib memiliki *acceptance criteria*.

### 4.3 Alur Status Standar (Scrum)
`Backlog > To Do > In Progress > In Review > In QA > Done`

### 4.4 Cara Membuat Tiket yang Baik
1. **Judul** ringkas dan spesifik (Contoh: "Login gagal pada Safari iOS 17").
2. **Deskripsi**: konteks, langkah reproduksi, hasil aktual vs harapan.
3. **Lampiran**: screenshot, log.
4. **Prioritas**: Highest/High/Medium/Low sesuai dampak.
5. **Assignee & Reporter** jelas; tambahkan *label* dan *component*.
6. Tautkan ke Epic dan isu terkait (*blocks/is blocked by*).

### 4.5 Aturan Kerja
- Satu orang satu *In Progress* utama (batasi WIP).
- Update status **sebelum** daily stand-up.
- *Definition of Done*: kode di-merge, review selesai, tes lulus, dokumentasi diperbarui.
- Pencatatan waktu (*worklog*) diisi harian untuk proyek berbasis time & material.

### 4.6 Membuat Tiket Layanan (IT/GA/HR)
1. Buka portal: https://astradigital.atlassian.net/servicedesk (mock).
2. Pilih layanan (IT Helpdesk / General Affairs / HR Service Desk).
3. Pilih jenis permintaan, isi formulir, lampirkan bukti.
4. Simpan nomor tiket (misalnya ITH-1024) dan pantau via email.

### 4.7 Filter dan Dashboard Berguna
- `assignee = currentUser() AND statusCategory != Done ORDER BY priority DESC`
- `project = NUSA AND sprint in openSprints()`
- `reporter = currentUser() AND created >= -30d`

---

## 5. Confluence

### 5.1 Struktur Space
| Space | Isi |
|---|---|
| People & Culture | Kebijakan, kalender libur, panduan onboarding |
| IT & Security | Panduan keamanan, standar perangkat |
| Learning & Development | Katalog pelatihan & sertifikasi |
| Engineering | Arsitektur, ADR, runbook |
| Delivery/PMO | Template proyek, risk register |
| Proyek-[kode] | Dokumentasi per proyek |

### 5.2 Standar Penulisan
1. Gunakan **template** yang tersedia (Meeting Notes, Decision Log, PRD, Runbook, Retrospective).
2. Judul mengikuti pola: `[Kategori] Judul - vX.Y`.
3. Cantumkan **pemilik dokumen** dan **tanggal review terakhir** di bagian atas.
4. Gunakan label (`kebijakan`, `onboarding`, `sop`) agar mudah dicari.
5. Dokumen kebijakan resmi dikelola HR dan bersifat *read-only* untuk umum.
6. Klasifikasi data wajib ditandai (Publik / Internal / Terbatas / Rahasia), lihat dokumen 04.

### 5.3 Izin
- Semua karyawan dapat *view* space umum.
- Space Terbatas (Finance, HR Confidential, Legal) hanya untuk pihak berwenang.
- Permintaan akses melalui tiket "Access Request".

### 5.4 Praktik Terbaik
- Satu halaman satu topik; hindari duplikasi, gunakan tautan.
- Arsipkan halaman usang, jangan dihapus bila mengandung keputusan historis.
- Rapat: notulen diposting maksimal 1 hari kerja setelah rapat.

---

## 6. HR Portal (AstraPeople)

### 6.1 Login Pertama
1. Buka https://hr.astradigital.co.id (mock).
2. Pilih "Login dengan Google" dan gunakan email perusahaan.
3. Lengkapi profil: alamat, kontak darurat, NPWP, rekening, status keluarga.
4. Periksa kebenaran data; koreksi ke HR bila keliru.

### 6.2 Menu Utama
| Menu | Fungsi |
|---|---|
| Beranda | Notifikasi & pengumuman |
| Profil Saya | Data pribadi & dokumen |
| Absensi | Rekap kehadiran & koreksi |
| Cuti & Izin | Saldo, pengajuan, riwayat |
| Lembur | Pengajuan SPL & konfirmasi realisasi |
| Reimbursement | Klaim biaya |
| Slip Gaji | Unduh slip (PDF, terenkripsi password) |
| Kinerja | Sasaran (OKR/KPI) & penilaian |
| Pengembangan | Sertifikasi & pelatihan |
| Pengajuan Lain | Resign, surat keterangan, perubahan data |
| Bantuan | FAQ & tiket HR |

### 6.3 Cara Mengajukan Cuti (Ringkas)
`Cuti & Izin > Ajukan Cuti > pilih jenis > tanggal > backup > lampiran > Kirim`

### 6.4 Cara Mengajukan Lembur
`Lembur > Ajukan SPL > isi tanggal, jam rencana, deskripsi tugas, kode proyek > pilih Atasan > Kirim`
Setelah lembur: `Lembur > Konfirmasi Realisasi` (batas tanggal 20).

### 6.5 Cara Mengajukan Reimbursement
`Reimbursement > Klaim Baru > kategori > tanggal transaksi > nominal > unggah bukti (foto/PDF jelas) > Kirim`

### 6.6 Slip Gaji
- Password PDF: 6 digit tanggal lahir (DDMMYY) kecuali diatur lain. Pengguna disarankan mengubahnya.
- Keberatan atas slip diajukan maksimal 5 hari kerja lewat tiket HRS.

### 6.7 Alur Persetujuan
| Pengajuan | Penyetuju 1 | Penyetuju 2 | Finalisasi |
|---|---|---|---|
| Cuti | Atasan Langsung | HR | HR |
| Lembur | Atasan Langsung | Head of Division (bila > 10 jam/bulan) | HR/Payroll |
| Reimbursement ≤ Rp1 juta | Atasan Langsung | Finance | Finance |
| Reimbursement > Rp1 juta | Atasan Langsung | Head of Division + Finance | Finance |
| Sertifikasi | Atasan Langsung | HR (L&D) + Finance | HR |
| Resign | Atasan Langsung | HR | HR |

### 6.8 Keamanan Data di HR Portal
Data pribadi Anda hanya dapat dilihat oleh Anda, HR yang berwenang, dan (secara terbatas) Atasan untuk keperluan operasional. Jangan membagikan tangkapan layar slip gaji.

---

## 7. Daftar Form Resmi dan Link Download

> Semua tautan berikut adalah **tautan mock**. Gunakan versi terbaru; form lama tidak diterima.

| No | Nama Form | Kode | Format | Link Download (mock) | Diserahkan ke |
|---|---|---|---|---|---|
| 1 | Form Pengajuan Cuti | FRM-HR-001 v2.3 | DOCX / PDF | https://hr.astradigital.co.id/forms/FRM-HR-001_Form_Cuti_v2.3.docx | Atasan & HR |
| 2 | Form Pengajuan Lembur (SPL) | FRM-HR-002 v2.1 | DOCX / XLSX | https://hr.astradigital.co.id/forms/FRM-HR-002_Form_Lembur_v2.1.docx | Atasan & HR |
| 3 | Form Reimbursement | FRM-FIN-001 v3.0 | XLSX / PDF | https://hr.astradigital.co.id/forms/FRM-FIN-001_Form_Reimbursement_v3.0.xlsx | Finance |
| 4 | Form Pengunduran Diri (Resign) | FRM-HR-003 v1.4 | DOCX / PDF | https://hr.astradigital.co.id/forms/FRM-HR-003_Form_Resign_v1.4.docx | Atasan & HR |
| 5 | Form Pengajuan Sertifikasi | FRM-LND-001 v1.2 | DOCX / PDF | https://hr.astradigital.co.id/forms/FRM-LND-001_Form_Sertifikasi_v1.2.docx | Atasan, HR (L&D), Finance |

### Form Pendukung
| Nama | Kode | Link Download (mock) |
|---|---|---|
| Form Koreksi Absensi | FRM-HR-004 | https://hr.astradigital.co.id/forms/FRM-HR-004_Koreksi_Absensi.pdf |
| Form Perubahan Data Pribadi | FRM-HR-005 | https://hr.astradigital.co.id/forms/FRM-HR-005_Perubahan_Data.docx |
| Form Clearance Karyawan Keluar | FRM-HR-006 | https://hr.astradigital.co.id/forms/FRM-HR-006_Clearance.docx |
| Form Perjanjian Ikatan Dinas | FRM-LGL-001 | https://hr.astradigital.co.id/forms/FRM-LGL-001_Ikatan_Dinas.docx (diterbitkan Legal) |
| Form Laporan Kehilangan/Kerusakan Aset | FRM-IT-001 | https://hr.astradigital.co.id/forms/FRM-IT-001_Laporan_Aset.pdf |
| Form Persetujuan Workation | FRM-HR-007 | https://hr.astradigital.co.id/forms/FRM-HR-007_Workation.docx |
| Onboarding Feedback Form | FRM-HR-008 | https://forms.astradigital.co.id/onboarding-feedback |
| Exit Interview Form | FRM-HR-009 | https://hr.astradigital.co.id/forms/FRM-HR-009_Exit_Interview.docx |

Pusat unduhan seluruh form: https://hr.astradigital.co.id/forms (mock). Jika tautan tidak dapat diakses, minta melalui Slack `#hr-info` atau email hr@astradigital.co.id.

---

## 8. Panduan Mengisi Setiap Form

### 8.1 Form Cuti (FRM-HR-001)
**Kolom wajib:** nama, NIK karyawan, divisi, jenis cuti, tanggal mulai-selesai, jumlah hari kerja, alamat/kontak selama cuti, nama backup, tanda tangan karyawan, atasan, HR.
**Lampiran:** surat dokter (cuti sakit), undangan/surat nikah, akta kelahiran (cuti melahirkan/ayah), surat kematian (cuti duka).
**Tenggat:** sesuai Bagian 5.2 dokumen 01. Utamakan pengajuan lewat HR Portal; form kertas/PDF digunakan bila portal tidak tersedia.

### 8.2 Form Lembur (FRM-HR-002)
**Kolom wajib:** tanggal, jam mulai-selesai rencana, alasan/tugas, kode proyek, persetujuan Atasan **sebelum** lembur, realisasi jam (diisi setelah lembur).
**Tips:** Lampirkan bukti kerja (link commit/tiket). Batas 4 jam/hari dan 18 jam/minggu. Konfirmasi realisasi maksimal tanggal 20.

### 8.3 Form Reimbursement (FRM-FIN-001)
**Kategori:** Medis (di luar AstraCare), Transport dinas, Akomodasi, Konsumsi rapat klien, Perlengkapan kerja WFH yang disetujui, Pelatihan/learning budget, Lain-lain.
**Syarat:**
1. Diajukan maksimal **30 hari kalender** sejak tanggal transaksi.
2. Bukti berupa struk/invoice asli atau digital yang jelas, memuat nama toko, tanggal, rincian, dan nominal.
3. Wajib mencantumkan **kode proyek/cost center**.
4. Tanpa bukti valid, klaim ditolak.
5. Pembayaran maksimal **7 hari kerja** setelah persetujuan lengkap, lewat transfer.
**Batas umum:** makan dinas Rp100.000 per orang per makan (luar kota), taksi/ojek daring sesuai realisasi wajar, hotel sesuai *travel policy* (Grade 1-4: maks. Rp1.000.000/malam; Grade 5+: Rp1.500.000/malam).

### 8.4 Form Resign (FRM-HR-003)
**Kolom wajib:** identitas, jabatan, tanggal pengajuan, tanggal efektif (minimal 30 hari), alasan singkat (opsional), rencana serah terima, kesediaan mengikuti exit interview, tanda tangan.
**Langkah:** kirim ke Atasan, unggah ke HR Portal, jadwalkan exit interview, selesaikan Form Clearance (FRM-HR-006). Lihat dokumen 02 Bagian 7 untuk hak-hak Anda.

### 8.5 Form Sertifikasi (FRM-LND-001)
**Kolom wajib:** nama sertifikasi, penyelenggara, jadwal ujian, biaya (ujian, pelatihan, materi), relevansi dengan peran, rencana kontribusi, kesediaan tanda tangan ikatan dinas (bila berlaku), rekomendasi Atasan.
**Lampiran:** brosur/penawaran resmi penyelenggara.
**Setelah lulus:** unggah sertifikat dan jadwalkan *knowledge sharing*.

---

## 9. Troubleshooting Umum

| Masalah | Solusi Cepat | Bila Belum Teratasi |
|---|---|---|
| Tidak bisa login SSO | Bersihkan cache, coba mode incognito, cek MFA | Tiket ITH kategori Account Access |
| VPN tidak tersambung | Pastikan koneksi internet, restart aplikasi, perbarui klien | Slack #it-helpdesk |
| Slack tidak menerima notifikasi | Cek pengaturan notifikasi & Do Not Disturb | IT Helpdesk |
| Tidak bisa melihat halaman Confluence | Kemungkinan izin terbatas; ajukan Access Request | Tiket Access Request |
| Tombol pengajuan cuti tidak aktif | Saldo mungkin 0 atau jenis cuti tidak eligible | Tiket HRS |
| Slip gaji tidak bisa dibuka | Gunakan password PDF standar (Bagian 6.6) | Tiket HRS |
| Saldo cuti tidak sesuai | Bandingkan riwayat di portal | Tiket HRS dengan tangkapan layar |
| Status reimbursement "Tertahan" | Cek komentar Finance (biasanya bukti kurang) | Email finance@astradigital.co.id |

**Kontak bantuan:** HR ext. 1200 | IT ext. 1100 | Finance ext. 1400 | GA ext. 1300.

**Riwayat revisi:** v2.0 (Feb 2025) migrasi ke HR Portal AstraPeople; v2.1 (Jan 2026) pembaruan kode form dan alur persetujuan.
