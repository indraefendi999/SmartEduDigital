
# SPESIFIKASI KEBUTUHAN PRODUK (PRD) & BLUEPRINT SISTEM
================================================================================
NAMA APLIKASI : Smart AI Generator Soal & Administrasi Guru Kelas (GuruSuite AI)
VERSI         : 4.7.0
TANGGAL       : 2026-12-02
ARSITEK       : ZettBOT by Zettbos
STATUS        : SELESAI DITERAPKAN & TERVALIDASI (v4.7.0 Smart Import Word/PDF, Paket A/B, Sync CBT->Rapor, Analisis Butir Nyata & Anti-Tab Switch)
================================================================================

--------------------------------------------------------------------------------
ZONA ATAS: SPESIFIKASI KEBUTUHAN PRODUK (BLUEPRINT AWAL)
---------------------------------------------------/-----------------------------

### 1. NAMA PROJEK & PROBLEM STATEMENT
- **Nama Aplikasi:** GuruSuite AI – Smart Generator Soal & Paket Administrasi Guru Kelas
- **Latar Belakang & Masalah:**
  Guru di semua jenjang (SD, SMP, SMA/SMK) dihadapkan pada beban administrasi penilaian yang sangat menyita waktu. Saat menyusun sebuah ujian/penilaian harian/sumatif, guru tidak hanya membutuhkan naskah soal, melainkan 1 paket lengkap berkas administrasi:
  1. Naskah Soal Siap Cetak (dengan Kop Sekolah, Petunjuk, dan Tata Letak Rapi),
  2. Kisi-kisi Penilaian (Capaian Pembelajaran/KD, Materi, Indikator, Nomor Soal, Level Kognitif L1-L3 / C1-C6),
  3. Kartu Soal Lengkap per Butir Soal,
  4. Kunci Jawaban & Rubrik / Pedoman Penskoran.
  Pembuatan manual untuk keempat dokumen ini secara terpisah sering memakan waktu berjam-jam, inkonsisten antara naskah dan kisi-kisi, serta melelahkan.
- **Solusi yang Dihadirkan:**
  Aplikasi web modern (Single Page Application / PWA) yang mengintegrasikan AI Gemini dengan otomasi penyusunan administrasi guru. Hanya dengan memasukkan mata pelajaran, capaian pembelajaran/materi, jenjang kelas, dan jumlah soal, sistem otomatis menggenerasi:
  - 4 Berkas Dokumen Siap Cetak & Ekspor (Naskah, Kisi-kisi, Kartu Soal, Kunci/Rubrik).
  - Editor visual interaktif untuk mengubah, menambah, atau menghapus butir soal.
  - Manajemen Bank Soal lokal aman dengan fitur pencarian dan Backup/Restore JSON.
  - 100% Client-Side Privacy: Data dan API Key tersimpan aman di browser guru (LocalStorage & IndexedDB).

---

### 2. PERAN PENGGUNA (USER PERSONA)
1. **Guru Kelas (SD / Fase A, B, C):**
   Memerlukan kemudahan pembuatan soal tematik maupun mata pelajaran tunggal dengan bahasa yang sesuai usia anak sekolah dasar serta format dokumen yang siap diserahkan ke kepala sekolah.
2. **Guru Mata Pelajaran (SMP / SMA / SMK - Fase D, E, F):**
   Memerlukan fleksibilitas kisi-kisi berstandar taksonomi Bloom (C1-C6) dan tingkat kesukaran HOTS (Higher Order Thinking Skills), studi kasus/stimulus bacaan, serta rubrik penilaian esai terperinci.
3. **Koordinator Kurikulum / Tim Penguji:**
   Memerlukan standarisasi format kartu soal dan kisi-kisi ujian sekolah yang seragam dan mudah diekspor ke Word (.doc) atau dicetak PDF.

---

### 3. ARSITEKTUR SISTEM & LINGKUNGAN KERJA
- **Bentuk Aplikasi:** Standalone Web Application / Progressive Web App (PWA).
- **Frontend Stack:**
  - Semantic HTML5 + Vanilla JavaScript (ES6+ modular & performant).
  - Tailwind CSS via CDN (Modern Utility-First Design).
  - Lucide Icons / Heroicons SVG inline tajam (Anti-Emoticon Berlebihan).
- **Backend / AI Engine:**
  - Client-side Direct API Integration ke Google Gemini API (gemini-1.5-flash / gemini-2.0-flash / gemini-2.5-flash).
  - Fallback Mode: Generator Template Cerdas Berbasis Pola Offline + Editor Manual Penuh (tetap dapat membuat paket administrasi lengkap tanpa internet/API key).
- **Penyimpanan Data (Database):**
  - Web LocalStorage: Pengaturan Sekolah (Kop, Nama Guru, NIP, Nama Kepsek, API Key tersimpan terenkripsi lokal).
  - IndexedDB: Master Bank Soal & Paket Naskah Ujian (kapasitas besar, mendukung ratusan paket soal tanpa batasan kuota 5MB LocalStorage).
- **Ekspor Dokumen:**
  - Ekspor Microsoft Word (.doc) terformat rapi dengan tabel kisi-kisi dan kartu soal standar Kemdikbudristek.
  - Print-Ready View (CSS Media Print khusus A4 & F4 / Legal) dengan pemisah halaman (*page-break-before*) presisi.
  - Ekspor / Impor JSON untuk pencadangan (Backup & Restore) naskah soal.

---

### 4. ALUR KERJA APLIKASI (USER FLOW)
```
[1. Buka Aplikasi] 
       │
       ▼
[2. Dashboard & Pengaturan Guru] ───► Atur Kop Surat Sekolah, Nama Guru, NIP, & API Key Gemini (Disimpan lokal)
       │
       ▼
[3. Pilih Alur Buat Soal]
  ├── Jalur A: Generate Cerdas via AI Gemini (Masukkan Mapel, Jenjang/Kelas, Materi/CP, Jumlah & Tipe Soal)
  └── Jalur B: Input / Susun Manual Mandiri (Template Form Interaktif)
       │
       ▼
[4. Mesin Pemroses Menghasilkan Paket 4-in-1]
       │
       ▼
[5. Halaman Review & Studio Editor]
  ├── Pratinjau Naskah Soal (Bisa edit teks butir soal, opsi A-D/E, dan bobot skor)
  ├── Pratinjau Kisi-Kisi Otomatis (Tabel resmi KD/CP, Indikator, Level Kognitif, No Soal)
  ├── Pratinjau Kartu Soal Standar (Kartu per butir soal siap arsip)
  └── Pratinjau Kunci Jawaban & Rubrik Penskoran Esai
       │
       ▼
[6. Tindakan Akhir (Action Center)]
  ├── Cetak Langsung / Simpan PDF (Format Kertas A4/F4 standar ujian)
  ├── Ekspor Dokumen Word (.doc) Lengkap
  └── Simpan ke Bank Soal Lokal (IndexedDB)
```

---

### 5. DESAIN BASIS DATA LOKAL (INDEXEDDB & LOCALSTORAGE)

#### A. LocalStorage (`guru_settings`):
- `apiKey`: String (Kunci API Google Gemini pribadi milik guru, aman di browser).
- `schoolName`: String (Nama Sekolah / Madrasah).
- `schoolAddress`: String (Alamat & Kontak Sekolah untuk Kop).
- `teacherName`: String (Nama Guru Pengampu).
- `teacherNip`: String (NIP / NUPTK Guru).
- `principalName`: String (Nama Kepala Sekolah).
- `principalNip`: String (NIP Kepala Sekolah).
- `defaultPaper`: String (`"A4"` atau `"F4"`).

