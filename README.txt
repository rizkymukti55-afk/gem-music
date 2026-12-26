GEM MUSIC V1 - STARTER WEBSITE

ISI ZIP
- index.html: halaman utama
- style.css: desain responsif
- app.js: pencarian katalog dan audio player

DEPLOY KE VERCEL
1. Ekstrak ZIP ini.
2. Buka https://vercel.com/new atau Vercel Dashboard.
3. Untuk deploy dari Git, upload folder ini ke repository GitHub lalu import ke Vercel.
   Alternatif: gunakan fitur deploy static project yang tersedia pada akun Vercel.
4. Framework preset: Other. Build command dikosongkan; Output Directory: .
5. Setelah deploy, buka domain hasil deployment.

AKTIFKAN KATALOG MUSIK
1. Daftar sebagai developer di https://developer.jamendo.com/
2. Buat aplikasi dan ambil Client ID.
3. Buka GEM MUSIC, tekan ikon roda gigi, masukkan Client ID, lalu simpan.
4. Cari lagu atau pilih kategori. Katalog dan pemutaran mengikuti API, ketersediaan, serta lisensi Jamendo.

CATATAN
- Ini starter V1 berbasis static HTML/CSS/JS agar sederhana untuk deploy.
- Client ID disimpan di browser (localStorage), bukan database server.
- Jangan masukkan secret/private API key ke browser.
- Lagu komersial populer tidak otomatis tersedia. Gunakan sumber yang memberi izin streaming dan patuhi lisensi.
- Tombol/fitur Telegram Web App sudah disiapkan secara dasar; pengaturan bot dan URL Mini App dilakukan setelah website online.
- Belum ada login, database Supabase, panel admin server, atau upload audio. Itu tahap berikutnya.
