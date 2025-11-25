# 🚀 GTA SAMP UCP Discord Bot  
**Version:** `v1.0.0`  

Bot Discord berbasis **Node.js (Discord.js)** yang digunakan untuk proses registrasi dan manajemen akun **UCP GTA SAMP** langsung melalui Discord. Bot ini mempermudah player dan admin dalam melakukan berbagai aksi tanpa harus membuka panel UCP.

---

## ✨ Fitur Utama

### 📝 1. Register Akun UCP
- Membuat akun UCP langsung dari Discord.  
- Validasi input (username, password, email, dll).  
- Data tersimpan ke database server.

### 🔍 2. Cek Akun UCP
- Cek status akun berdasarkan username.  
- Menampilkan info seperti email, level, status akun, dan lainnya.

### 🔑 3. Reset Password
- Admin dapat mereset password player.  
- Password baru dikirim secara otomatis via DM / sesuai konfigurasi.

### 🎖️ 4. Referral Role
- Sistem referral otomatis.  
- Member dengan jumlah referal tertentu akan diberi role spesial.

### ⭐ 5. Set VIP
- Admin dapat memberikan status VIP pada player.  
- Mendukung level VIP & durasi VIP.

### 📢 6. Pengumuman
- Command untuk mengirim pengumuman ke channel tertentu.  
- Mendukung embed message.

---

## 🛠️ Instalasi

```bash
git clone <repo-kamu>
cd <nama-folder>
npm install
```

---

## ⚙️ Konfigurasi

Edit file `.env` sesuai konfigurasi bot kamu:

```
TOKEN=DISCORD_BOT_TOKEN
DB_HOST=localhost
DB_USER=root
DB_PASS=password
DB_NAME=ucp_database
GUILD_ID=ID_SERVER
```

---

## ▶️ Menjalankan Bot

```bash
npm run start
```

Atau:

```bash
node index.js
```

---

## 🏷️ Release Tag

Repo ini menggunakan versi **`v1.0.0`** sebagai rilis awal.  
Pastikan setiap update besar diberi tag:

```bash
git tag v1.0.0
git push origin v1.0.0
```

---

## 🤝 Kontribusi

Pull request sangat diterima.  
Silakan buat issue untuk bug, request fitur, atau peningkatan performa.

---

## 📄 Lisensi

Project ini menggunakan lisensi **MIT**.

---

## 💬 Kontak

Jika perlu bantuan atau ingin berdiskusi:  
**Discord:** (isi dengan username kamu)
