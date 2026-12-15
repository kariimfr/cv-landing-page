# Rencana Landing Page CV — Pelamar PKL Front-End Developer

## 1. Tujuan Halaman
Membuat landing page CV dalam satu halaman yang membantu siswa SMK memperkenalkan diri, menunjukkan keahlian dan proyek Front-End dasar, serta memudahkan recruiter menghubungi kandidat untuk peluang PKL melalui WhatsApp atau LinkedIn.

---

## 2. Isi Tiap Section dan Alasannya

### A. Navigasi Atas & Dark Mode Toggle
- **Isi:** Nama singkat atau judul halaman di kiri, serta satu tombol **Dark Mode Toggle** di kanan (opsional bisa juga memuat link lompat ke section jika perlu, namun fokus utamanya adalah tombol ganti tema terang/gelap).
- **Alasan:** Memberi pengalaman membaca yang nyaman bagi recruiter dan langsung menunjukkan kemampuan dasar JavaScript (mengubah tema halaman) sejak bagian paling atas.

### B. Hero (Split + Foto)
- **Isi:** Tata letak dua kolom (kiri dan kanan). Satu sisi berisi nama lengkap, status/posisi yang dilamar (*Siswa SMK — Calon PKL Front-End Developer*), ringkasan 1 kalimat singkat, dan tombol ajakan utama ke bagian kontak. Sisi lainnya berisi foto profil yang rapi.
- **Alasan:** Recruiter hanya butuh beberapa detik untuk tahu siapa kamu dan posisi apa yang kamu lamar. Tata letak *split* dengan foto terlihat profesional, bersih, dan mudah dipindai.

### C. About (3 Kalimat Tentang Saya)
- **Isi:** Paragraf singkat yang terdiri dari tepat 3 kalimat:
  1. Siapa kamu dan jurusan/sekolahmu saat ini.
  2. Apa yang kamu sukai atau pelajari di bidang Front-End Development.
  3. Kesiapan dan harapanmu mengikuti PKL.
- **Alasan:** Recruiter tidak punya banyak waktu untuk membaca cerita panjang. Tiga kalimat sudah cukup padat untuk menunjukkan motivasi dan kesiapan kerja tanpa membuat halaman terasa penuh.

### D. Skills (Tag per Kategori)
- **Isi:** Daftar keahlian berbentuk label/tag kecil yang dikelompokkan per kategori (misalnya: **Bahasa Dasar**, **Styling & Layout**, dan **Tools**).
- **Alasan:** Pengelompokan memudahkan recruiter mencocokkan skill yang kamu kuasai dengan kebutuhan tim Front-End mereka dalam sekali lihat.

### E. Projects (Grid 3 Kartu)
- **Isi:** Tiga kartu proyek yang disusun sejajar (grid 3 kolom di layar besar, menumpuk ke bawah di layar HP). Setiap kartu berisi nama proyek, deskripsi singkat (1–2 kalimat), serta tautan/info pendukung jika ada (misalnya link demo atau repositori).
- **Alasan:** Untuk pelamar PKL, bukti karya nyata jauh lebih meyakinkan daripada sekadar daftar teori. Tiga kartu sudah ideal agar halaman tetap rapi dan tidak kosong maupun berlebihan.

### F. Contact (Tombol WhatsApp + Link LinkedIn + Form ke WhatsApp)
- **Isi:**
  - **Tombol WhatsApp** langsung untuk chat cepat.
  - **Link LinkedIn** menuju profil profesionalmu.
  - **Form ke WhatsApp** sederhana (misalnya kolom Nama Pengirim, Asal Perusahaan/Instansi, dan Pesan) yang saat dikirim akan mengarahkan ke chat WhatsApp dengan isi pesan otomatis dari form tersebut.
- **Alasan:** Memberi fleksibilitas bagi recruiter: ingin langsung chat, cek profil LinkedIn, atau mengirim pesan terstruktur lewat form yang langsung masuk ke WhatsApp-mu.

---

## 3. Urutan Pengerjaan (Satu Fitur per Langkah)

Kerjakan berurutan dalam **1 file HTML** (struktur HTML di dalam `<body>`, gaya CSS di dalam `<style>`, dan logika JavaScript di dalam `<script>`):