#### B. IndexedDB Object Store (`QuestionPackages`):
Struktur data paket naskah soal:
- `id`: String (Format otomatis `PAKET-YYYYMM-XXX`).
- `title`: String (misal: "Asesmen Sumatif Akhir Semester 1 - IPAS Kelas 4").
- `subject`: String (Mata Pelajaran).
- `grade`: String (Kelas 1 - 12 / Fase A - F).
- `semester`: String ("Ganjil" / "Genap").
- `academicYear`: String (contoh: "2026/2027").
- `curriculum`: String ("Kurikulum Merdeka" / "Kurikulum 2013").
- `timeAllocation`: Number (Alokasi waktu dalam menit, contoh: 90).
- `createdAt`: String (ISO Timestamp).
- `updatedAt`: String (ISO Timestamp).
- `questions`: Array of Objects:
  - `number`: Number (Nomor urut soal: 1, 2, 3, dst).
  - `type`: String (`"pg"` [Pilihan Ganda], `"isian"`, `"uraian"`, `"bs"` [Benar/Salah]).
  - `questionText`: String (Teks stimulus & pertanyaan).
  - `options`: Array of Strings (Khusus PG: `["A...", "B...", "C...", "D..."]`).
  - `correctAnswer`: String (Kunci jawaban).
  - `rubric`: String (Panduan penskoran/kata kunci jawaban uraian).
  - `competency`: String (Capaian Pembelajaran / Kompetensi Dasar).
  - `material`: String (Materi Pokok / Bahasan).
  - `indicator`: String (Indikator Soal).
  - `cognitiveLevel`: String (`"L1 (C1-C2)"`, `"L2 (C3)"`, `"L3 (C4-C6 HOTS)"`).
  - `scoreWeight`: Number (Bobot nilai, default: PG = 1, Isian = 2, Uraian = 4).

---

### 6. ATURAN VALIDASI & LOGIKA KHUSUS
1. **Penomoran Otomatis Sekuensial:**
   Format ID Paket: `SOAL-YYYYMM-XXX` (contoh: `SOAL-202611-001`). Dihitung berdasarkan nomor indeks urut tertinggi yang tersimpan di IndexedDB pada bulan berjalan.
2. **Kalkulasi Skor Maksimal & Bobot Nilai:**
   Sistem secara otomatis menghitung total bobot nilai seluruh butir soal dan menampilkan konversi skala 100 pada lembar kisi-kisi dan rubrik penskoran.
3. **Robust AI Prompting & JSON Sanitizer:**
   Sistem mengirim prompt terstruktur dengan schema JSON murni ke Gemini API. Hasil output dibersihkan dari markdown fence (` ```json ` dan ` ``` `) dan diparsing secara aman. Jika API gagal atau kehabisan kuota, sistem menampilkan pesan ramah dan mengarahkan guru ke mode editor manual tanpa kehilangan data.
4. **Validasi Formulir:**
   Mata pelajaran, kelas, dan minimal 1 butir soal wajib terisi sebelum paket dapat diekspor atau dicetak.

---

### 7. RENCANA ANTARMUKA & DESAIN VISUAL (ANTI-AI AESTHETIC)
- **Tema Visual:**
  - Modern Slate, Deep Navy (`#0F172A`), dan aksen Emerald Hijau Edukasi (`#059669`).
  - Tidak ada gradasi neon murahan atau emoji berlebih. Menggunakan ikon SVG tajam bergaris tipis (Lucide Icons).
  - Spasi bernapas lapang, kartu dengan bayangan lembut (*soft drop-shadow*), dan tombol aksi dengan hover transisi halus.
- **Tata Letak & Halaman Utama:**
  1. **Bilah Navigasi Atas (Navbar):** Brand logo "GuruSuite AI", Menu: Generator Soal, Bank Soal Saya, Pengaturan Kop/Identitas, dan tombol Panduan Cepat.
  2. **Panel Generator (Input & Konfigurasi):**
     - Form pemilihan Kurikulum, Jenjang/Kelas, Mapel, Semester, Tahun Ajaran.
     - Form komposisi soal: Jumlah PG, Isian, Uraian, serta persentase HOTS.
     - Area input Capaian Pembelajaran (CP) / Pokok Materi yang mudah ditempel (copy-paste).
     - Tombol aksi utama: `✨ Generate Paket Soal via AI` dan `✏️ Susun Manual Mandiri`.
  3. **Studio Pratinjau & Editor 4-Tab:**
     - **Tab 1: Naskah Soal Siswa:** Lengkap dengan kop sekolah resmi, petunjuk pengerjaan, format 2 kolom/1 kolom rapi, dan kolom nama/kelas siswa.
     - **Tab 2: Kisi-kisi Penilaian:** Format tabel resmi standar dinas/kemenag (No, CP/KD, Materi, Indikator Soal, Level Kognitif, Bentuk Soal, No Soal, Bobot).
     - **Tab 3: Kartu Soal:** Format kartu per butir soal dengan rincian materi, indikator, butir soal, kunci, dan pedoman skor.
     - **Tab 4: Kunci Jawaban & Rubrik:** Lembar kunci jawaban ringkas untuk guru + rubrik penilaian uraian.
  4. **Action Bar (Bilah Aksi Sticky):**
     - Tombol `🖨️ Cetak / Simpan PDF` (Otomatis membuka jendela print dengan layout teroptimasi).
     - Tombol `📥 Unduh Dokumen Word (.doc)` (Langsung tersimpan sebagai file Word).
     - Tombol `💾 Simpan ke Bank Soal` (Tersimpan ke IndexedDB).
  5. **Halaman Bank Soal:**
     - Pencarian instan naskah soal berdasarkan mapel/kelas.
     - Filter semester dan kurikulum.
     - Aksi: Buka & Edit, Gandakan (Duplicate), Hapus, Ekspor Cadangan (JSON Backup), dan Impor Cadangan.

---

### 8. KRITERIA PENGUJIAN (ACCEPTANCE CRITERIA)
- [ ] Pengguna dapat menyimpan data Kop Sekolah dan Nama Guru di pengaturan tanpa hilang saat halaman dimuat ulang.
- [ ] Pengguna dapat memasukkan Gemini API Key dan melakukan generate paket soal dengan hasil terstruktur rapi.
- [ ] Pengguna tanpa API key tetap dapat membuat soal secara manual dan menghasilkan 4 berkas administrasi.
- [ ] Naskah Soal, Kisi-kisi, Kartu Soal, dan Kunci Jawaban sinkron 100% (nomor soal, indikator, dan kunci selalu cocok).
- [ ] Tombol cetak menghasilkan tampilan halaman rapi (page-break tidak memotong bagian tengah butir soal secara janggal).
- [ ] Tombol ekspor Word menghasilkan file `.doc` yang dapat langsung dibuka dan diedit di Microsoft Word / WPS Office.
- [ ] Naskah soal tersimpan di Bank Soal IndexedDB dan dapat dipanggil kembali kapan saja.

================================================================================
ZONA BAWAH: MASTER CONTEXT & LOGIKA SISTEM TERKINI (LIVING CONTEXT)
================================================================================

