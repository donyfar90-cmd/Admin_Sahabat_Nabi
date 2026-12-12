# Admin Sahabat Nabiku

Aplikasi Android & Web admin terpisah untuk mengelola kode aktivasi sekali pakai aplikasi **Sahabat Nabiku** melalui Cloudflare Worker (`https://sahabat-nabiku-auth.kolekmsj.workers.dev`).

## Fitur Utama
- **Generate Kode Otomatis & Manual:** Membuat 1–100 kode unik sekaligus dengan prefix kustom, atau mengetik kode manual per pembeli.
- **Simpan Langsung ke Cloudflare KV:** Mengirim daftar kode baru ke endpoint `/api/admin/create-codes` menggunakan `ADMIN_SECRET`.
- **Monitoring Real-time:** Memantau total kode, jumlah tersedia, jumlah terpakai, ID perangkat penerima (`usedByDeviceId`), dan waktu aktivasi (`usedAt`) dari `/api/admin/status`.
- **Bagikan Cepat ke WhatsApp & Salin:** Salin satu kode atau seluruh daftar kode, atau langsung kirim pesan aktivasi ke pembeli via WhatsApp (`wa.me`).
- **Export CSV:** Unduh rekap seluruh status kode ke format `.csv`.

## Cara Build APK Otomatis di GitHub
1. Ekstrak file ZIP ini.
2. Buat repository GitHub baru, misalnya `sahabat-nabiku-admin`.
3. Unggah seluruh isi folder `Sahabat-Nabiku-Admin` ke repository tersebut.
4. Buka tab **Actions** > pilih **Build Admin Sahabat Nabiku APK** > klik **Run workflow**.
5. Setelah selesai, unduh artifact `Admin-Sahabat-Nabiku-APK` dan pasang `Admin-Sahabat-Nabiku.apk` di HP Android.