1. **Siapkan kerangka file tunggal:** Buat satu file `index.html` dengan struktur dasar halaman dan tempat untuk `<style>` serta `<script>`.
2. **Buat struktur & gaya Dark Mode Toggle:** Siapkan tombol toggle di bagian atas halaman dan atur variabel/warna untuk mode terang dan mode gelap.
3. **Aktifkan logika Dark Mode Toggle:** Tambahkan fungsi JavaScript agar saat tombol diklik, tampilan halaman berpindah antara mode terang dan gelap.
4. **Bangun section Hero (Split + Foto):** Susun tata letak dua kolom (teks di satu sisi, foto di sisi lain) dan pastikan tampil rapi di layar laptop maupun HP.
5. **Bangun section About (3 Kalimat):** Tambahkan judul section dan paragraf berisi 3 kalimat perkenalan diri dengan jarak baca yang nyaman.
6. **Bangun section Skills (Tag per Kategori):** Buat kelompok kategori skill beserta tag-tag di dalamnya agar tersusun rapi dan mudah dibaca.
7. **Bangun section Projects (Grid 3 Kartu):** Buat tata letak grid berisi 3 kartu proyek dengan ukuran seragam dan rapi di berbagai ukuran layar.
8. **Bangun section Contact (Tombol WhatsApp & Link LinkedIn):** Tambahkan tombol WhatsApp dan tautan LinkedIn yang jelas dan mudah diklik.
9. **Bangun Form ke WhatsApp (tampilan):** Buat form input sederhana di dalam section Contact (Nama, Perusahaan, Pesan, dan tombol Kirim).
10. **Aktifkan logika Form ke WhatsApp:** Tambahkan JavaScript agar saat form dikirim, input tidak kosong dan halaman membuka tautan WhatsApp berisi teks pesan dari form tersebut.
11. **Rapikan tampilan & uji coba akhir:** Cek kerapian jarak antar-section, keterbacaan teks di mode terang dan gelap, serta uji semua tombol dan link.

---

## 4. Daftar Data yang Harus Kamu Siapkan

Sebelum mulai menulis halaman, siapkan bahan-bahan berikut:

- **Foto profil:** 1 foto formal atau semi-formal yang jelas, terang, dan rapi.
- **Data Hero:**
  - Nama lengkap.
  - Judul peran (contoh: *Siswa SMK RPL — Calon PKL Front-End Developer*).
  - 1 kalimat pembuka singkat.
- **Data About (3 kalimat):**
  - Kalimat 1: Asal sekolah/jurusan dan kelas.
  - Kalimat 2: Fokus belajar di Front-End (HTML, CSS, JS, dll.).
  - Kalimat 3: Tujuan & kesiapan mengikuti PKL.
- **Data Skills:**
  - Daftar keahlian yang benar-benar dikuasai, sudah dibagi ke dalam 2–3 kategori (misalnya: *Core Web*, *Tools*, *Lainnya*).
- **Data 3 Proyek:**
  - Proyek 1, 2, dan 3 masing-masing: Judul proyek, deskripsi singkat (apa yang dibuat & teknologi yang dipakai), dan link hasil karya/GitHub (jika sudah ada).
- **Data Kontak:**
  - Nomor WhatsApp aktif (format internasional tanpa tanda `+`, misalnya `62812...`).
  - URL profil LinkedIn yang sudah rapi dan terbaru.

---

## 5. Kriteria Selesai yang Bisa Dicek

Halaman dianggap selesai dan siap dikirim ke recruiter jika semua poin berikut terpenuhi:

- [ ] Seluruh halaman (HTML, CSS, dan JavaScript) berada dalam **1 file** saja dan bisa dibuka langsung di browser tanpa error.
- [ ] **Hero** tampil dua kolom (*split*) di layar lebar, menampilkan foto profil dengan jelas dan tidak terpotong.
- [ ] **About** berisi tepat 3 kalimat yang jelas dan bebas salah ketik (*typo*).
- [ ] **Skills** menampilkan tag yang terbagi rapi per kategori.
- [ ] **Projects** menampilkan tepat 3 kartu proyek dalam format grid yang sejajar di desktop dan rapi saat dibuka di HP.
- [ ] **Dark Mode Toggle** berfungsi mengubah warna latar dan teks menjadi gelap/terang, serta semua teks tetap mudah dibaca di kedua mode.
- [ ] **Tombol WhatsApp** dan **Link LinkedIn** mengarah ke nomor/profil yang benar saat diklik.
- [ ] **Form ke WhatsApp** berhasil membuka WhatsApp dengan isi pesan sesuai data yang diketik di form, dan tidak bisa mengirim pesan jika kolom wajib masih kosong.
- [ ] Tidak ada fitur tambahan di luar rencana yang membuat halaman terasa rumit atau tidak selesai.