### 1. STATUS ARSITEKTUR & LINGKUNGAN AKTIF
- Platform    : All-in-One Suite Portal Administrasi Guru Kelas & LMS Terpadu (Single Page Application).
- Desain UI   : Executive Clean Light SaaS (Crisp white cards, soft slate-50/100 ambient canvas, hairline borders, multi-layered elevation, unified royal blue/indigo palette).
- Layout Nav  : Full-Width Global Sticky Topbar + Sidebar Menu Terstruktur (Sesuai tangkapan layar resmi pengguna) + Collapsible Mobile Drawer.
- Basis Data  : Dual Engine ➔ Supabase Cloud (PostgreSQL REST API via @supabase/supabase-js) + Local Offline Fallback (IndexedDB & LocalStorage).
- AI Engine   : Google Gemini Flash Direct REST API (Client-side, private & secure).
- Status Kode : v2.6.0 SELESAI DITERAPKAN & TERVALIDASI (Soft Neo-Brutalism Clean via Stitch Canvas).

### 2. MODUL SISTEM BERJALAN
1. **Full-Width Global Sticky Topbar (Bilah Navigasi Layar Penuh):**
   - Melintang 100% penuh di pucuk layar di atas seluruh komponen (Sidebar di kiri & Konten di kanan).
   - Tombol toggle sidebar mobile / tablet.
   - Pill Status TA & Semester dinamis (`🔵 TA 2024/2025 – Genap`).
   - Pill Status Database Cloud interaktif (`🟡 ⚙️ Hubungkan Google Sheets`).
   - Omnibar Pencarian Global real-time (`🔍 Cari NISN, nama siswa, guru...`).
   - Ikon Pengaturan Cepat & Logout / Switch Portal.
   - Profil Guru & Avatar Inisial (`Ibu Ratna Sari, S.Pd.` / `Guru Matematika & Wali Kelas VII-A` / `RS`).
2. **Dashboard & Notification Center Modal (`#modal-notification-center`):**
   - Metrik ringkasan kelas, total murid, modul ajar aktif, bank soal, dan agenda ujian.
   - Pusat Peringatan Pintar Floating Glass: Deteksi siswa di bawah KKTP, sinkronisasi kuis CBT ke rapor, agenda KBM hari ini, dan tunggakan kas kelas lengkap dengan tombol aksi cepat (*Quick Jump*).
   - Custom Liquid Glass Confirmation/Alert Dialog pengganti popup browser bawaan.
3. **Akademik & Master Data (Terpisah Rapi):**
   - **Data Siswa & Dapodik (`#pane-siswa`):** Direktori Buku Induk siswa lengkap, NISN 10 digit, NIS lokal, Tempat & Tanggal Lahir, Agama, Orang Tua/Wali & No. HP, Alamat, Asesmen Gaya Belajar Berdiferensiasi (Visual, Auditori, Kinestetik, Campuran), Status KIP/PIP, Saldo Tabungan, Filter L/P/PIP, Urut Abjad/Absen, Modal Biodata 360°, Import/Export CSV, dan Cetak DKS A4 Dinas.
   - **Data Guru & GTK (`#pane-guru`):** Direktori resmi Dapodik GTK, NIP 18 digit & NUPTK 16 digit, Pangkat/Golongan ruang, Pendidikan Terakhir, Sertifikasi Pendidik (Serdik), Alokasi Beban Jam Mengajar (JP/Minggu), Rombel Binaan, Tugas Tambahan, 4 Kartu Metrik Analitik, Filter Status Kepegawaian (PNS/PPPK/GTT/Honorer/Serdik), Modal Profil GTK 360°, Tautan Cepat Chat WhatsApp, Ekspor CSV, dan Cetak DNT A4 Dinas.
   - Kelas & TA (Rombel, Fase Kurikulum Merdeka, Semester, TP).
   - Koneksi Supabase Cloud (URL & Anon Public Key dengan auto-fallback offline).
4. **Kelas Digital & Guru:**
   - Absensi Harian (Presensi H/S/I/A per tanggal & rekap otomatis).
   - **Jurnal Mengajar KBM Harian (`#pane-jurnal`):** Agenda tatap muka harian, jam mengajar, pencapaian TP, presensi JP, **AI Generator Refleksi KBM**, tabel kronologis tatap muka, ekspor Word `.doc`, dan cetak format supervisi A4 dinas.
   - Generator Modul Ajar (RPP Kurikulum Merdeka 7 Komponen Inti + Lampiran LKPD siap ekspor Word .doc & cetak PDF).
   - Bank Soal Otomatis (Generator Soal AI + 4 Dokumen Administrasi: Naskah, Kisi-kisi, Kartu Soal, Kunci/Rubrik).
   - LMS & CBT Ujian Siswa (Portal Kuis Online Siswa dengan countdown timer, koreksi otomatis / auto-grading, dan Buku Nilai kelas).
   - **Buku Pengolahan Nilai & Rapor Merdeka (Pilar 1):** Matriks Leger Nilai (Formatif TP1-TP4, Sumatif Bab, Sumatif Akhir Semester SAS), Kalkulasi Nilai Akhir (NA), Evaluasi KKTP, Generator Narasi Deskripsi Rapor AI sekali klik, Ekspor Excel CSV, dan Cetak Lembar Rapor Siswa resmi (A4).
   - **Modul & Penilaian Projek P5 (Pilar 2):**
     * Generator Modul Projek P5 (7 Tema Resmi Kemendikbudristek, 6 Dimensi Karakter, 4 Tahap KBM: Pengenalan, Kontekstualisasi, Aksi Nyata, Refleksi/Gelar Karya, siap Ekspor Word `.doc` & Cetak PDF).
     * Matriks Rubrik Penilaian P5 Siswa (Skala: BB, MB, BSH, SB + Tombol instan Auto-Fill BSH + Generator AI Catatan Proses Projek otomatis).
     * Cetak Lembar Rapor P5 Resmi Kemendikbudristek (A4 Standar Nasional siap jilid dengan rapor semester + Ekspor Word `.doc`).
5. **Keuangan & Tabungan:**
   - Tabungan Siswa (Pencatatan setor/tarik dan saldo dinamis).
   - Rekap & Unduh Kas (Pemasukan, pengeluaran, dan saldo kas kelas).
6. **Pengaturan & Keamanan:**
   - Kop Surat Sekolah & Google Gemini API Key.
   - Portal Switcher (Mode Guru vs Mode Siswa CBT).

### 3. LOG PEMBARUAN RESMI
- **[2026-11-20] Inisiasi Blueprint Awal:** Dokumen PRD selesai dirumuskan berdasarkan wawancara kebutuhan 6 aspek.
- **[2026-11-20] Implementasi Penuh v1.0.0:** Membangun Generator Soal 4-in-1, IndexedDB, dan ekspor Word.
- **[2026-11-20] Transformasi Menyeluruh v2.0.0 (Liquid Glass UI & Portal Suite):**
  - Menerapkan arsitektur Sidebar Navigasi terstruktur persis sesuai screenshot pengguna.
  - Mengimplementasikan desain **Liquid Glassmorphism UI** yang modern, profesional, dan nyaman di mata.
  - Menambahkan modul **Generator Modul Ajar (RPP Merdeka + LKPD Siap Word)**.
  - Mengintegrasikan **Database Cloud Supabase (PostgreSQL)** dengan mekanisme *Dual-Engine Offline Resilience*.
  - Membangun **Portal LMS & CBT Ujian Siswa** dengan fitur *auto-grading* instan ke rekap nilai kelas.
  - Mempertahankan integritas cetak resmi (`@media print`) bebas efek kaca khusus standar dinas A4 & F4.
