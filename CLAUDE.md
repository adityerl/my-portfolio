# Aditya — Landing Page Brief

## Overview
Single-page landing page untuk personal branding Aditya sebagai performance marketer
berbasis di Indonesia. Target audience: calon klien bisnis (B2B dan B2C) yang butuh
jasa Meta Ads, TikTok Ads, SEO, dan SEM. Tujuan utama halaman: generate inquiry/leads.

---

## Stack
- **Framework**: Astro (static, single page)
- **Styling**: Tailwind CSS + CSS custom properties untuk brand tokens
- **Font**: Google Fonts
- **Deploy**: Vercel
- **Scope**: Satu file `src/pages/index.astro`, komponen di `src/components/`
- **Tidak pakai**: React, Vue, atau JS framework tambahan

---

## Design System

### Tema
Light theme — putih dominan, clean, modern. Mengacu pada referensi:
https://renewed-mindset-656459.framer.app/

### Warna
```css
--bg: #ffffff;
--bg-soft: #f7f7f5;
--text-primary: #0f0f0f;
--text-secondary: #6b6b6b;
--accent: #1a1a1a;
--accent-hover: #333333;
--border: #e8e8e5;
--tag-bg: #f0f0ed;
```

### Typography
- **Heading display**: Syne (Google Fonts) — weight 700, 800
- **Body**: DM Sans — weight 400, 500
- **Tag/label**: DM Sans 400, letter-spacing 0.1em, uppercase, font-size kecil

### Aesthetic
- Clean, modern, minimal — tidak ada gradien warna-warni
- Whitespace generous
- Tipografi bold dan besar untuk heading
- Aksen hitam pekat, bukan warna cerah
- Border tipis (0.5–1px) sebagai separator, bukan shadow

---

## Struktur Folder
```
src/
  components/
    Navbar.astro
    Hero.astro
    Ticker.astro
    Services.astro
    WhyMe.astro
    Portfolio.astro
    Testimonials.astro
    Footer.astro
  layouts/
    Layout.astro
  styles/
    global.css
  pages/
    index.astro
```

---

## Konvensi Kode
- CSS scoped di `<style>` tag tiap komponen
- Warna pakai CSS custom properties, bukan hardcode
- Semantic HTML wajib (`<section>`, `<nav>`, `<article>`, dll.)
- Semua section punya `id` untuk anchor link dari navbar
- Mobile responsive — gunakan Tailwind breakpoint `md:` dan `lg:`
- Tidak ada inline style kecuali dynamic value

---

## Sections & Layout

### 1. Navbar
- Fixed top, background putih dengan border-bottom tipis saat scroll
- Logo kiri: teks "Aditya" — font Syne bold
- Menu tengah atau kanan: Services, Work, About, Contact
- CTA button kanan: "Book a call" — background hitam, teks putih
- Smooth scroll ke anchor masing-masing section

### 2. Hero
- Full viewport height atau minimal 90vh
- Layout: teks kiri, elemen dekoratif kanan (bisa card stats atau abstract shape)
- Headline sangat besar (clamp 3rem–6rem), font Syne bold
- Sub-headline 1–2 kalimat, font DM Sans, warna secondary
- Dua tombol CTA: primary (hitam) + secondary (outline)
- Referensi layout: mirip hero Upreach — headline dominan, tidak ada foto hero besar

### 3. Ticker / Marquee
- Satu baris teks yang scroll otomatis horizontal (infinite loop)
- Isi: Meta Ads · TikTok Ads · Google Ads · SEO · SEM · Shopee Ads · Content Strategy · Growth Marketing
- Background: --bg-soft
- Implementasi: CSS animation @keyframes marquee, bukan library eksternal

### 4. Services
- Heading: "What I offer"
- Sub: "Solusi lengkap untuk pertumbuhan bisnis digital kamu."
- Grid 2x3 — 6 kartu layanan
- Tiap kartu: nomor (01–06) + nama layanan + deskripsi singkat
- Hover: background berubah ke --accent, teks jadi putih
- Konten:
  01. Meta Ads — Full funnel campaign management, dari creative strategy sampai optimasi ROAS harian.
  02. TikTok Ads — Short-form video ads strategy untuk brand awareness dan konversi.
  03. Google SEM — Search campaign berbasis intent untuk traffic berkualitas tinggi.
  04. SEO & Content — Technical SEO, content strategy, dan GEO optimization untuk organic growth.
  05. Shopee Ads — Product listing optimization dan iklan berbayar di ekosistem Shopee.
  06. Growth Strategy — AARRR funnel mapping, ICE scoring, dan eksperimen berbasis data.

### 5. Why Me
- Layout split: kiri teks, kanan stats block
- Heading: "Why work with me"
- Paragraf: pendekatan kerja data-driven, tidak asal jalankan campaign
- 3 stat besar:
  - 3+ Tahun pengalaman
  - 10+ Klien aktif
  - 5 Platform dikuasai
- Badge: "Growth-Driven · Data-Focused · Result-Oriented"

### 6. Portfolio
- Heading: "Work that speaks"
- Sub: "Hasil nyata dari klien yang sudah aku bantu."
- Grid 3 kolom — 3 project card
- Tiap card: gambar placeholder + nama klien + tags + deskripsi + metric
- Konten:
  1. Moorgen | Meta Ads, Luxury | Lead generation untuk smart home brand premium.
  2. Wholesome | Google SEM, B2B | Search campaign untuk laboratorium furniture.
  3. datalake.id | SEO, Content | Content strategy 69 artikel untuk reseller Starlink.
- Gambar: Unsplash placeholder relevan

### 7. Testimonials
- Heading: "What clients say"
- 3 kartu quote berjajar
- Gunakan placeholder content — 3 testimonial fiktif yang relevan dengan jasa marketing

### 8. Footer
- Logo + tagline kiri, links tengah, social + copyright kanan
- Social: LinkedIn, Instagram, Email
- Copyright: 2025 Aditya

---

## Instruksi untuk Claude Code
- Baca file ini sebelum generate atau edit komponen apapun
- Eksekusi satu komponen per sesi: Navbar → Hero → Ticker → Services → WhyMe → Portfolio → Testimonials → Footer
- Jalankan `npm run dev` setelah tiap komponen untuk verifikasi
- Kalau ada bagian ambigu, tanya dulu — jangan asumsikan
- Gambar: `https://images.unsplash.com/photo-[ID]?w=800&q=80`
- Commit tiap komponen: `feat: add [NamaKomponen]`
- Jangan ubah design system tanpa konfirmasi eksplisit
