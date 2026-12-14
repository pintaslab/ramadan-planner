# Panduan Pemasangan Ramadan Planner 2027

Alamat aplikasi: **https://ramadan.pintaslab.my.id**
Pengalihan: **https://ramadhan.pintaslab.my.id** (repo terpisah `ramadhan-redirect`)

Urutan pengerjaan: **A → B → C → D**. Bagian B menghasilkan Client ID yang dipakai di A dan C, jadi boleh dikerjakan lebih dulu.

---

## Isi repo

| File | Fungsi |
|---|---|
| `index.html` | Aplikasi planner (semua fitur, tema, PDF, akun) |
| `config.js` | Pengaturan: Client ID Google, URL server lisensi, link beli |
| `CNAME` | Domain kustom `ramadan.pintaslab.my.id` |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Supaya bisa "Tambahkan ke layar utama" di HP seperti aplikasi |
| `.nojekyll` | Agar GitHub Pages menyajikan file apa adanya |
| `apps-script/Code.gs` | Kode server lisensi (ditempel ke Apps Script, **tidak** wajib diunggah ke GitHub) |

> Selama `GOOGLE_CLIENT_ID` atau `LICENSE_API` di `config.js` masih kosong, aplikasi berjalan dalam **mode uji coba** tanpa login. Ini berguna untuk mengecek tampilan sebelum semuanya tersambung.

---

## A. Google Sheet + server lisensi (Apps Script)

1. Masuk dengan akun admin Pintaslab, lalu buat Google Sheet baru, misalnya **"Lisensi Ramadan Planner"**.
2. Buka **Ekstensi → Apps Script**. Hapus isi bawaan, lalu tempel seluruh isi `apps-script/Code.gs`.
3. Di bagian atas kode, isi `GOOGLE_CLIENT_ID` dengan Client ID dari langkah B. Klik **Simpan**.
4. Kembali ke Sheet dan muat ulang halamannya. Akan muncul menu **Pintaslab**:
   - **Siapkan sheet Lisensi**: membuat sheet dan judul kolom.
   - **Buat kode lisensi baru…**: membuat kode dengan format `PL-RMD-XXXX-XXXX`, sebanyak yang Anda minta.
   Saat pertama dijalankan, Google akan meminta izin. Pilih akun Anda → Lanjutan → Buka (tidak aman) → Izinkan. Ini normal karena script buatan sendiri.
5. Di Apps Script klik **Terapkan → Deployment baru**:
   - Jenis: **Aplikasi web**
   - Jalankan sebagai: **Saya**
   - Yang memiliki akses: **Siapa saja**
6. Salin **URL aplikasi web** (berakhiran `/exec`) ke `config.js` di bagian `LICENSE_API`.

> Setiap kali `Code.gs` diubah: **Terapkan → Kelola deployment → ikon pensil → Versi: Versi baru → Terapkan**. Dengan cara ini URL-nya tetap sama.

### Kolom sheet "Lisensi"

| Kolom | Isi |
|---|---|
| A Kode | Kode lisensi. Dibuat otomatis lewat menu |
| B Email | Terisi otomatis saat pembeli mengaktifkan kode |
| C Paket | Basic / Lengkap / Premium / Keluarga |
| D Status | **Aktif** atau **Nonaktif**. Ubah ke Nonaktif untuk memblokir |
| E Tanggal Aktivasi | Otomatis |
| F Berlaku Sampai | Isi teks (mis. "Edisi Ramadan 1448 H") agar tidak kedaluwarsa, atau isi tanggal agar berakhir |
| G Perangkat HP / H Perangkat PC | Otomatis. **Kosongkan sel** untuk mereset perangkat pembeli |
| I Terakhir Aktif | Otomatis, diperbarui setiap aplikasi dibuka |

---

## B. Login Google (Google Cloud)

Bisa memakai project yang sama dengan dashboard ROAS, atau membuat project baru.

1. Buka **console.cloud.google.com**, lalu pilih project.
2. **API dan Layanan → Library**, cari **Google Drive API**, lalu klik **Aktifkan**.
3. **Google Auth Platform → Branding**: isi nama aplikasi "Ramadan Planner", email dukungan, logo (opsional), dan di **Domain yang diizinkan** tambahkan `pintaslab.my.id`.
4. **Google Auth Platform → Data Access → Tambahkan cakupan**:
   - `openid`, `.../auth/userinfo.email`, `.../auth/userinfo.profile`
   - `.../auth/drive.appdata` (hanya folder data milik aplikasi ini, tidak bisa membaca file lain pembeli)
