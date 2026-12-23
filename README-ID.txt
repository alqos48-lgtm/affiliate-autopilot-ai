AFFILIATE AUTOPILOT AI V2 — PANDUAN ANDROID

FILE
- index.html: aplikasi lengkap (HTML/CSS/JavaScript)
- manifest.json: metadata PWA
- sw.js: cache offline
- icon.svg: ikon aplikasi

INSTALASI DI ANDROID
1. Ekstrak ZIP.
2. Upload ke hosting statis HTTPS (contoh GitHub Pages atau hosting web statis pilihan Anda). Upload SEMUA file dalam folder yang sama.
3. Buka URL HTTPS di Chrome Android.
4. Tekan menu ⋮ > Install app / Tambahkan ke layar utama.
5. Jalankan ikon Affiliate Autopilot AI V2.

UJI COBA LOKAL
Buka index.html untuk mencoba fitur di browser. Instalasi PWA dan service worker memerlukan HTTPS atau localhost.

FITUR GRATIS
- Produk dan link affiliate manual.
- Caption template dan hashtag.
- Poster Maker berbasis Canvas, foto dari galeri HP, tiga ukuran Feed/Story, ekspor PNG.
- Approval, kalender catatan, share sheet Android.
- Laporan manual dan backup/restore JSON.
- Database localStorage.

AI API OPSIONAL
Aplikasi hanya mengirim permintaan ke URL proxy yang Anda masukkan pada Pengaturan. Jangan pernah menaruh API key provider pada HTML, JavaScript, atau browser. Bangun backend/proxy sendiri yang menyimpan API key di environment variable, menerapkan autentikasi/rate limit, dan mengembalikan JSON seperti:
{"caption":"Teks caption...","hashtags":"#tag1 #tag2"}
Payload yang dikirim oleh browser berisi task, model, product, style, audience, hook, language, disclosure.
Endpoint harus menerima POST JSON dan menangani task "affiliate_caption". Task "healthcheck" boleh ditangani untuk uji koneksi.
Jangan memakai endpoint publik tidak dikenal. Biaya AI mengikuti provider dan penggunaan.

BATASAN
- Shopee product data harus dimasukkan dari sumber/fitur yang diizinkan. Tidak ada scraping atau bot login.
- Aplikasi tidak meminta password Shopee/Instagram.
- Instagram tidak otomatis diposting pada V2. Share sheet hanya membantu memindahkan teks; pengguna tetap memeriksa dan menerbitkan sendiri.
- Jadwal hanya dicatat; aplikasi PWA tidak menjamin background posting/notifikasi saat HP terkunci.
- Data lokal di browser; ekspor backup rutin. Belum ada cloud sync.
- Pastikan gambar boleh digunakan, harga/discount akurat, klaim tidak berlebihan, dan disclosure affiliate jelas.

CARA PAKAI
1. Produk > masukkan nama, link affiliate, fakta/keunggulan, harga.
2. Content Studio > pilih produk > buat caption gratis atau AI API.
3. Upload foto produk > pilih format > isi headline > Buat poster > Simpan PNG.
4. Simpan konten untuk persetujuan.
5. Approval Center > periksa dan setujui.
6. Content Planner > atur jadwal > Bagikan ketika waktunya tiba.
7. Laporan > masukkan data dari dashboard Shopee Affiliate.
8. Pengaturan > Ekspor backup secara berkala.

Catatan: poster yang dibuat adalah desain promosi orisinal berbasis foto yang Anda unggah, bukan foto produk resmi otomatis dari Shopee.
