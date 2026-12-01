# SIPANDU

SIPANDU adalah aplikasi web untuk mencatat pengaduan warga dan memantau proses penanganannya di RW 06 Parakan Saat, Kelurahan Cisaranten Endah, Kecamatan Arcamanik, Kota Bandung.

**Aplikasi:** https://sipandu-rw06.vercel.app  
**Repository:** https://github.com/Kelompok-60B-UT/SIPANDU

## Pengguna

| Peran | Fungsi |
|---|---|
| Warga | Membuat pengaduan, mengunggah bukti, memantau status, dan memberi penilaian setelah penanganan selesai. |
| Ketua RT | Memverifikasi akun warga, memeriksa pengaduan, meneruskan laporan kepada RW, atau menolaknya dengan alasan. |
| Ketua RW | Menangani pengaduan yang telah diverifikasi, memperbarui status, mengunggah bukti penyelesaian, dan melihat rekap laporan. |
| Admin | Mengelola data wilayah dan kategori, mengatur akun, serta menangani kebutuhan administrasi sistem. |

## Alur Pengaduan

Pengaduan dibuat oleh warga sebagai draf. Setelah dikirim, laporan diperiksa oleh Ketua RT. Laporan yang diteruskan akan ditangani Ketua RW hingga selesai. Jika laporan ditolak, alasan penolakan dicatat. Riwayat perubahan status disimpan agar warga dapat memantau penanganan laporannya.

Status tiket yang digunakan adalah `draft`, `terkirim`, `diverifikasi_rt`, `ditolak`, `diproses_rw`, dan `selesai`.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Aplikasi web | Next.js 16, React 19, TypeScript 6 |
| Tampilan | Tailwind CSS 4, Lucide React |
| Validasi data | Zod |
| Basis data | PostgreSQL 17 melalui Supabase Hosted |
| Autentikasi dan penyimpanan | Supabase Auth dan Supabase Storage |
| Ekspor laporan | `xlsx` |
| Hosting aplikasi | Vercel |

Versi paket mengikuti `package.json` pada repository.

## Menjalankan Aplikasi

Kebutuhan dasar:

- Node.js 20 LTS atau lebih baru
- npm 9 atau lebih baru
- Git
- Project Supabase

Kloning repository dan pasang dependensi:

```bash
git clone https://github.com/Kelompok-60B-UT/SIPANDU.git
cd SIPANDU
npm install
```

Salin `.env.example` menjadi `.env.local`, lalu isi konfigurasi Supabase. Jalankan aplikasi dengan:

```bash
npm run dev
```

Aplikasi lokal dapat dibuka melalui `http://localhost:3000`.

Perintah pemeriksaan kode dan build:

```bash
npm run lint
npm run build
```

## Dokumentasi Instalasi dan Deployment

Petunjuk untuk membuat project Supabase, mengatur variabel lingkungan, menjalankan migrasi, dan melakukan deployment tersedia di [Panduan Instalasi dan Deployment](docs/deployment/INSTALL_RUNBOOK.md).

## Keamanan

Jangan menyimpan kredensial atau kunci rahasia di repository. `SUPABASE_SERVICE_ROLE_KEY` hanya boleh digunakan di lingkungan server atau untuk keperluan administratif. Jangan memberi prefix `NEXT_PUBLIC_` pada kunci tersebut.

Repository ini dikembangkan oleh Kelompok 60B Universitas Terbuka sebagai bagian dari Capstone Project Program Studi Sistem Informasi.
