---
name: "RISEL — Brand Identity & Visual Asset System"
description: "Modern, clean, and trustworthy design system for RISEL (Platform Servis Elektronik) in Indonesia, built on Navy, Cyan, and Lime brand tokens."
---

## Overview

RISEL adalah platform servis elektronik terpercaya di Indonesia yang menghubungkan pelanggan dengan teknisi dan toko servis nyata untuk perbaikan smartphone, laptop, dan AC. Sistem desain ini dirancang dengan gaya **Corporate / Modern Minimalism**: tata letak bersih, kartu membulat (*rounded cards*), bayangan halus (*subtle shadows*), hierarki visual yang jelas, serta kompatibel dengan alur kerja komponen di Figma.

- **Target Audiens:** Pelanggan layanan servis elektronik di Indonesia, pemilik toko servis mitra, dan teknisi profesional.
- **Karakter Brand:** Andal, transparan, modern, dan mudah dipahami.

## Colors

Palet warna resmi RISEL mempertahankan identitas teknis yang tegas melalui **Navy** (`#0B1022`) sebagai warna jangkar, **Cyan** (`#20C5DC`) sebagai aksen interaktif utama, dan **Lime** (`#B7F438`) sebagai sorotan energi/status aktif, di atas latar belakang netral yang terang dan bersih (`#F5F7FA` dan `#FFFFFF`).

```yaml
colors:
  navy: "#0B1022"
  on-navy: "#FFFFFF"
  cyan: "#20C5DC"
  on-cyan: "#0B1022"
  lime: "#B7F438"
  on-lime: "#0B1022"
  white: "#FFFFFF"
  background: "#F5F7FA"
  on-background: "#182230"
  primary-text: "#182230"
  secondary-text: "#778397"
  primary: "#0B1022"
  on-primary: "#FFFFFF"
  primary-container: "#EFF0FF"
  on-primary-container: "#161B2D"
  secondary: "#20C5DC"
  on-secondary: "#0B1022"
  secondary-container: "#D3F7FF"
  on-secondary-container: "#00363E"
  tertiary: "#B7F438"
  on-tertiary: "#0B1022"
  tertiary-container: "#D6FF89"
  on-tertiary-container: "#131F00"
  surface: "#FFFFFF"
  on-surface: "#182230"
  surface-container-low: "#F5F7FA"
  surface-container: "#EFF1F4"
  surface-container-high: "#E0E3E6"
  on-surface-variant: "#5B6577"
  outline: "#A9ABAE"
  outline-variant: "#E0E3E6"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#410002"
```

## Typography

Sistem tipografi menggunakan pasangan **Manrope** untuk judul dan penekanan struktural, **Inter** untuk teks antarmuka dan paragraf yang sangat mudah dibaca, serta **JetBrains Mono** untuk kode warna heksadesimal, token desain, dan spesifikasi teknis.

```yaml
typography:
  display-lg:
    fontFamily: "Manrope"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Manrope"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Manrope"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Manrope"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Manrope"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Tata letak menggunakan **12-column grid** dengan lebar maksimum konten `1280px` pada desktop dan jarak konsisten berbasis kelipatan `4px` / `8px`. Setiap kartu dan modul disusun dengan struktur Auto Layout (`flex` / `grid`) dan jarak antar-komponen yang seragam agar mudah dipindahkan ke Figma.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
```

## Elevation & Depth

Hierarki visual mengandalkan pemisahan latar belakang (`#F5F7FA`) dengan permukaan kartu putih (`#FFFFFF`), garis tepi halus (`outline-variant` `#E0E3E6`), serta bayangan tipis (*subtle shadows*) tanpa efek blur kompleks atau gradasi neon agar tetap bersih dan kompatibel dengan Figma.

## Shapes

Sudut membulat (*rounded corners*) diterapkan secara konsisten untuk kesan modern dan ramah.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Transisi antarmuka berlangsung singkat dan responsif tanpa animasi dekoratif berlebihan.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Bahasa & Nada:** Bahasa Indonesia yang jelas, profesional, lugas, dan bersahabat.
- **Kapitalisasi:** *Title Case* untuk judul bagian utama dan nama kategori; *Sentence case* untuk deskripsi, label foto, dan panduan UI.
- **Keaslian Aset:** Tidak menggunakan nama toko fiktif atau gambar hasil AI; setiap aset foto nyata diberi label sesuai kategori dan konteksnya, serta placeholder kosong diberi penanda kategori yang jelas.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
