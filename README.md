# Portofolio Rafi Albani Syafarel

Situs pribadi Rafi Albani Syafarel, mahasiswa Rekayasa Perangkat Lunak. Halaman utama mengantar pengunjung ke `/portfolio/` untuk melihat profil, proyek, sertifikat, dan CV. Pengunjung juga dapat menyiapkan pesan WhatsApp dan meninggalkan komentar di buku tamu.

## Teknologi

Antarmuka menggunakan Next.js 16 dengan App Router, React 19, TypeScript, dan Tailwind CSS 4. Animasi menggunakan GSAP, Motion, dan WebGL. Next.js mengekspor halaman sebagai file statis. Worker menangani API buku tamu dengan basis data D1.

## Struktur folder

| Lokasi | Isi |
| --- | --- |
| `src/app/` | Halaman utama, portfolio, about, projects, skills, contact, serta layout dan CSS global |
| `src/components/` | Navigasi, galeri, efek animasi, formulir kontak, dan buku tamu |
| `src/data/` | Daftar proyek, sertifikat, dan tautan sosial |
| `public/` | Gambar, PDF sertifikat, dan CV yang dapat diunduh |
| `worker/` | Handler untuk aset statis dan endpoint `/api/comments` |
| `drizzle/` | Migrasi SQL untuk tabel komentar |
| `scripts/` | Skrip pengemasan hasil build bersama Worker |

## Menjalankan secara lokal

Gunakan Node.js 22.13 atau lebih baru dan npm. Dari folder yang berisi `package.json`, jalankan:

```bash
npm ci
npm run dev
```

Buka [localhost:3000](http://localhost:3000). Server pengembangan menjalankan antarmuka Next.js. Untuk membaca dan menyimpan komentar, jalankan Worker pada origin yang sama dengan situs, hubungkan basis data D1 melalui binding `DB`, dan terapkan `drizzle/0000_guestbook.sql` ke basis data tersebut.

## Pemeriksaan dan build

```bash
npm run lint
npm run build
```

Build menghasilkan situs statis di `out/`. Untuk melihatnya secara lokal, jika Python 3 tersedia, jalankan `python3 -m http.server 8000 --directory out` dan buka [localhost:8000](http://localhost:8000).

Untuk menyiapkan paket hosting, jalankan `npm run build:site`. Skrip membangun ulang situs, menyalin aset ke `dist/client/`, dan menempatkan Worker di `dist/server/index.js`. Worker meneruskan permintaan halaman dan aset ke binding `ASSETS`.
