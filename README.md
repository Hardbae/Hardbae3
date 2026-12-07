# HARDBAE Ecosystem (`Hardbae3`)

> **Solo Indie Developer** — Membangun aplikasi web ultra-ringan (< 500 KB), *mobile-first*, dan siap produksi secara mandiri dari perangkat Android.

[![Live Deployment](https://img.shields.io/badge/Live-hardbae--1.vercel.app-10B981?style=flat-square&logo=vercel&logoColor=white)](https://hardbae-1.vercel.app)
[![Tech Stack](https://img.shields.io/badge/Stack-HTML5%20%7C%20Supabase%20%7C%20Gemini%20AI-06B6D4?style=flat-square)]()
[![Architecture](https://img.shields.io/badge/Architecture-Single--File%20%3C%20500KB-8B5CF6?style=flat-square)]()

---

## Tentang Repositori Ini

Repositori **`Hardbae3`** berfungsi sebagai pusat kode sumber (*monorepo*) dan direktori aktif untuk ekosistem produk digital **HARDBAE** yang dikelola oleh **Rizki Hardiansyah**. Seluruh aplikasi dirancang dengan filosofi **Zero-Bloat Engineering**: tanpa *framework* berat, waktu muat di bawah 1 detik pada jaringan seluler, serta arsitektur *database* yang aman dan terukur.

---

## Direktori Proyek & Rute Aktif

| Proyek | Direktori / Rute | Status | Deskripsi & Arsitektur Utama |
| :--- | :--- | :--- | :--- |
| **HARDBAE Fungsional Test** | [`/Ft`](https://hardbae-1.vercel.app/Ft) | `Production` | Bank soal operasional ritel dengan **64.328+ baris data** terindeks di Supabase PostgreSQL (`T_Pos`), Google OAuth + RLS, serta asisten **Gemini AI** otomatis. |
| **HARDBAE Portfolio Hub** | `/` *(Root)* | `Active` | Etalase utama, studi kasus teknis, dan pintu masuk ekosistem produk digital HARDBAE. |
| **Aplikasi Kasir UMKM (POS)** | `/pos` | `In Pipeline` | Sistem kasir *offline-first* berbasis `client_uuid`, pembayaran QRIS dinamis/statis, pelacakan stok *event ledger*, dan perhitungan HPP *moving-average*. |
| **HARDBAE Affiliate Showcase** | `/store` | `Active` | Katalog produk kurasi berkecepatan tinggi tanpa *login* dengan pemuatan aset instan. |

---

## Filosofi & Standar Teknis

* **Ultra-Lightweight (`< 500 KB`):** Mengutamakan arsitektur *single-file* (`index.html`) dengan Vanilla JavaScript (ES6+) dan CSS modern (*Liquid Glass / Dark Esports UI*) agar hemat RAM dan kuota.
* **Database & Keamanan Tingkat Produksi:** Menggunakan **Supabase (PostgreSQL)** dengan kebijakan **Row-Level Security (RLS)** yang ketat untuk isolasi data per akun serta fungsi RPC untuk sinkronisasi massal.
* **Mobile-First Development Workflow:** Dikodekan, diuji, dan di-deploy 100% melalui alur kerja *mobile* (Acode, GitHub Codespaces, Vercel, dan Netlify) untuk menjamin pengalaman pengguna terbaik langsung dari layar *smartphone*.

---

## Kontak & Ekosistem

* **Developer:** Rizki Hardiansyah (`HARDBAE`)
* **Live Hub:** [hardbae-1.vercel.app](https://hardbae-1.vercel.app)
* **GitHub:** [@Hardbae](https://github.com/Hardbae)
* **TikTok / Build in Public:** [@rizkihard_](https://www.tiktok.com/@rizkihard_)
