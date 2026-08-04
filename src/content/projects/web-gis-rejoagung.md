---
title: Web GIS Desa Rejoagung
description: >-
  Platform Web GIS interaktif untuk Desa Rejoagung (Banyuwangi), dibangun bareng Tim Geodesi & IT
  KKN-PPM UGM 2026. Mendigitalisasi hasil analisis spasial jadi peta yang bisa diakses perangkat
  desa dan warga — 5 modul peta (Aset & Fasum, Potensi Lahan & SDA, Aksesibilitas Sekolah,
  Perubahan Suhu Permukaan/LST, Kesehatan Vegetasi Kelapa) plus Analytics Dashboard, semuanya
  zero-backend/zero-database (sementara), 100% client-side, static export ke Cloudflare Pages.
techStack:
  - Next.js 16 (App Router, static export)
  - React 19
  - React-Leaflet 5 / Leaflet.js
  - Tailwind CSS v4 + shadcn/ui
  - Recharts
  - georaster + georaster-layer-for-leaflet + proj4
  - TypeScript
links:
  - type: site
    href: https://www.petarejoagung.com
order: 1
---

## Highlight Teknis

- Render layer raster GeoTIFF (LST delta, kesehatan vegetasi) langsung di browser pakai
  `georaster` + custom pane Leaflet.
- Network-analysis service-area buffer buat menghitung aksesibilitas sekolah.
- Dashboard analytics dengan agregasi data runtime di client (tanpa API).