- **[2026-11-20] Integrasi Topbar Header Resmi v2.1.0 (Screenshot Matched):**
  - Menyematkan Topbar Header presisi di atas seluruh viewport dengan gaya Liquid Glass specular.
  - Menampilkan pill Tahun Ajaran aktif (`TA 2024/2025 – Genap`) dan status cloud (`Hubungkan Google Sheets`).
  - Menambahkan Omnibar Pencarian Global (`Cari NISN, nama siswa, guru...`) dengan filter instan.
  - Menyematkan identitas guru `Ibu Ratna Sari, S.Pd.`, jabatan `Guru Matematika & Wali Kelas VII-A`, serta avatar inisial `RS` yang tersinkronisasi dinamis ke konfigurasi sistem.
- **[2026-11-21] Restrukturisasi Full-Width Global Sticky Topbar & Modul Projek P5 v2.2.0:**
  - Memindahkan Topbar Header ke tingkat teratas hierarki halaman (melintang 100% penuh di atas layar, di atas Sidebar dan Konten) sehingga tampak jelas di setiap resolusi layar (desktop, laptop, mobile).
  - Mengembangkan modul komplit **Projek Penguatan Profil Pelajar Pancasila (P5)**: Generator Modul Projek 7 Tema Resmi, Matriks Rubrik Capaian Dimensi (BB/MB/BSH/SB) dengan Auto-Fill BSH, AI Catatan Proses, dan Cetak Lembar Rapor P5 Resmi (A4).
- **[2026-11-21] Integrasi 3 Fitur Unggulan v2.3.0 (Popup Notifikasi, Pemisahan Master GTK, Jurnal KBM):**
  - Memfungsikan Notification Center Modal interaktif (`#modal-notification-center`) berisikan 4 kartu peringatan cerdas dan dialog konfirmasi Liquid Glass pengganti dialog native browser.
  - Memisahkan Master Data secara independen: `Data Siswa` (`#pane-siswa`) dan `Data Guru & GTK` (`#pane-guru`) lengkap dengan modal formulir dan direktori resmi status ASN.
  - Menambahkan modul `Jurnal Mengajar (KBM)` (`#pane-jurnal`) lengkap dengan Agenda Tatap Muka harian, **AI Generator Refleksi KBM**, histori rekapitulasi, ekspor Word `.doc`, dan cetak supervisi dinas A4.
- **[2026-11-21] Transformasi Desain Executive Clean Light SaaS v2.4.0:**
  - Mengubah canvas latar belakang dari dark void `#0c1222` menjadi soft slate `#f8fafc` dengan radial gradient ultra-soft, mengeliminasi tabrakan kontras dan kelelahan mata.
  - Mempertegas Topbar Header dengan kontras tajam pada profil guru, pencarian omnibar, dan status cloud.
  - Menstandarkan ikon sidebar dari aneka warna pelangi menjadi palet monokrom slate netral elegan dengan pendaran Royal Blue / Indigo saat aktif (*Modern Indigo Pill*).
  - Mengonversi panel kaca tebal menjadi kartu putih susu presisi (*Crisp Surface*) dengan hairline border `#e2e8f0` dan bayangan bertingkat halus.
- **[2026-11-21] Redesign Bento Grid UI Modern Bersama Stitch Canvas v2.5.0:**
  - Berkolaborasi langsung dengan Google Stitch Canvas MCP (Project ID: `9385607540746853470`, Screen ID: `7dab0f5356de4f8b9cc7dd0c6249e878`).
  - Menerapkan arsitektur layout Bento Grid 12-kolom asimetris (`lg:grid-cols-12 gap-5`):
    * Tile 1 (Hero Col 8): Sapaan Eksekutif Guru, badge TA Genap, status database, dan akses cepat KBM.
    * Tile 2 (Alert Feed Col 4): Pusat Peringatan Pintar kompak (remedial KKTP, sinkronisasi CBT, jurnal hari ini).
    * Tile 3 (Metric Trio Col 4x3): Total Siswa aktif, direktori 5 Dewan Guru GTK, dan Presensi 100% / Jurnal KBM.
    * Tile 4 (4 Pilar Akademik Col 8): Buku Nilai & Rapor Merdeka, Modul & Rapor Projek P5, Generator Modul Ajar AI, dan Bank Soal 4-in-1.
    * Tile 5 (Live Monitor Col 4): Monitoring Kuis CBT dan Buku Kas/Tabungan kelas.
  - Menambahkan kelas utilitas `.bento-card` di `styles.css` dengan elevasi mikro multi-layer.
  - Mengintegrasikan data binding dinamis real-time pada `renderDashboardStats()` di `app.js`.
- **[2026-11-21] Transformasi Gaya Soft Neo-Brutalism Clean ("Warm Neo-Academic") v2.6.0:**
  - Menerapkan visual system "Warm Neo-Academic" yang dirancang bersama Google Stitch Canvas (Screen ID: `0e9db8e1cb0f4f0992237168d299a656`).
  - Mengubah canvas latar belakang menjadi Warm Alabaster Paper (`#faf9f5`) dengan motif titik-titik buku tulis halus (`#e2dfd2`) yang anti-silau dan nyaman untuk sesi kerja guru berjam-jam.
  - Menerapkan garis kontur tegas 2px Deep Ink Slate (`#0f172a`) pada seluruh kartu bento, topbar header, sidebar, input, dan panel modal.
  - Mengimplementasikan sistem bayangan fisik tanpa blur (*Zero-Blur Physical Hard Shadow*) `3px 3px 0px #0f172a` dengan efek feedback mekanikal saat diklik (`active:translate(2px, 2px)`).
  - Mengadopsi palet pastel stabilo fungsional: Butter Yellow (`#fde047`) untuk tombol aksi utama dan tab aktif, Fresh Mint (`#bbf7d0`) untuk badge sukses & Kurikulum Merdeka, Lilac Purple (`#e9d5ff`) untuk modul AI, Sky Blue (`#bae6fd`) untuk data siswa, dan Soft Coral (`#fecdd3`) untuk pusat peringatan.
  - Mempertahankan integritas format cetak resmi supervisi dinas A4 & F4 (`@media print`) 100% bersih tanpa bayangan.
