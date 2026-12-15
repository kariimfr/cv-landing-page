# Panduan Desain Landing Page CV — Front-End Developer

**Kesan yang dituju:** Bersih, Profesional, dan Ramah  
**Arah Desain Terpilih:** **Warm Minimalist (Rekomendasi)**

---

## 1. Palet Warna (Kode Hex)

### Mode Terang (Default)
- **Warna Utama (Aksen / Tombol / Highlight):** `#0D9488` (Teal lembut — memberi kesan profesional sekaligus ramah dan segar)
- **Warna Utama saat Hover:** `#0F766E` (Teal lebih gelap untuk efek interaksi tombol)
- **Warna Latar Utama:** `#FAF9F6` (Putih gading hangat — nyaman di mata, tidak terlalu menyilaukan)
- **Warna Latar Kartu / Section Sekunder:** `#FFFFFF` (Putih bersih untuk memisahkan kartu proyek dan form)
- **Warna Teks Utama:** `#1C1917` (Abu-abu gelap hangat — kontras tinggi namun lebih lembut dari hitam pekat)
- **Warna Teks Sekunder (Deskripsi / Label):** `#57534E` (Abu-abu netral hangat)
- **Warna Garis / Border Halus:** `#E7E5E4`

### Mode Gelap (Untuk Fitur Dark Mode Toggle)
- **Warna Utama (Aksen / Tombol):** `#2DD4BF` (Teal lebih terang agar tetap kontras di latar gelap)
- **Warna Latar Utama:** `#111827` (Biru keabuan sangat gelap)
- **Warna Latar Kartu:** `#1F2937`
- **Warna Teks Utama:** `#F9FAFB`
- **Warna Teks Sekunder:** `#9CA3AF`
- **Warna Garis / Border Halus:** `#374151`

---

## 2. Tipografi (Google Fonts)

- **Font Judul (Heading):** `Plus Jakarta Sans` (Bobot: 600, 700) — tegas, modern, dan tetap terasa ramah.
- **Font Isi (Body):** `Inter` (Bobot: 400, 500, 600) — sangat jelas terbaca di layar laptop maupun HP.

### Hierarki Teks
- **Judul Hero (Nama & Peran):** Besar dan mencolok, jarak baris rapat agar ringkas.
- **Judul Section (About, Skills, Projects, Contact):** Ukuran sedang-besar dengan jarak bawah yang konsisten.
- **Teks Isi / Paragraf:** Ukuran standar yang nyaman dibaca dengan jarak baris lega.
- **Tag Skill & Label Kecil:** Ukuran lebih kecil, huruf sedang/tebal agar mudah dipindai recruiter.

---

## 3. Layout & Gaya Visual Tiap Bagian

- **Navigasi Atas:** Baris sederhana di bagian paling atas berisi nama/inisial singkat di kiri dan tombol **Dark Mode Toggle** di kanan.
- **Hero (Split 50:50 + Foto):**
  - **Layar Desktop:** Dua kolom seimbang. Kiri berisi sapaan singkat, nama, status (*Siswa SMK — Calon PKL Front-End Developer*), 1 kalimat pembuka, dan tombol ajakan ke bagian kontak. Kanan berisi foto profil dengan sudut membulat lembut dan bingkai bayangan halus (*soft shadow*).
  - **Layar HP:** Menumpuk rapi secara vertikal (foto di atas atau teks di atas, tetap seimbang).
- **About (3 Kalimat):** Satu blok teks dengan lebar maksimal yang nyaman dibaca (tidak terlalu melebar ke kanan) agar mata recruiter tidak lelah.
- **Skills (Tag per Kategori):** Dikelompokkan berdasarkan kategori dengan judul kategori yang jelas, lalu tiap skill ditampilkan sebagai tag/pil kecil dengan latar lembut dan sudut membulat.
- **Projects (Grid 3 Kartu):**
  - **Layar Desktop:** 3 kartu sejajar dalam satu baris.
  - **Layar HP:** 1 kartu per baris ke bawah.
  - Tiap kartu memakai latar `#FFFFFF` (mode terang) / `#1F2937` (mode gelap), garis tipis di tepi, sudut membulat, serta bayangan halus.
