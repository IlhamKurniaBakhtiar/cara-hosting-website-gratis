# 🌐 Panduan Hosting Website Gratis di InfinityFree

Panduan ini menjelaskan langkah demi langkah cara meng-hosting website Anda secara **gratis** menggunakan layanan [InfinityFree](https://www.infinityfree.net/).  
Cocok untuk project sederhana, portofolio, atau belajar dasar-dasar web hosting.

---

## ✨ Fitur InfinityFree

- Hosting **100% gratis** tanpa iklan bawaan.
- Mendukung **subdomain gratis** atau **custom domain**.
- Mendukung **PHP & MySQL**.
- Gratis **SSL (https)** untuk domain Anda.

---

## 🛠️ Prasyarat

- Akun email aktif.
- File website (mis. `index.html`, `style.css`, dll).
- (Opsional) Domain sendiri jika tidak ingin memakai subdomain gratis.
- FTP Client (contoh: [FileZilla](https://filezilla-project.org/)) **atau** gunakan File Manager bawaan InfinityFree.

---

## 🚀 Langkah-langkah Hosting

### 1. Buat Akun InfinityFree

1. Kunjungi [halaman pendaftaran](https://www.infinityfree.net/).
2. Masukkan email & password untuk mendaftar.
3. Verifikasi email Anda jika diminta.

---

### 2. Buat Hosting Account

1. Login ke **Client Area** → klik **Create Account**.
2. Pilih salah satu opsi:
   - **Subdomain gratis** (contoh: `namasitus.epizy.com`).
   - **Custom domain** (gunakan domain milik Anda sendiri).

📌 Jika menggunakan custom domain:

- Anda bisa mengganti **nameserver** domain ke nameserver InfinityFree, **atau**
- Gunakan **CNAME verification** jika tidak ingin mengubah nameserver.

---

### 3. Upload File Website

Ada 2 cara:

**Opsi A — Via FTP (FileZilla)**

1. Buka FileZilla.
2. Masukkan **FTP host, username, password** (lihat di Client Area).
3. Hubungkan, lalu upload semua file ke folder `/htdocs`.

**Opsi B — Via File Manager**

1. Buka **Control Panel** → **File Manager**.
2. Upload file ke folder `/htdocs`.

> Pastikan file utama bernama `index.html` atau `index.php`.

---

### 4. (Opsional) Setup Database

Jika website Anda membutuhkan database:

1. Buat database di **Control Panel → MySQL Databases**.
2. Catat host, nama DB, user, dan password.
3. Import database (.sql) lewat **phpMyAdmin**.
4. Update file konfigurasi (mis. `config.php`) agar sesuai dengan credensial baru.

---

### 5. Uji Website

- Akses URL subdomain/domain Anda di browser.
- Jika belum tampil:
  - Cek apakah file sudah di `/htdocs`.
  - Tunggu proses **DNS propagation** (24–48 jam untuk custom domain).
  - Cek error log di Control Panel.

---

berlanjut wkwk