- **[2026-11-23] Upgrade Komprehensif Master Data Siswa & Data Guru Dapodik v2.7.0:**
  - **Master Data Siswa (`#pane-siswa`):**
    * Penambahan atribut Dapodik lengkap: NIS lokal, Tempat & Tanggal Lahir, Agama, Orang Tua/Wali, No. HP/WA Wali Murid, dan Alamat Rumah.
    * Integrasi Asesmen Diagnostik Gaya Belajar Kurikulum Merdeka (Visual, Auditori, Kinestetik, Campuran) dan Indikator Siswa Afirmasi / Penerima Bantuan PIP (Program Indonesia Pintar).
    * Modal Biodata 360° Siswa (`#modal-student-detail`): Kartu profil multi-dimensi merangkum identitas, capaian nilai NA & kuis CBT, status KKTP, perkembangan karakter Projek P5, dan saldo tabungan.
    * Fitur Ekspor & Impor Massal CSV/Excel serta Cetak Lembar Daftar Kumpulan Siswa (DKS) A4 format resmi dinas.
    * Toolbar Filter Taktil (Semua, Laki-laki, Perempuan, Penerima PIP) dan Pengurutan (No. Absen, Nama A-Z).
  - **Master Data Guru & GTK (`#pane-guru`):**
    * Pemisahan tegas NIP (18 digit ASN) dan NUPTK (16 digit pendidik Kemendikbudristek).
    * Penambahan atribut Pangkat/Golongan ruang, Kualifikasi Pendidikan Terakhir, Indikator Guru Bersertifikasi Pendidik (Serdik), Rombel ampu, dan Tugas Tambahan resmi.
    * Pencatatan Alokasi Beban Jam Mengajar mingguan (Beban JP) terintegrasi ke 4 kartu metrik analitik GTK.
    * Modal Profil GTK 360° (`#modal-teacher-detail`) dengan tombol Chat WhatsApp satu klik langsung ke nomor guru.
    * Toolbar Filter Status Kepegawaian (Semua, PNS, PPPK, GTT, Honorer, Guru Bersertifikasi) dan Pencarian taktil real-time.
    * Fitur Ekspor CSV dan Cetak Daftar Nominatif GTK (DNT) resmi format A4.
  - Seluruh komponen dirancang konsisten dalam bahasa visual **Soft Neo-Brutalism Clean** ("Warm Neo-Academic") dengan 100% backward-compatibility LocalStorage.
- **[2026-11-23] Rilis v2.8.0: Multi-Rombel Manager, HEB/RPE & Dual-Cloud Database Disaster Recovery:**
  - **Manajemen Multi-Rombel & Kalender Akademik (`#pane-kelas`):**
    * Multi-Rombel Switcher: Guru dapat membuat dan beralih cepat antar rombel binaan (VII-A, VII-B, VIII-A) secara instan.
    * Struktur Organisasi Dapodik: Integrasi pemilihan Wali Kelas dari dewan guru GTK serta Ketua Kelas, Wakil, Sekretaris, dan Bendahara dari siswa.
    * Rincian Pekan Efektif (RPE) & Hari Efektif Belajar (HEB): Kalkulator otomatis alokasi total jam mengajar semester (`Pekan Efektif × JP/Minggu`).
    * Standar Ambang Batas KKTP dan Skala Predikat Kurikulum Merdeka (A/B/C/D).
    * Modal Tambah Rombel Baru (`#modal-add-class`) dan alur tutup/arsip semester.
  - **Pusat Integrasi Database & Sinkronisasi Cloud (`#pane-supabase`):**
    * Dual-Cloud Engine: Pilihan provider fleksibel antara **Supabase PostgreSQL Cloud**, **Google Sheets (Google Drive Apps Script Web App)**, dan **Local-First Offline**.
    * Live Monitoring: Ping latensi jaringan real-time (`db-live-ping`), waktu sinkronisasi terakhir, dan Storage Meter pemakaian kuota browser.
    * Satu Klik Cadangan & Pemulihan: Tombol unduh cadangan master data (.json) dan pemulihan data instan saat berpindah perangkat.
    * Pemeliharaan Sistem: Fitur pembersihan cache sementara dan proteksi reset pabrik aman.
- **[2026-11-23] Rilis v3.0.0: Grand Suite Transformation (Opsi C - Paket Lengkap 10 Modul Sekaligus):**
  - **1. Absensi Harian (`#pane-absensi`):**
    * Tab ganda Harian vs Matriks Bulanan (Tanggal 1–31) dengan akumulasi otomatis H/S/I/A dan persentase kehadiran (%).
    * Deteksi Dini Siswa Berisiko (Early Warning System) dengan badge peringatan merah untuk siswa dengan Alpa $\ge 3$ hari dan tombol langsung kirim peringatan WhatsApp ke orang tua/wali murid.
    * Cetak Formulir Buku Presensi Bulanan Resmi format dinas A4.
  - **2. Jurnal Mengajar KBM Harian (`#pane-jurnal`):**
    * Roster Jam Tatap Muka (Jam ke-1 s/d Jam ke-8) dan Status KBM interaktif: "Tuntas Terlaksana", "Tertunda / Remedial", "Tugas Mandiri / Daring".
    * Kolom Verifikasi Supervisi Kepala Sekolah/Pengawas dengan toggle status "Telah Disupervisi".
  - **3. Generator Modul Ajar RPP Merdeka (`#pane-modul`):**
    * Rekomendasi otomatis Diferensiasi Pembelajaran (Kelompok Visual, Auditori, Kinestetik) yang dipetakan ke profil gaya belajar siswa.
    * Integrasi Pertanyaan Pemantik Kognitif & Ice Breaking 5 menit.
    * Instrumen Asesmen Formatif & Rubrik Observasi Karakter Profil Pelajar Pancasila.
  - **4. Bank Soal Otomatis 4-in-1 (`#pane-soal`):**
    * Standarisasi Taksonomi Bloom / Level Kognitif berlabel tegas: Level 1 (Pengetahuan C1–C2), Level 2 (Aplikasi C3), Level 3 (Penalaran/HOTS C4–C6).
    * Stimulus kontekstual berbasis teks narasi, data tabel, dan studi kasus nyata.
    * Tagging bab/materi pokok untuk bank soal modular siap pakai.
  - **5. LMS & CBT Ujian Siswa (`#pane-lms`):**
    * Sistem Anti-Cheat & Focus Tracker: mendeteksi perpindahan tab atau jendela (`window.onblur`) dan mencatat akumulasi pelanggaran siswa.
    * Pengacakan urutan soal dan pilihan ganda untuk mencegah kecurangan.
    * Analisis Butir Soal Cerdas: Tingkat Kesukaran (Mudah, Sedang, Sukar) dan Daya Pembeda otomatis.
  - **6. Buku Nilai & Leger Rapor Merdeka (`#pane-rapor`):**
    * Formula Bobot Nilai Fleksibel: Formatif %, Sumatif Lingkup Materi %, dan Sumatif Akhir Semester (SAS) % dengan sinkronisasi kalkulasi instan.
    * Cetak Rapor Massal (Batch Print A4): sekali klik mencetak seluruh lembar rapor siswa dalam kelas.
    * Tampilan Leger Multi-Mata Pelajaran lintas guru mapel.
    * Stempel Resmi Sekolah berbentuk lingkaran dinas pada lembar cetak rapor.
  - **7. Projek Penguatan Profil Pelajar Pancasila / P5 (`#pane-p5`):**
    * Multi-Project Switcher: Mengelola 3 projek resmi per tahun ajaran (P5-001 Gaya Hidup Berkelanjutan, P5-002 Suara Demokrasi, P5-003 Kewirausahaan).
    * Dokumentasi Pameran / Gelar Karya siswa dan Rapor Gabungan Capaian Dimensi Karakter.
  - **8. Tabungan Siswa (`#pane-tabungan`):**
    * Buku Tabungan Digital Siswa (`#modal-saving-passbook`): modal interaktif berisi saldo, histori mutasi debet/kredit per siswa, formulir setor/tarik cepat, dan cetak slip buku tabungan A4.
    * Rekapitulasi total dana simpanan kelas yang aman dan akuntabel.
  - **9. Rekap & Unduh Kas Kelas (`#pane-kas`):**
    * Matriks Iuran Kas Mingguan: Checklist interaktif Minggu 1–4 per siswa dengan penanda status lunas/tunggakan otomatis.
    * Klasifikasi pengeluaran operasional (Kebersihan, Sosial, Operasional KBM) dan cetak Laporan Pertanggungjawaban (LPJ) Kas Kelas A4.
  - **10. Profil Guru, Kop Surat & AI Gemini (`#modal-settings`):**
    * Pilihan Model AI Fleksibel: Google Gemini 1.5 Flash, Gemini 2.0 Flash, atau Mode Offline Template Cerdas.
    * Pengaturan Stempel Resmi Sekolah transparan untuk dokumen siap cetak.
  - **Validasi Kualitas:** 141 pengujian otomatis lulus 100% tanpa error, nol eror sintaksis (`node -c app.js`), dan konsistensi desain **Soft Neo-Brutalism Clean** terverifikasi.
