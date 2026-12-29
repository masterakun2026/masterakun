# PENYIMPANAN KATA SANDI

Password manager pribadi dengan satu file HTML frontend untuk GitHub Pages, satu file Google Apps Script (`Code.gs`) sebagai backend, Google Sheets sebagai database, dan salinan cadangan Google Drive.

## Fitur

- Login menggunakan NIK 16 digit dan kata sandi pemilik.
- Kata sandi minimal 16 karakter, diproses dengan PBKDF2-SHA-256 (310.000 iterasi) di browser. Login mengirim bukti HMAC, bukan kata sandi; NIK hanya dikirim pada body HTTPS, tidak pada URL.
- AES-256-GCM di browser; kata sandi login yang sama menjadi kunci pembuka vault. Kunci turunan tidak dikirim/disimpan.
- CRUD, kategori, pencarian, reveal sementara, salin, generator kata sandi, dan impor CSV dengan pratinjau serta deteksi duplikat.
- Sinkronisasi otomatis dan manual, deteksi perubahan spreadsheet, serta penolakan konflik revision.
- Backup spreadsheet terenkripsi ke Drive secara manual.
- Kunci otomatis setelah lima menit tidak aktif.

## Struktur proyek

```text
.
├── index.html
└── apps-script/
    └── Code.gs
```

`README.md` hanya dokumentasi. CSS, JavaScript, dan URL konfigurasi frontend sudah berada di `index.html`; backend hanya memerlukan `Code.gs`. Apps Script membuat manifest otomatis saat proyek dibuat.

## Dua jalur akses, satu data

| Jalur | Cara membuka | Penyimpanan |
|---|---|---|
| Website publik | URL GitHub Pages, misalnya `https://USERNAME.github.io/NAMA-REPO/` | Apps Script yang sama → Google Sheets yang sama |
| Developer lokal | Sajikan `index.html` melalui `http://localhost` pada komputer developer | Apps Script yang sama → Google Sheets yang sama |

Kedua jalur membaca URL Apps Script yang sama dari `index.html`, jadi perubahan entri yang disimpan dari salah satunya akan muncul pada jalur lain saat sinkronisasi berikutnya. Website melakukan sinkronisasi otomatis setiap 60 detik; tekan tombol **Sinkronkan** untuk mengambil perubahan langsung. Gunakan NIK/kata sandi vault yang sama di kedua jalur.

Mode developer lokal ditujukan untuk komputer pemilik/developer saja. Login NIK tetap berlaku; mode lokal bukan bypass autentikasi atau otorisasi. Jangan mengubah URL Apps Script di salinan lokal menjadi endpoint atau spreadsheet yang berbeda jika ingin datanya tetap sama.

## 1. Siapkan Google Sheets dan Apps Script

1. Buat spreadsheet Google privat untuk vault dan salin ID dari URL: `https://docs.google.com/spreadsheets/d/ID_SPREADSHEET/edit`.
2. Dari spreadsheet pilih **Extensions → Apps Script**. Ganti isi `Code.gs` dengan file [`apps-script/Code.gs`](./apps-script/Code.gs). Tidak perlu menambahkan file HTML/GS lain.
3. Pada objek `CONFIG` di `Code.gs`, atur `SPREADSHEET_ID` dan opsional `BACKUP_FOLDER_ID`. Jangan mengisi NIK atau kata sandi ke source code.
4. Simpan, pilih fungsi `setupVault`, tekan **Run**, lalu setujui izin Sheets dan Drive. Fungsi membuat tab `Vault` dan `Settings`.
5. Muat ulang spreadsheet. Buka menu **Keamanan Vault → Atur login NIK dan kata sandi**. Form pengaturan kredensial sudah disertakan langsung di `Code.gs`; masukkan NIK pemilik dan kata sandi minimal 16 karakter yang kuat dan unik.
6. Kredensial hanya bisa dikonfigurasi sekali. NIK disimpan sebagai HMAC digest dengan pepper rahasia di Script Properties, verifier kata sandi PBKDF2 disimpan di Script Properties, dan kata sandi asli tidak disimpan. Jangan hapus/reset Script Properties: kehilangan verifier atau kata sandi berarti vault tidak bisa dibuka.
7. Deploy **Deploy → New deployment → Web app** dengan **Execute as: Me** dan **Who has access: Anyone**, setujui izin, lalu salin URL `/exec`. Endpoint memang publik agar GitHub Pages dapat menjangkaunya; operasi vault memerlukan sesi hasil bukti kata sandi yang benar dan pembatasan percobaan.
8. Setelah mengubah Apps Script, pilih **Deploy → Manage deployments → Edit → New version → Deploy**.

## 2. Konfigurasi frontend

Di `index.html`, cari blok konfigurasi JavaScript dan isi URL deployment:

```js
window.PASSWORD_VAULT_CONFIG = {
  appsScriptUrl: "https://script.google.com/macros/s/ID_DEPLOYMENT/exec"
};
```

Konfigurasi ini sudah berada di dalam HTML, jadi tidak ada file `config.js` terpisah. Letakkan URL deployment yang sama pada file `index.html` yang di-host di GitHub Pages dan file lokal developer. Tidak ada Google OAuth Client ID yang diperlukan untuk login aplikasi. Google Sheets/Drive tetap digunakan oleh backend Apps Script.

## 3. Deploy ke GitHub Pages

