# BLUEPRINT REVISI: FITUR PENYISIPAN & PENGELOLAAN GAMBAR STIMULUS SOAL (revisi.md)
================================================================================
STATUS : SELESAI DITERAPKAN & TERVALIDASI (v4.6.0 & v4.7.0)
PROJEK : GuruSuite AI - Portal Administrasi Guru Kelas & LMS Terpadu
VERSI  : 4.6.0 (Image Support Studio, Kartu Soal, & CBT LMS Upgrade)
TANGGAL: 2026-11-24
ARSITEK: ZettBOT by Zettbos
STANDAR: Standar Visual Asesmen Pusmendik / BSKAP (Soal Bergambar, Diagram, Grafik, Peta)
GAYA   : Soft Neo-Brutalism Clean ("Warm Neo-Academic")
================================================================================

### 1. LATAR BELAKANG & TUJUAN REVISI
Guru dari berbagai mata pelajaran (IPA, Matematika, Geografi, Bahasa, Sejarah, Teknik) sangat membutuhkan dukungan gambar pada butir soal dan stimulus asesmen:
- **Diagram & Geometri (Matematika):** Segitiga, bangun ruang, koordinat cartesius.
- **Gambar Siklus & Organ (IPA/Biologi/Fisika):** Daur hidup, rantai makanan, fotosintesis, rangkaian listrik.
- **Peta & Peninggalan Sejarah (IPS):** Peta persebaran flora/fauna, candi, grafik penduduk.
- **Infografis & Stimulus AKM:** Bagan data tabel numerasi, infografis literasi.

Saat ini aplikasi hanya memuat stimulus teks. Guru membutuhkan cara mudah, cepat, dan praktis untuk memasukkan gambar ke dalam butir soal tanpa ribet hosting.

---

### 2. RANCANGAN FITUR & ARSITEKTUR TEKNIS (v4.6.0)

#### A. Metode Input Gambar yang Disediakan untuk Guru
Guru akan disediakan 3 cara fleksibel dalam 1 modal ramah pengguna:
1. **Upload File Lokal (HP & Laptop):**
   - Guru memilih file foto/gambar dari penyimpanan perangkat (JPG, PNG, WebP, SVG).
   - Sistem otomatis mengonversi ke **Base64 String** via `FileReader`.
   - Disimpan secara privat di `IndexedDB` dan `localStorage` (100% offline-ready, tidak perlu server hosting gambar berbayar).
2. **Paste Langsung dari Clipboard (`Ctrl + V`):**
   - Guru cukup melakukan screenshot layar atau copy gambar dari Google/Word, lalu klik kotak upload dan tekan `Ctrl + V`. Gambar otomatis langsung terpasang!
3. **URL Gambar Eksternal:**
   - Guru juga bisa menempelkan tautan langsung (*direct image link*) dari internet atau Google Drive publik.
4. **Keterangan Gambar (*Caption*):**
   - Guru dapat menambahkan teks caption (contoh: *"Gambar 1. Siklus Rantai Makanan"* atau *"Grafik 2.1 Hubungan Waktu dan Jarak"*).

#### B. Integrasi Visual Menyeluruh (4-in-1 Ecosystem)
1. **Naskah Soal Siap Cetak (`renderNaskah`):**
   - Gambar tampil proporsional (max-height dapat diatur, border halus) di bawah stimulus atau sebelum teks soal.
   - Siap dicetak langsung via printer atau diekspor ke Microsoft Word (.doc). Gambar Base64 otomatis tertanam (*embedded*) sehingga dokumen Word tidak akan *broken* saat dibuka di laptop lain!
2. **Kartu Soal Puspendik (`renderKartu`):**
   - Gambar tampil rapi di kolom stimulus spesifikasi kartu soal dinas.
3. **Player Ujian CBT Siswa (`initStudentCBTPlayer`):**
   - Siswa melihat gambar stimulus soal secara jernih dan responsif (nyaman di layar HP maupun laptop) saat mengerjakan kuis online.
4. **Editor Cepat di Studio Naskah:**
   - Di setiap kartu nomor soal pada Studio, disediakan tombol aksi cepat:  
     `[🖼️ Sisipkan / Ubah Gambar]` dan `[🗑️ Hapus Gambar]`.

---

### 3. ESTIMASI BERKAS YANG DIUBAH
1. `index.html`:
   - Penambahan modal dialog interaktif `#modal-question-image` lengkap dengan dropzone file, dropzone paste clipboard, input URL, input caption, dan live image preview.
2. `app.js`:
   - Penambahan fungsi `app.openQuestionImageModal(questionNumber)`, `app.saveQuestionImage()`, `app.removeQuestionImage()`.
   - Pembaruan `renderNaskah()`, `renderKartu()`, dan `initStudentCBTPlayer()` untuk merender elemen gambar jika `q.image` terisi.
   - Peningkatan `exportWord()` agar gambar Base64 terenkapsulasi secara valid ke format dokumen Word (.doc).
3. `scratch/test_grand_suite.js`:
   - Penambahan unit test dan pengujian fungsional untuk fitur gambar soal (zero-regression).
4. `prd.md`:
   - Sinkronisasi master context versi 4.6.0.

---

### 4. GERBANG PERSETUJUAN
Rencana ini dirancang agar guru tidak perlu repot belajar hal teknis—cukup klik tombol gambar, pilih file atau tekan `Ctrl+V`, dan gambar langsung tampil di naskah ujian, kartu soal, serta ujian online siswa.

Ketik **"OKE TERAPKAN"** untuk mengeksekusi fitur ini secara presisi!
