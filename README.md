# IAS Academy

Website pembelajaran astronomi komunitas IAS dengan tema Dark Space.

## Fitur versi awal
- Materi pengantar enam bidang astronomi
- Kuis pilihan ganda dengan penilaian otomatis
- Simulasi jarak dan waktu tempuh cahaya
- Refleksi pembelajaran
- Progres modul dan riwayat kuis
- Panel pengajar demo untuk pengumuman lokal

## Publikasi ke GitHub Pages
1. Buat repository baru bernama `ias-academy` di GitHub.
2. Unggah `index.html`, `script.js`, dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu tekan **Save**.
6. Tunggu proses publikasi. URL biasanya berbentuk `https://USERNAME.github.io/ias-academy/`.

## Catatan penting
Versi ini tidak memiliki login, database online, atau sinkronisasi antaranggota. Data disimpan di localStorage browser masing-masing. Panel pengajar bukan sistem admin yang aman; jangan masukkan data pribadi atau rahasia. Untuk sistem anggota dan nilai bersama, tahap berikutnya perlu backend/database serta autentikasi dan aturan akses.

## Mengedit materi
Buka `script.js`, lalu ubah array `lessons`. Setiap materi memiliki `id`, `icon`, `title`, `desc`, `level`, dan `body`.
