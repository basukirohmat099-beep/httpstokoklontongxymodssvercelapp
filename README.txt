# SC ORDER LYANZ — Netlify-ready

## Upload paling gampang
1. Buka https://app.netlify.com/drop
2. Pilih atau upload ZIP ini (atau ekstrak lalu upload folder hasil ekstrak).
3. Tunggu sampai Netlify memberikan alamat berakhiran `netlify.app`.

## Catatan
- Ini versi website statis untuk preview/deploy sederhana.
- Daftar produk diatur melalui `products.json`; saat ini kosong karena ZIP bot sumber tidak menyertakan `data/database.json`.
- Ganti username Telegram di `site-config.json` jika diperlukan.
- Versi ini tidak tersambung otomatis ke database bot. Untuk sinkronisasi otomatis dan proses pesanan penuh, tetap perlu backend Node.js.