- **Contact:** Menampilkan tombol **WhatsApp** (warna utama `#0D9488`), **Link LinkedIn** (gaya sekunder/outline), dan **Form ke WhatsApp** dalam wadah kartu yang rapi dan mudah diisi.

---

## 4. Alasan Pemilihan Desain Ini
1. **Seimbang untuk Recruiter:** Warna hangat `#FAF9F6` dan aksen `#0D9488` membuat halaman terlihat profesional namun tidak kaku.
2. **Ramah untuk Pemula:** Layout *split* 50:50 dan grid 3 kolom mudah dibangun dengan CSS Flexbox/Grid dalam satu file tanpa trik rumit.
3. **Siap untuk Dark Mode:** Palet warna sudah dipasangkan antara mode terang dan mode gelap sehingga fitur *dark mode toggle* tetap enak dilihat.

---

## 5. Referensi Alternatif (Jika Ingin Ganti Gaya)

| Arah Desain | Latar | Teks | Warna Utama | Font Judul / Isi | Layout Hero |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Crisp Tech** | `#FFFFFF` | `#0F172A` | `#2563EB` | `Space Grotesk` / `DM Sans` | Terpusat (Centered) |
| **Fresh & Approachable** | `#F8FAFC` | `#1E293B` | `#4F46E5` | `Outfit` / `Nunito Sans` | Split Asimetris (60:40) + Kartu Foto |

---

## 6. Prompt Handover untuk Google Stitch

Gunakan prompt di bawah ini saat memindahkan desain ke **Google Stitch** agar hasil UI-nya langsung sesuai dengan `rencana.md` dan `design.md` tanpa fitur tambahan:

> **Prompt Siap Pakai (Copy-Paste ke Google Stitch):**
>
> Design a responsive single-page CV landing page in Indonesian for a vocational high school (SMK) student applying for a Front-End Developer internship (PKL), aimed at recruiters.
>
> **Visual Style & Mood:** Clean, professional, friendly, Warm Minimalist.
>
> **Color Palette (Light Mode Default):**
> - Background: `#FAF9F6`
> - Card / Surface: `#FFFFFF`
> - Primary Accent / CTA Button: `#0D9488` (hover `#0F766E`)
> - Primary Text: `#1C1917`
> - Secondary Text: `#57534E`
> - Subtle Border: `#E7E5E4`
>
> **Dark Mode Palette (for toggle):**
> - Background: `#111827`, Surface: `#1F2937`, Accent: `#2DD4BF`, Text: `#F9FAFB`
>
> **Typography (Google Fonts):**
> - Headings: `Plus Jakarta Sans` (SemiBold / Bold)
> - Body: `Inter` (Regular / Medium)
>
> **Page Sections (Strict — do not add extra sections):**
> 1. **Top Bar:** Minimal header with short name on the left and a Dark Mode toggle button on the right.
> 2. **Hero Section (Split 50:50):** Left column with greeting, full name, role ("Siswa SMK — Calon PKL Front-End Developer"), 1-sentence intro, and primary CTA button scrolling to Contact. Right column with a clean rounded profile photo with soft shadow. Stacks neatly on mobile.
> 3. **About Section:** Centered or clean readable block containing exactly 3 short sentences introducing the student.
> 4. **Skills Section:** Categorized skill tags/pills grouped into clear categories (e.g., Core Web, Styling & Layout, Tools).
> 5. **Projects Section:** 3-column grid of project cards on desktop (1 column on mobile), each card with title, 1–2 sentence description, and optional link.
> 6. **Contact Section:** Direct WhatsApp button (primary `#0D9488`), LinkedIn profile link (secondary outline), and a simple "Form to WhatsApp" card (Name, Company, Message, Submit button).