1. Unggah `index.html` ke repository GitHub. Simpan `Code.gs` sebagai source backend untuk disalin ke Apps Script; file `.gs` tidak dijalankan oleh GitHub Pages.
2. Di repository, buka **Settings → Pages**, pilih branch dan folder root (`/`), lalu simpan.
3. Tunggu penerbitan dan buka alamat GitHub Pages melalui HTTPS. Web Crypto dan clipboard memerlukan secure context.
4. Untuk jalur lokal developer, simpan/unduh `index.html` yang memiliki URL Apps Script yang sama dengan versi GitHub, buka PowerShell pada folder file tersebut, jalankan `py -m http.server 8000 --bind 127.0.0.1`, lalu buka `http://localhost:8000/`. Jika Python launcher tidak tersedia, gunakan extension VS Code **Live Server** dan batasi agar hanya listen di localhost. Aplikasi mengenali `localhost` sebagai mode developer.
5. Jangan klik dua kali `index.html` atau membukanya sebagai `file://`: browser memblokir fitur Web Crypto yang dibutuhkan enkripsi. Jalankan hanya lewat localhost/HTTPS.
6. Penyimpanan data vault dari lokal dan GitHub tersinkron karena kedua halaman memanggil deployment Apps Script dan spreadsheet yang sama. Sinkronisasi otomatis berlangsung tiap 60 detik; gunakan tombol sinkronisasi untuk memperbarui tampilan segera.
7. Perubahan pada **data vault** tersimpan terpusat. Perubahan pada **source code HTML** di komputer lokal tidak otomatis memperbarui website GitHub Pages—commit/push `index.html` ke repository, lalu tunggu GitHub Pages menerbitkannya.

## 4. Login dan penggunaan

1. Masukkan NIK pemilik 16 digit dan kata sandi yang dikonfigurasi lewat menu keamanan spreadsheet.
2. Kata sandi yang sama membuka enkripsi AES-256-GCM. Entri pertama membuat salt vault secara otomatis.
3. Tambahkan kredensial, impor CSV, atau gunakan generator. Data rahasia dienkripsi di browser sebelum dikirim ke Sheets.
4. Sinkronisasi berjalan otomatis setiap 60 detik saat vault terbuka. Perubahan spreadsheet terdeteksi ketika sinkronisasi berjalan; konflik revision ditolak.
5. Pilih **Keluar & Kunci** untuk mengakhiri sesi. Vault terkunci otomatis setelah lima menit tidak aktif.

**Jangan mengganti kata sandi atau menghapus konfigurasi autentikasi.** Kata sandi login juga merupakan satu-satunya kunci untuk mendekripsi vault; tidak ada reset atau pemulihan frasa. Buat dan simpan salinan kata sandi dengan aman sebelum mulai menyimpan data.

## Privasi dan keamanan NIK

- NIK adalah data pribadi sensitif. Pastikan spreadsheet, project Apps Script, dan akun Google pemilik tidak dibagikan kepada orang lain.
- NIK dikirim melalui body HTTPS ke Apps Script untuk diverifikasi, tidak dimasukkan ke URL atau log aplikasi. Backend menyimpan HMAC digest NIK dan pepper privat di Script Properties, bukan NIK mentah.
- Kata sandi diproses menggunakan PBKDF2 di browser. Backend hanya menerima proof HMAC yang terikat ke nonce sekali pakai; kata sandi dan kunci enkripsi tidak dikirim.
- Pembatasan login berlaku maksimum lima percobaan per NIK dalam 15 menit. Ini bukan pengganti keamanan akun Google dan perlindungan perangkat.
- Tab `Vault` menyimpan ID, IV, ciphertext, dan timestamp saja. Jangan menulis plaintext atau mengedit ciphertext manual.
- Kunci enkripsi disimpan sementara dalam memori saat vault terbuka. Gunakan perangkat dan browser terpercaya, HTTPS, serta logout setelah selesai.

## Import Google Password Manager

Ekspor CSV secara manual dari Google Password Manager lalu gunakan **Import Password**. Aplikasi tidak mengambil data lewat OAuth. File dibaca lokal di browser, dibatasi 2 MB dan 1.000 entri; kolom `name`/`website`, `username`/`email`, dan `password` wajib. Tinjau pratinjau, pilih apakah duplikat website+username dilewati, kemudian konfirmasi. Kata sandi disamarkan pada pratinjau; hapus CSV ekspor dari perangkat setelah selesai.

## Sinkronisasi dan konflik

Apps Script memvalidasi sesi, struktur ciphertext, IV, ID, revision, dan ukuran data. Pembacaan lintas-origin memakai JSONP dengan callback tetap; mutasi memakai POST `no-cors`. Rahasia autentikasi tidak dimasukkan ke URL. Perubahan manual pada Sheets dapat terdeteksi, tetapi ciphertext yang dimodifikasi tidak dapat dibuka kecuali tetap lolos autentikasi AES-GCM. Gunakan aplikasi untuk pengubahan data.

## Backup dan pemulihan

1. Sinkronkan vault, lalu buka **Sinkronisasi Google → Buat backup sekarang**.
2. Apps Script membuat salinan spreadsheet terenkripsi di folder Drive cadangan (atau My Drive pemilik jika ID folder kosong). Pastikan folder bersifat privat.
3. Untuk memulihkan, ambil ID spreadsheet backup, ubah `SPREADSHEET_ID` pada `Code.gs`, jalankan `setupVault()`, lalu deploy versi baru jika diperlukan.
4. Uji login dan dekripsi dengan kata sandi yang sama sebelum menghapus spreadsheet lama. Backup tidak dapat memulihkan kata sandi yang hilang.

## Batas operasional

- Backend membatasi vault hingga 2.000 entri, impor 1.000 entri per batch, dan ciphertext 8.000 karakter per entri.
- Login NIK/kata sandi menggantikan Google OAuth untuk autentikasi aplikasi. Izin pemilik Google tetap diperlukan untuk mengelola spreadsheet dan Apps Script.
- Kuota Google Apps Script, kebijakan akses spreadsheet, dan koneksi jaringan memengaruhi ketersediaan layanan.
