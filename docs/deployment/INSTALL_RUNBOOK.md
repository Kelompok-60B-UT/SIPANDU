# Panduan Instalasi dan Deployment SIPANDU

Dokumen ini menjelaskan cara menyiapkan SIPANDU pada project Supabase dan Vercel milik pengembang. Ikuti urutan langkah dan pastikan project tujuan sudah benar sebelum menjalankan migrasi.

## 1. Persyaratan

Siapkan:

- Node.js 20 LTS atau lebih baru
- npm 9 atau lebih baru
- Git
- Supabase CLI 3.0.0 atau lebih baru
- Akun Supabase
- Akun Vercel

## 2. Mengambil Kode Aplikasi

Kloning repository dan pasang dependensi.

```bash
git clone https://github.com/Kelompok-60B-UT/SIPANDU.git
cd SIPANDU
npm install
```

## 3. Membuat Project Supabase

1. Masuk ke [Supabase Dashboard](https://supabase.com/dashboard) dan buat project baru.
2. Tentukan nama project, password database, dan region.
3. Setelah project siap, buka **Project Settings** lalu **API**.
4. Catat Project URL, Project Reference ID, anon key, dan service role key. Simpan service role key di tempat yang aman.

Gunakan project milik sendiri untuk pengembangan atau instalasi baru. Jangan menjalankan migrasi pada project demo yang hanya digunakan untuk demonstrasi.

## 4. Mengatur Variabel Lingkungan

Salin file contoh:

```bash
cp .env.example .env.local
```

Isi nilai berikut menggunakan data dari project Supabase yang dibuat.

```env
NEXT_PUBLIC_SUPABASE_URL="https://<PROJECT_REF>.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="<YOUR_ANON_KEY>"
SUPABASE_SERVICE_ROLE_KEY="<YOUR_SERVICE_ROLE_KEY>"
NEXT_PUBLIC_APP_NAME="SIPANDU"
NEXT_PUBLIC_APP_RW="06"
NEXT_PUBLIC_APP_AREA_NAME="Parakan Saat, Bandung"
NEXT_PUBLIC_APP_CITY="Kota Bandung"
```

Variabel `NEXT_PUBLIC_*` digunakan oleh aplikasi pada sisi klien. `SUPABASE_SERVICE_ROLE_KEY` merupakan kunci rahasia yang hanya boleh digunakan di sisi server atau untuk keperluan administratif. Jangan masukkan kunci tersebut ke kode frontend atau repository.

## 5. Menghubungkan Supabase CLI

Login ke Supabase melalui terminal.

```bash
npx supabase login
```

Hubungkan repository lokal ke project yang sudah dibuat.

```bash
npx supabase link --project-ref <PROJECT_REF>
```

Pastikan Project Reference ID sesuai dengan project tujuan sebelum melanjutkan.

## 6. Menjalankan Migrasi Basis Data

Repository menyediakan sepuluh file migrasi di `supabase/migrations/`. Periksa daftar perubahan yang akan diterapkan terlebih dahulu.

```bash
npx supabase db push --remote --dry-run
```

Jika project tujuan dan daftar migrasi sudah benar, terapkan migrasi.

```bash
npx supabase db push --remote
```

Gunakan opsi `--remote` secara eksplisit. Jangan menggunakan opsi `--yes`, agar konfirmasi target dapat diperiksa sebelum perubahan diterapkan.

### Daftar migrasi

| No. | File | Keterangan |
|---:|---|---|
| 1 | `20261101120001_sipandu_init.sql` | Membuat tipe data, tabel inti, kebijakan awal RLS, bucket lampiran, dan data awal wilayah serta kategori. |
| 2 | `20261101120002_fix_attachments_and_indexes.sql` | Menambahkan fungsi penghitung lampiran, kebijakan penyimpanan lampiran, dan indeks foreign key. |
| 3 | `20261101120003_verification_active_guards.sql` | Menambahkan status verifikasi RT, pemeriksaan akun aktif, dan perlindungan profil warga. |
| 4 | `20261101120004_avatars_bucket.sql` | Membuat bucket `avatars` untuk foto profil. |
| 5 | `20261101122337_admin_rls_and_delete.sql` | Mengatur akses Admin dan RW terhadap bukti penyelesaian serta penghapusan tiket secara administratif. |
| 6 | `20261101122344_pending_user_verification.sql` | Menambahkan fungsi verifikasi warga dan pembatasan pengiriman tiket oleh akun yang belum disetujui. |
| 7 | `20261109000001_admin_protection_and_profile_guards.sql` | Menambahkan pemeriksaan peran, perlindungan Admin terakhir, perlindungan profil, dan pemeriksaan awal kondisi akun. |
| 8 | `20261109000002_storage_and_privilege_hardening.sql` | Menambahkan data RT 09, memperkuat kebijakan storage, dan membatasi hak akses tabel serta fungsi. |
| 9 | `20261109000003_deduplicate_rt09_and_unique_constraint.sql` | Merapikan data RT 09, menyesuaikan sequence, dan menambahkan constraint unik pada wilayah. |
| 10 | `20261110000001_fix_null_region_auth_bypass.sql` | Memperbaiki pemeriksaan otorisasi wilayah ketika `region_id` bernilai `NULL` pada fungsi verifikasi. |

Setelah migrasi selesai, periksa bahwa data wilayah, kebijakan RLS, bucket storage, dan fungsi RPC yang diperlukan tersedia pada project Supabase.

## 7. Menjalankan Aplikasi secara Lokal

Pastikan `.env.local` telah diisi dengan konfigurasi Supabase yang benar. Jalankan server pengembangan:

```bash
npm run dev
```

Buka `http://localhost:3000` pada browser.

Untuk pemeriksaan kode dan build:

```bash
npm run lint
npm run build
```

## 8. Deployment ke Vercel

1. Pastikan kode aplikasi sudah tersedia di repository GitHub.
2. Buka [Vercel](https://vercel.com/new), lalu impor repository SIPANDU.
3. Pilih framework preset **Next.js** dan root directory `./`.
4. Tambahkan variabel lingkungan yang sama dengan konfigurasi Supabase. Pilih environment **Production** dan **Preview** sesuai kebutuhan.
5. Jalankan deployment dan periksa hasil build.

Jika variabel `NEXT_PUBLIC_*` diubah setelah proses build, lakukan deployment ulang agar nilai terbaru digunakan oleh frontend.

### URL autentikasi Supabase

Buka **Supabase Dashboard**, masuk ke **Authentication**, lalu pilih **URL Configuration**. Atur Site URL menggunakan domain aplikasi yang digunakan. Untuk deployment produksi SIPANDU, alamatnya adalah:

```text
https://sipandu-rw06.vercel.app
```

Tambahkan alamat berikut ke Redirect URLs:

```text
https://sipandu-rw06.vercel.app/**
https://sipandu-rw06.vercel.app/auth/callback
```

## 9. Keamanan dan Pemeliharaan

- Jangan menyimpan file `.env.local`, password database, anon key khusus project, atau service role key di repository.
- Jangan menampilkan `SUPABASE_SERVICE_ROLE_KEY` pada browser.
- Batasi penggunaan service role key pada server dan keperluan administratif.
- Periksa target project sebelum menjalankan migrasi atau mengubah data.
- Buat backup sebelum melakukan perubahan struktur atau operasi yang berisiko pada database.
- Jangan melakukan reset atau penghapusan data pada project yang sedang digunakan untuk demonstrasi.