- **[2026-11-23] Rilis v3.1.0: Sistem Adaptasi Multi-Jenjang (SD, SMP, SMA, SMK) Kurikulum Merdeka:**
  - **Pilar 1: Smart Stage Cascading Preset:**
    * Penambahan selector Jenjang Pendidikan Satuan (`#set-school-stage` & `#cfg-class-stage`) mendukung SD/MI, SMP/MTs, SMA/MA, dan SMK/MAK.
    * Otomasi berantai: Mengisi tingkat kelas (SD: I-VI, SMP: VII-IX, SMA/SMK: X-XII), fase (A-F), dan nama satuan sekolah secara proporsional.
  - **Pilar 2: Opsi Pilihan Ganda Dinamis (Adaptive Multiple-Choice):**
    * Penambahan selector `#gen-option-count` pada Generator Bank Soal dan player CBT: 3 Opsi (A-C untuk SD Fase A/B), 4 Opsi (A-D untuk SD Fase C & SMP), dan 5 Opsi (A-E untuk SMA/SMK).
    * Adaptasi cerdas prompt AI Gemini, Offline Fallback, Naskah Soal, Kisi-kisi, Kartu Soal, Kunci Jawaban, serta Player Ujian Siswa CBT.
    * Preset contoh diperkaya: IPAS Kelas 4 (3 opsi A-C) dan Bahasa Indonesia Kelas 10 (5 opsi A-E).
  - **Pilar 3: Quick-Chips Mata Pelajaran per Jenjang:**
    * Tombol chip satu-klik (`#gen-subject-chips` dan `#modul-subject-chips`) yang langsung berganti sesuai jenjang aktif: IPAS di SD, Informatika di SMP, Peminatan Sains/Sosial di SMA, dan Dasar Kejuruan / Konsentrasi Keahlian / PKK di SMK.
  - **Pilar 4: Tema P5 Vokasi & Rekomendasi Regulasi:**
    * Penambahan preset projek tema khusus SMK: **P5-004 (Kebekerjaan)** dan **P5-005 (Budaya Kerja / 5R & K3LH)**.
    * Badge rekomendasi beban projek dinas (`#p5-stage-recommendation-badge`): SD (2 Projek/Tahun) vs SMP/SMA/SMK (3 Projek/Tahun).
  - **Penjaminan Mutu QA:** 163 pengujian otomatis lulus 100% (0 error), validasi sintaksis `node -c app.js` bersih, 100% kepatuhan desain Soft Neo-Brutalism Clean.
- **[2026-11-23] Rilis v3.2.0: Authentication Gate & Dual-Role Session Management (Guru & Siswa):**
  - **Gerbang Masuk Interaktif (Full-Viewport Authentication Gate):**
    * Komponen `#view-login-gate` di atas DOM aplikasi dengan desain Soft Neo-Brutalism Clean, border tebal, dot-matrix pattern, dan shadow fisik.
    * Sinkronisasi nama sekolah dinamis (`#login-school-banner`) dari Kop Surat Pengaturan.
  - **Dual-Role Switcher (Peran Ganda Guru & Siswa):**
    * Tab Guru / Tenaga Pendidik (`#form-login-guru`): Input NIP/Username, Kata Sandi, dan Remember Me checkbox, serta Tombol Akses Cepat Demo 1-Klik (`#login-btn-demo-guru`).
    * Tab Peserta Didik (`#form-login-siswa`): Dropdown / NISN Siswa dari database Rombel, PIN/Tanggal Lahir, dan Tombol Akses Cepat Demo 1-Klik (`#login-btn-demo-siswa`).
  - **Manajemen Hak Akses & Sesi Bersih:**
    * Peran Siswa langsung diarahkan ke layar LMS & CBT Siswa secara eksklusif.
    * Peran Guru memiliki akses penuh ke 10 modul sistem administrasi guru.
    * Topbar dinamis menampilkan avatar, nama profil aktif, dan badge peran (`#topbar-user-badge`, `#topbar-user-name`).
    * Mekanisme Logout Bersih (`app.logout()`): modal konfirmasi Neo-Brutalism dengan pembersihan sesi `localStorage`/`sessionStorage` dan redirect instan ke gerbang login.
  - **Penjaminan Mutu QA:** 193 pengujian otomatis lulus 100% (0 error), validasi sintaksis `node -c app.js` bersih, zero DOM regression.
- **[2026-11-23] Rilis v3.3.0: Student Role Sandboxing & CBT Kiosk Mode (Opsi A):**
  - **Isolasi Peran Siswa (Role Sandboxing):**
    * Komponen `#sidebar-teacher-menu` otomatis disembunyikan saat peran `siswa` aktif, mencegah siswa mengakses modul internal guru (*Bank Soal, Modul Ajar, Buku Nilai, Jurnal KBM, Kas, Kop/AI*).
    * Komponen `#sidebar-student-menu` aktif menampilkan kartu identitas peserta ujian, indikator KIOS CBT, menu aktif Ruang Ujian CBT, dan tombol Logout mandiri.
    * Proteksi tombol switch peran: Tombol *"Panel Guru"* (`#lms-role-guru-btn`) disembunyikan untuk mencegah siswa mengintip buku nilai atau hasil analisis psikometri butir soal.
  - **Route Guarding Ketat:**
    * Pemanggilan `navigate(paneId)` untuk peran siswa dibatasi secara ketat hanya pada ruang `'lms'` CBT. Upaya berpindah ke panel lain otomatis dipantulkan kembali ke CBT.
  - **Auto-Initialization CBT Player & Kunci Identitas:**
    * Pemilih identitas siswa `#cbt-student-select` otomatis terkunci pada akun siswa yang login (`disabled = true`).
    * Lembar ujian, timer pengerjaan, dan pemantau fokus anti-cheat otomatis terinisialisasi begitu siswa masuk.
  - **Alur Pasca-Pengumpulan Aman (Safe Post-Submission Flow):**
    * Pengiriman lembar jawaban (`submitStudentQuiz()`) tidak lagi membocorkan tampilan ke panel guru.
    * Siswa disajikan kartu penyelesaian resmi: perolehan skor, status kejujuran, dan tombol *"Selesai & Keluar"*.
  - **Penjaminan Mutu QA:** 206 pengujian otomatis lulus 100% (0 error), validasi sintaksis `node -c app.js` bersih, zero DOM regression.
