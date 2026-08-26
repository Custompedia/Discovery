# MKL — Mari Kita Lembur

Production-ready Cloudflare application untuk storefront, buyer commerce, partner commercialization, dan growth operations MKL.

> Kerja beres. Lembur enggak.

## Yang sudah berfungsi

- Storefront responsif: homepage, katalog, filter, dan halaman detail produk.
- Akun buyer: registrasi, login, session aman, Produk Saya, order, entitlement, support.
- Checkout produksi dengan verifikasi pembayaran manual dan aktivasi entitlement oleh admin.
- Payment webhook bertanda tangan untuk provider yang akan dipilih.
- Hitungin: kalkulator e-commerce nyata dengan batas tiga trial per akun.
- Private product request dan status pipeline.
- Partner submission dengan perhitungan markup default 30%.
- Admin CMS: produk, pesanan, request, partner, settings, dan analytics ringkas.
- R2 file upload dan protected product download.
- Social content automation melalui Queue + Workers AI + optional publishing webhook.
- Custom domain sementara `mkl.custompedia.id`.
- GitHub Actions untuk CI dan deployment Cloudflare.

## Stack

- Cloudflare Workers + Static Assets
- D1
- KV
- R2
- Queues
- Workers AI
- Vanilla JavaScript SPA

Tidak ada database atau server eksternal yang dibutuhkan untuk versi pertama.

## Jalankan lokal

```bash
npm install
cp .dev.vars.example .dev.vars
npm run db:migrate:local
npm run dev
```

## Deploy produksi otomatis

```bash
npm run infra:provision
```

Script akan men-deploy Worker, memprovisikan binding Cloudflare yang belum ada, menerapkan migrasi D1, memasang secret, dan menyiapkan domain `mkl.custompedia.id`.

Buat admin pertama:

```bash
ADMIN_NAME="Nama Admin" \
ADMIN_EMAIL="admin@example.com" \
ADMIN_PASSWORD="password-minimal-10-karakter" \
npm run infra:bootstrap-admin
```

## Mengganti domain

Ubah `routes[].pattern` dan `vars.APP_URL` di `wrangler.jsonc`, kemudian deploy ulang. Data dan source code tidak perlu dipindahkan.

Dokumentasi lengkap tersedia di folder `docs/`.