# EnglishKu

![EnglishKu](docs/gambar/sampul.jpg)

Website kursus bahasa Inggris. Pengunjung mencari kelas dan mendaftar lewat WhatsApp, sedangkan pemilik mengatur kelas, harga, dan pamflet sendiri tanpa menyentuh kode.

**[Buka websitenya](https://englishcourse-two.vercel.app)**

| | |
| --- | --- |
| **Peran** | Full-stack dan UI/UX |
| **Teknologi** | Next.js 15, TypeScript, Prisma, PostgreSQL, Tailwind CSS |
| **Tahun** | 2026 |

## Yang bisa dilakukan

**Pengunjung**
- Mencari kelas menurut kategori, tingkat, atau kata kunci.
- Melihat isi kelas, harga, dan pamfletnya.
- Mendaftar lewat WhatsApp dengan pesan yang sudah terisi.

**Admin**
- Menambah kelas, menyimpannya sebagai draf, atau langsung menerbitkannya.
- Mengubah nomor WhatsApp, nama, dan isi halaman depan dari menu Pengaturan.
- Melihat ringkasan dan grafik enam bulan terakhir.

## Menjalankan di laptop

Butuh Node.js dan PostgreSQL.

```bash
npm install
cp .env.example .env   # lalu isi DATABASE_URL dan AUTH_SECRET
npx prisma db push
npm run seed
npm run dev
```

Susunan folder dan cara memasangnya online ada di [docs/PANDUAN.md](docs/PANDUAN.md).

## Pembuat

Ringga Budi Utama, mahasiswa D-IV Teknik Informatika Politeknik Negeri Malang.
[Portofolio](https://ringgabudiutama.vercel.app) | [LinkedIn](https://www.linkedin.com/in/ringgabudiutama) | [Email](mailto:ringgabudiutama819@gmail.com)