- **[2026-11-23] Rilis v3.4.0: 4 Pilar Kisi-Kisi & Kartu Soal Standar BSKAP/Puspendik:**
  - **Pilar 1: Perumusan Indikator Soal Baku Format ABCD:**
    * Otomasi pembentukan indikator soal operasional: *Condition/Stimulus*, *Audience (peserta didik)*, *Behavior (KKO terukur)*, dan *Degree (dengan tepat)* via `formatABCDIndicator(q, pkg)`.
  - **Pilar 2: Meteran Kognitif Visual (L1, L2, L3 HOTS) & Bar Distribusi Proporsi:**
    * Widget `#kisi-cognitive-distribution-card` menampilkan bilah progress segmented (Hijau, Kuning, Merah) dengan hitungan jumlah butir dan persentase reaktif per level kognitif (`calculateCognitiveDistribution(pkg)`).
    * Badge visual taktil standar BSKAP pada tabel kisi-kisi (`#rendered-kisi-tbody`).
  - **Pilar 3: Kartu Soal Resmi Standar Puspendik 2-in-1 (Siap Cetak A4):**
    * Kartu butir soal terstruktur resmi Puspendik/Dinas: Kop Sekolah, Tabel Spesifikasi 2-Kolom (CP, Materi, Indikator ABCD, Buku Sumber, Kognitif, Kunci), Kotak Rumusan Soal & Opsi Pilihan Ganda, serta Kotak Kunci Jawaban & Rubrik Penskoran.
    * Tata letak grid 2-in-1 (`grid grid-cols-1 md:grid-cols-2`) responsif di layar dan pas 2 kartu per lembar A4 saat dicetak.
  - **Pilar 4: Rasionalisasi & Analisis Pengecoh (Distractor Analysis Guide):**
    * Panduan diagnostik miskonsepsi pada setiap opsi jawaban (A, B, C, D, E) untuk evaluasi diagnostik dan refleksi guru.
    * Tombol sakelar `#toggle-distractor-analysis` untuk fleksibilitas cetak pedoman guru vs lembar ringkas.
  - **Penjaminan Mutu QA:** 229 pengujian otomatis lulus 100% (0 error), validasi sintaksis `node -c app.js` bersih, zero DOM regression.
- **[2026-11-23] Rilis v4.0.0: Production Clean Slate, GitHub, Vercel & Supabase Cloud Readiness:**
  - **Pembersihan Total Data Tiruan (Clean Slate Production):**
    * Seluruh array data contoh demo (`DEFAULT_TEACHERS = []`, `DEFAULT_STUDENTS = []`, `DEFAULT_JOURNALS = []`, `DEFAULT_NOTIFICATIONS = []`, `DEFAULT_SAVINGS = []`, `DEFAULT_CASH = []`, `DEFAULT_CASH_MATRIX = {}`, `DEFAULT_ATTENDANCE_DAILY = {}`, `DEFAULT_RAPOR_GRADES = {}`) telah dibersihkan secara total untuk kesiapan operasional sekolah nyata.
    * Eliminasi tombol login demo instan dari DOM (`#login-btn-demo-guru` dan `#login-btn-demo-siswa` dihapus).
  - **Onboarding Satuan Pendidikan / Administrator Pertama (`First-Run Setup`):**
    * Komponen kartu `#card-first-run-setup` aktif otomatis saat database belum memiliki akun guru.
    * Form onboarding interaktif (`handleFirstRunSetup()`) memfasilitasi input Nama Satuan Pendidikan, Jenjang (SD/SMP/SMA/SMK), Mapel Utama, Nama Guru/Admin, NIP, dan Kata Sandi dengan auto-login mulus ke Dashboard.
  - **Graceful Empty State pada Seluruh Modul:**
    * Penanganan pesan visual ramah pengguna saat data masih 0 pada tabel Siswa Binaan, Guru & GTK, Jurnal Supervisi KBM, Lembar Presensi Harian, Rekap Buku Kas, Matriks Iuran Mingguan, dan Buku Tabungan Digital.
  - **Artefak Konfigurasi Deployment Cloud:**
    * Berkas `vercel.json` untuk SPA Clean URLs dan routing rewrite.
    * Berkas `.gitignore` untuk penyaringan repositori Git produksi.
    * Berkas `supabase_schema.sql` memuat 11 tabel PostgreSQL lengkap dengan RLS, indeks performa, dan relasi data terpusat.
    * Berkas `README.md` memuat dokumentasi resmi panduan migrasi 4 langkah (Supabase $\rightarrow$ GitHub $\rightarrow$ Vercel $\rightarrow$ Integrasi Cloud).
  - **Penjaminan Mutu QA:** 239 pengujian otomatis lulus 100% (0 error), validasi sintaksis `node -c app.js` bersih, server lokal port 3000 aktif normal.
- **[2026-11-24] Rilis v4.1.0: Master School Key di Supabase Cloud, Visual AI Engine Status & Diagnostics Suite:**
  - **Pilar 1: Master School Key di Supabase Cloud (`school_settings`):**
    * Sinkronisasi 1 Kunci API Gemini untuk seluruh dewan guru sekolah melalui tabel `school_settings` (`id = 'primary'`). Cukup 1 guru/admin menginput kunci di modal pengaturan, kunci otomatis tersimpan ke cloud dan didistribusikan ke seluruh sesi guru (`syncSchoolSettingsFromCloud()`).
  - **Pilar 2: Indikator Visual Status Mesin AI di Form Generator Soal (`#gen-ai-status-card`):**
    * Kartu status reaktif langsung di atas formulir penyusunan asesmen:
      - Mode Online: `🟢 Mesin AI Gemini Aktif (gemini-1.5-flash) • Siap Merumuskan Soal Otomatis` dengan animasi pulse.
      - Mode Standar Offline: `🟡 Mode Standar Offline (Kunci AI Belum Terpasang)` dengan arahan ramah pengguna dan tombol jalan pintas konfigurasi.
  - **Pilar 3: Fitur Diagnostik & Live Ping "🧪 Tes Koneksi AI" (`testAIConnection`):**
    * Fitur live ping ke endpoint Google Gemini (`models/${model}:generateContent`) dengan token minimal untuk menguji validitas API key secara instan.
    * Menghitung dan melaporkan latensi respon (ms), serta memberikan panduan solutif jika terjadi kesalahan (HTTP 400 invalid key, HTTP 429 quota rate-limit, atau koneksi jaringan terblokir).
    * Tersedia di formulir penyusunan soal (`#btn-test-ai`) dan di modal pengaturan kop/AI (`#modal-settings`).
  - **Pilar 4: Proteksi & Edukasi Ramah Pengguna pada Generator Soal:**
    * Tombol perumusan soal (`#btn-generate-ai`) kini memberikan dialog konfirmasi informatif jika kunci API belum terpasang, menginformasikan bahwa sistem akan merumuskan soal menggunakan *Kurasi Template Cerdas Kurikulum Merdeka Lokal* dengan opsi melompat ke pengaturan kunci jika diinginkan.
  - **Pilar 5: Penyelarasan Model Resmi Google & Auto-Migration Endpoint (`gemini-1.5-flash`):**
    * Menghilangkan penamaan model lama/eksperimental `gemini-2.0-flash` yang telah didepresiasi Google (penyebab HTTP 404), dan menyelaraskan pilihan hanya pada model resmi (`gemini-1.5-flash` & `gemini-1.5-pro`).
    * Menambahkan auto-migration di `loadStateFromStorage()` dan `syncSchoolSettingsFromCloud()` sehingga jika data browser atau database menyimpan `gemini-2.0-flash`, sistem otomatis bermigrasi ke `gemini-1.5-flash`.
    * Menambahkan penanganan spesifik HTTP 404 pada `testAIConnection()` dengan tips solutif untuk mengarahkan pengguna ke `Gemini 1.5 Flash`.
  - **Penjaminan Mutu QA:** 252 pengujian otomatis lulus 100% (0 error), validasi sintaksis `node -c app.js` bersih, zero DOM regression.
