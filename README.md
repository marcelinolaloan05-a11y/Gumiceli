# Gumiceli — Brand Identity

Panduan identitas visual Gumiceli (kedai kopi & donat) sebagai satu situs statis,
plus berkas logo dan token desain yang bisa dipakai ulang di proyek lain.

## Menjalankan

Tidak ada build step, tidak ada dependency. Buka `index.html` langsung di browser,
atau jalankan server statis apa pun:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

Untuk GitHub Pages: push ke branch `main`, lalu Settings → Pages → Source: `main` / `root`.

## Struktur

```
gumiceli-brand/
├── index.html                        panduan brand, satu halaman
├── tokens.json                       sumber token desain (warna, tipografi, spasi, radius)
├── css/
│   ├── tokens.css                    token sebagai CSS custom property — SATU-SATUNYA tempat nilai brand
│   └── site.css                      tata letak halaman
└── assets/
    ├── logo/
    │   ├── wordmark.svg              nama brand, untuk latar terang
    │   ├── wordmark-reversed.svg     untuk latar gelap
    │   ├── badge.svg                 badge cangkir dalam lingkaran
    │   ├── badge-reversed.svg
    │   ├── lockup-vertical.svg       badge + nama + tagline
    │   └── lockup-vertical-reversed.svg
    └── pattern/
        └── grid.svg                  motif grid sebagai <pattern> yang bisa diulang
```

## Memakai token di proyek lain

Salin `css/tokens.css`, tautkan, lalu pakai variabelnya:

```html
<link rel="stylesheet" href="css/tokens.css">
```

```css
.harga { color: var(--ink-muted); font-size: 13px; }
.kartu { border: 1px solid var(--line); border-radius: var(--radius-sm); padding: var(--grid-cell); }
```

Tema gelap dinyalakan per elemen, bukan global:

```html
<div data-theme="dark"> ... </div>
```

`tokens.json` adalah sumber yang sama dalam format data, untuk dibaca oleh tool
desain atau script generator.

## Yang masih perlu diganti

Sistem ini dibaca dari **foto mockup kemasan**, bukan dari berkas asli. Tiga hal
berikut adalah penanda posisi dan harus ditimpa sebelum dipakai untuk cetak:

1. **Huruf pada wordmark.** `wordmark.svg` masih berupa teks hidup dengan font
   **Fraunces** (padanan terdekat), bukan huruf asli logo. Cara menggantinya:
   buka di Illustrator atau Inkscape → ganti font ke font asli →
   **Type → Create Outlines** (Ctrl+Shift+O) → simpan. Setelah di-outline,
   bentuk hurufnya terkunci dan tidak akan berubah di komputer lain.
2. **Badge cangkir.** `badge.svg` adalah gambar ulang sederhana, bukan salinan.
   Timpa dengan berkas asli (pertahankan nama berkasnya supaya HTML tidak perlu diubah).
3. **Nilai warna.** Diambil dari foto, jadi bisa meleset karena pencahayaan.
   Perbaiki di `css/tokens.css` dan `tokens.json` — keduanya harus sama.

Setelah SVG asli masuk, versi `-reversed` dibuat dengan mengganti `#141412`
menjadi `#F3EFE7` di dalam berkasnya.

## Lisensi font

**Fraunces** dan **Inter** keduanya SIL Open Font License, bebas dipakai komersial.
Saat ini dimuat dari Google Fonts, jadi halaman perlu koneksi internet. Untuk
memuat sendiri, unduh font dan ganti tag `<link>` di `index.html` dengan
`@font-face` lokal.