5. **Google Auth Platform → Clients → Buat klien → Aplikasi web**:
   - **Asal JavaScript yang diizinkan**: `https://ramadan.pintaslab.my.id`
     (tambahkan juga `http://localhost:8080` kalau ingin mencoba di komputer)
   - URI pengalihan: **tidak perlu** diisi
6. Salin **Client ID** ke dua tempat: `config.js` (`GOOGLE_CLIENT_ID`) dan `Code.gs` (`GOOGLE_CLIENT_ID`). Setelah mengubah `Code.gs`, buat versi deployment baru seperti catatan di bagian A.
7. **Google Auth Platform → Audience**:
   - Selama status masih **Testing**, hanya email yang dimasukkan sebagai *test user* yang bisa login. Cocok untuk uji coba.
   - Sebelum mulai berjualan, klik **Publish app → In production**.
   - Setahu saya cakupan `drive.appdata` termasuk kategori non-sensitif, jadi proses verifikasinya ringan. Tetap cek label cakupan di halaman Data Access. Kalau Google meminta verifikasi, ikuti langkah yang ditampilkan.

---

## C. GitHub Pages + subdomain

1. Buat repo baru, misalnya **`ramadan-planner`**, di akun **pintaslab** dengan status Public.
2. Unggah semua file **kecuali** folder `apps-script` (folder itu boleh ikut diunggah, tapi tidak diperlukan).
3. **Settings → Pages**: Source *Deploy from a branch*, branch `main`, folder `/ (root)`. Custom domain akan terbaca dari file `CNAME`.
4. Di pengelola DNS `pintaslab.my.id`, tambahkan:

   | Type | Name | Value |
   |---|---|---|
   | CNAME | `ramadan` | `pintaslab.github.io` |
   | CNAME | `ramadhan` | `pintaslab.github.io` (untuk repo pengalihan) |

5. Tunggu DNS aktif, lalu centang **Enforce HTTPS** di Settings → Pages.

---

## D. Uji coba sebelum jualan

1. Buat 1–2 kode lewat menu **Pintaslab → Buat kode lisensi baru…**
2. Buka `https://ramadan.pintaslab.my.id`, klik **Masuk dengan Google**, lalu masukkan kode.
3. Pastikan di Sheet: kolom Email, Tanggal Aktivasi, dan Perangkat HP/PC sudah terisi.
4. Coba isi planner, lalu buka **Akun → Sinkronkan sekarang**. Login di perangkat kedua dengan email yang sama, maka isian akan ikut termuat.
5. Coba **Akun → Perangkat → Lepas**, lalu buka lagi di perangkat itu. Pengguna akan diminta login ulang.
6. Coba **Unduh PDF** dengan beberapa tema.

---

## Alur penjualan

1. Pembeli membayar di Lynk.id / Mayar / Shopee.
2. Admin mengirim **satu kode** yang kolom Email-nya masih kosong, bersama link `ramadan.pintaslab.my.id`.
3. Pembeli login Google dan mengaktifkan kode. Sejak itu kode terkunci ke email pembeli.

### Tugas admin yang sering dilakukan

- **Pembeli ganti HP dan tidak bisa masuk:** kosongkan kolom G (HP) atau H (PC) di baris pembeli.
- **Blokir lisensi** (misalnya refund atau penyalahgunaan): ubah Status menjadi **Nonaktif**.
- **Pindah email:** kosongkan kolom Email dan Perangkat, lalu minta pembeli mengaktifkan ulang dengan email baru.

---

## Catatan teknis

- Isian planner tersimpan di **browser perangkat** dan di **folder data aplikasi di Google Drive pembeli** (tersembunyi, tidak memakan ruang file biasa). Server lisensi **tidak** menyimpan isian planner.
- Sinkronisasi memakai versi yang **paling baru disimpan**. Kalau dua perangkat mengisi bersamaan saat offline, yang terakhir tersinkron yang dipakai.
- Lisensi dicek ulang setiap aplikasi dibuka saat online. Kalau offline, aplikasi tetap bisa dipakai.
- Akses Google berlaku sekitar 1 jam. Setelah itu sinkron otomatis berhenti, dan pembeli cukup mengetuk **Sinkronkan sekarang** untuk menyambung ulang.

Developed by Pintaslab · https://pintaslab.my.id/