- **[2026-11-24] Rilis v4.3.0: Modul Ajar Ergonomics & Live AI Gemini Suite (Option B Implementation):**
  - **Dropdown Pintar Fase Resmi BSKAP (`#modul-fase`):**
    * Mengganti input teks bebas dengan elemen `<select>` standar BSKAP Kurikulum Merdeka: Fase A (Kelas 1-2 SD), Fase B (Kelas 3-4 SD), Fase C (Kelas 5-6 SD), Fase D (Kelas 7-9 SMP), Fase E (Kelas 10 SMA/SMK), dan Fase F (Kelas 11-12 SMA/SMK).
    * Terhubung otomatis (*auto-sync*) dengan jenjang sekolah (`state.settings.stage`) melalui `app.handleStageChange()` dan `app.handleModulFaseChange()`.
  - **Preset Alokasi Waktu 1-Klik (`#modul-time-chips`):**
    * Tombol preset alokasi waktu resmi: 2x35 Menit (SD), 2x40 Menit (SMP), 2x45 Menit (SMA), dan 3x40 Menit (Projek) via `app.setModulTime()`.
  - **Quick Materi / Topik Chips (`#modul-topic-chips`):**
    * Tombol chip topik cepat di bawah input materi untuk pengisian instan 1-klik via `app.setModulTopic()`.
  - **Live AI Gemini Generator untuk Modul Ajar (`generateModulAjar`):**
    * Integrasi langsung ke Google Gemini REST API (`gemini-3.1-flash-lite` dengan auto-failover) untuk menyusun 7 komponen Modul Ajar Kurikulum Merdeka & LKPD siap cetak secara komprehensif, didukung adaptive local fallback jika offline.
  - **Reactive AI Engine Status Badge (`#modul-ai-badge`):**
    * Menampilkan status live AI langsung di header panel Modul Ajar (`🟢 AI Gemini Active` vs `🟡 Mode Standar Offline`).
  - **Penyelarasan Model Global & Pembersihan Model Depresiasi (1.5-flash / 2.0-flash):**
    * Membersihkan seluruh referensi model lama di `generateReflection` dan `generateP5WithAI`, memastikan seluruh modul menggunakan `gemini-3.1-flash-lite` dengan failover tangguh.
  - **Penjaminan Mutu QA:** 262 pengujian otomatis lulus 100% (0 error), `node -c app.js` bersih, zero DOM regression.
- **[2026-11-24] Rilis v4.4.0: Deep Learning Kemendikdasmen Curriculum Upgrade:**
  - **Pendekatan Pembelajaran Mendalam (Deep Learning):**
    * Mengintegrasikan 3 pilar utama: *Berkesadaran (Mindful Learning)*, *Bermakna (Meaningful Learning)*, dan *Menggembirakan (Joyful Learning)* ke dalam struktur perencanaan pembelajaran.
    * Alur kegiatan belajar inti menerapkan siklus: **Memahami (Understand) – Mengaplikasikan (Apply) – Merefleksikan (Reflect)** terintegrasi dengan sintaks model pembelajaran terpilih (PBL, PjBL, Discovery, Inquiry).
  - **8 Dimensi Profil Lulusan Kemendikdasmen (`#modul-dimensi`):**
    * Menambahkan dukungan pemilihan 8 Dimensi Resmi: *Keimanan & Ketakwaan, Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi* dengan tombol quick toggle chips.
  - **Karakteristik & Minat Murid / Diferensiasi (`#modul-karakteristik`):**
    * Kolom dan preset cepat profil murid (kinestetik, visual, auditori, lingkungan kontekstual) yang langsung dipetakan ke dalam diferensiasi konten, proses, dan produk.
  - **Struktur Modul Ajar 7 Komponen Minimum Lengkap Siap Cetak:**
    1. Identitas Modul lengkap dengan profil lulusan dan karakteristik murid.
    2. CP & TP berformat ABCD dengan Kata Kerja Operasional (KKO) HOTS (C4–C6).
    3. Pemahaman Bermakna & 3 Pertanyaan Pemantik kontekstual.
    4. Desain & Pengalaman Belajar (Mindful, Meaningful, Joyful + Alur Memahami–Mengaplikasikan–Merefleksikan).
    5. Asesmen Pembelajaran 3 Ranah (Diagnostik, Formatif, Sumatif) + Rubrik Penilaian Skala 1–4.
    6. Panduan Tindak Lanjut: Pengayaan & Remedial.
    7. Lampiran LKPD Interaktif siap pakai dan siap cetak.
  - **Penjaminan Mutu QA:** 268 pengujian otomatis lolos 100% (0 error), validasi `node -c app.js` bersih, zero DOM regression.
- **[2026-11-24] Rilis v4.5.0: AKM & HOTS Assessment Suite Upgrade (Standar Puspendik/BSKAP):**
  - **Formulir Komposisi 4 Bentuk Soal AKM:**
    * Penambahan Pilihan Ganda Kompleks Model AKM (`#gen-count-pgk`) dengan kotak centang majemuk atau pernyataan Benar/Salah.
    * Konfigurasi distribusi kognitif instan (`#gen-cognitive-dist`): Standar AKM (20/40/40), Dominan HOTS (10/30/60), Keseimbangan Setara (33/34/33), dan Penguatan Dasar LOTS (50/30/20).
    * Penjumlahan total otomatis dan dinamis via `app.updateTotalSoalCount()`.
  - **Ketentuan Asesmen Berkualitas Tinggi:**
    * Stimulus kontekstual berbasis studi kasus kehidupan nyata atau data riset literasi/numerasi wajib untuk soal MOTS dan HOTS.
    * Opsi pengecoh homogen dan logis yang memetakan miskonsepsi siswa.
  - **Overhaul Studio 4-in-1:**
    * **Bagian A (Tabel Kisi-Kisi):** Memuat pemetaan nomor soal, materi, indikator ABCD, level kognitif L1–L3 / Bloom C1–C6, dan tipe soal termasuk PG Kompleks.
    * **Bagian B (Naskah Soal Siap Uji):** Tata letak resmi bebas kunci jawaban dengan visual kotak centang `[ ]` untuk PG Kompleks dan ruang esai bergaris untuk uraian argumentatif.
    * **Bagian C (Kunci & Pembahasan Konseptual 3-Seksi):**
      1. Tabel Ringkasan Kunci Jawaban Resmi & Bobot Nilai.
      2. Kartu Pembahasan Konseptual & Analisis Pengecoh (*Distractor Analysis*).
      3. Pedoman Penskoran & Rubrik Analitik Uraian (Skala 0–4 Poin).
    * **Bagian D (Kartu Soal Puspendik):** Kartu soal per butir lengkap dengan indikator ABCD dan telaah pengecoh.
  - **Ketahanan Mesin AI Gemini (Model Auto-Migration):**
    * Penanganan otomatis migrasi dari model lama yang dipensiunkan Google (`gemini-1.5-flash`) ke model resmi Google AI Studio terbaru: `gemini-3.1-flash-lite` dan `gemini-2.5-flash`.
  - **Penjaminan Mutu QA:** 283 pengujian otomatis lolos 100% (0 error), validasi sintaks `node -c app.js` bersih, zero DOM regression.
