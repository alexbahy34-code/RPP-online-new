# 📱 Panduan Fix Masalah Mobile

## 🔧 Solusi untuk "Tidak Terbaca di HP"

### **Solusi 1: Clear Cache HP (Paling Sering Berhasil)**

#### Android (Chrome):
1. Buka Chrome
2. Tekan titik tiga (⋮) di pojok kanan atas
3. **Settings** → **Privacy**
4. **Clear browsing data**
5. Centang **"Cached images and files"**
6. Pilih time range: **"All time"**
7. Klik **"Clear data"**
8. Restart Chrome
9. Buka website lagi

#### Android (Browser Lain):
1. Settings → Apps → [Nama Browser]
2. Storage → **Clear Cache**
3. Restart browser

#### iOS (Safari):
1. Settings → Safari
2. **Clear History and Website Data**
3. Confirm
4. Restart Safari

#### Cara Cepat (Semua Browser):
**Gunakan Mode Incognito/Private:**
- Chrome: New Incognito Tab
- Safari: Private Browsing
- Firefox: Private Tab

Kemudian buka: `https://alexbahy34-code.github.io/rpp-digital-hub/`

---

### **Solusi 2: Hard Refresh di HP**

#### Android Chrome:
1. Buka website
2. Tekan titik tiga (⋮)
3. Pilih **"Settings"**
4. Scroll ke bawah
5. Pilih **"Site settings"**
6. Cari website Anda
7. **Clear & reset**

#### iOS Safari:
1. Buka Settings → Safari
2. Advanced → Website Data
3. Cari website Anda
4. Swipe left → Delete

---

### **Solusi 3: Verifikasi File di GitHub**

1. **Buka GitHub di laptop:**
   - `https://github.com/alexbahy34-code/rpp-digital-hub`

2. **Klik file `index.html`**

3. **Cek ukuran file:**
   - Harus sekitar **65-70 KB**
   - Jika kurang dari 10 KB = file tidak lengkap

4. **Cek isi file:**
   - Klik **"Raw"**
   - Scroll ke bawah
   - Pastikan ada banyak kode JavaScript
   - Pastikan ada `<script>` tag di bawah

5. **Jika file tidak lengkap:**
   - Download file baru dari Claude
   - Upload ulang dengan cara yang benar

---

### **Solusi 4: Force Rebuild GitHub Pages**

1. **Buka repository GitHub**

2. **Klik tab "Actions"**

3. **Lihat workflow terakhir:**
   - ✅ Hijau = Berhasil
   - ⏳ Kuning = Sedang proses
   - ❌ Merah = Gagal

4. **Jika masih kuning/merah:**
   - Tunggu 5-10 menit
   - Coba lagi

5. **Force rebuild (jika perlu):**
   - Edit file `README.md`
   - Tambahkan spasi di akhir
   - Commit changes
   - Ini akan trigger rebuild

---

### **Solusi 5: Test URL Alternatif**

Coba akses dengan URL lengkap:

```
https://alexbahy34-code.github.io/rpp-digital-hub/index.html
```

Jika ini bekerja tapi URL tanpa `index.html` tidak bekerja, maka ada masalah dengan redirect.

---

### **Solusi 6: Update File dengan Perbaikan Mobile**

File `index.html` yang baru sudah diperbaiki dengan:
- ✅ Meta viewport yang lebih baik
- ✅ CSS responsive lebih lengkap
- ✅ Media queries untuk layar kecil (480px)
- ✅ Touch-friendly buttons
- ✅ Scrollable tabs di mobile

**Cara Update:**

1. **Download file baru** dari link Claude
2. **Upload ke GitHub** (replace file lama)
3. **Commit changes**
4. **Tunggu 2-3 menit**
5. **Clear cache HP**
6. **Test lagi**

---

## ✅ Checklist Troubleshooting

Coba solusi ini secara berurutan:

- [ ] **Solusi 1:** Clear cache browser HP
- [ ] **Solusi 1b:** Gunakan mode incognito
- [ ] **Solusi 2:** Hard refresh di HP
- [ ] **Solusi 3:** Verifikasi file di GitHub (ukuran & isi)
- [ ] **Solusi 4:** Cek GitHub Actions (build status)
- [ ] **Solusi 5:** Test URL alternatif
- [ ] **Solusi 6:** Upload file baru dengan perbaikan mobile

---

## 🆘 Jika Masih Tidak Berhasil

### **Test di Browser Berbeda:**
1. Chrome di HP
2. Safari di iPhone
3. Firefox di Android
4. Browser bawaan HP

Jika bekerja di satu browser tapi tidak di browser lain = masalah cache browser tertentu.

### **Test di HP Lain:**
Jika bekerja di HP lain tapi tidak di HP Anda = masalah cache/settings HP Anda.

### **Cek Koneksi Internet:**
- Pastikan koneksi internet HP stabil
- Coba pakai WiFi dan mobile data
- Test buka website lain (google.com)

### **Screenshot Error:**
Jika ada error message, screenshot dan kirim ke Tim Kurikulum.

---

## 📞 Kontak Support

Jika masih tidak berhasil setelah semua solusi di atas:

**Tim Kurikulum:**
- 📱 0812-4985-5174
- 📱 0823-3011-3325
- 📱 0821-8708-0877
- 📱 0812-4889-6810
- 📱 0812-4830-4840

**Kirim informasi berikut:**
1. Model HP & OS (Android/iOS)
2. Browser yang digunakan
3. Screenshot error (jika ada)
4. Sudah coba solusi mana saja

---

## 💡 Catatan Penting

**Website sudah mobile-friendly!** Jika tidak terbaca di HP, 99% masalahnya adalah **cache browser** atau **GitHub Pages belum rebuild**.

**Solusi tercepat:** Mode incognito + tunggu 5 menit setelah upload.

**Paling aman:** Clear cache + tunggu 10 menit + hard refresh.
