# ForgetMeNot-Password-Generator-Project
"The only password you need to remember is the one to open ForgetMeNot" - Rania

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-orange)
![License](https://img.shields.io/badge/License-MIT-green)

**ForgetMeNot Password Generator** adalah alat generasi password canggih dengan antarmuka grafis interaktif, dirancang khusus untuk berjalan di **Google Colab**. Dengan desain modern, analisis keamanan real-time, dan fitur produktivitas lengkap, alat ini membantumu membuat password yang **kuat, aman, dan mudah diingat** 

---
<img width="1626" height="744" alt="image" src="https://github.com/user-attachments/assets/107fe514-0930-4053-a0e0-36723ebd89ac" />
<img width="1598" height="780" alt="image" src="https://github.com/user-attachments/assets/4e6ce44d-11a3-462a-a859-a56d14be76c5" />


## ✨ Fitur Utama

### 🎨 Desain Modern & Interaktif
- Antarmuka dengan gradien warna lembut dan tata letak responsif  
- Warna berbeda untuk setiap jenis karakter (huruf besar/kecil, angka, simbol)  
- **Strength meter** dinamis (0–100) dengan indikator visual  
- Statistik keamanan real-time (entropy, komposisi karakter)

### 🔧 Kustomisasi Lengkap
- **Panjang password**: 8–32 karakter (dengan slider)  
- **Pilihan jenis karakter**:
  - Huruf besar (A–Z)
  - Huruf kecil (a–z)
  - Angka (0–9)
  - Simbol (`!@#$%^&*`)
- **Preset pola**:
  - **Sangat Kuat** (20 karakter, semua tipe)
  - **Mudah Diingat** (tanpa simbol)
  - **PIN** (6 digit angka)
  - **Passphrase** (kombinasi kata acak)

### 📊 Analisis Keamanan Cerdas
- Skor kekuatan password berbasis panjang, keragaman, dan pola  
- Perhitungan **entropy** (dalam bit)  
- Deteksi otomatis **pola umum yang lemah** (`123`, `qwerty`, dll.)  
- Masukan berbasis konteks: “Password aman” hingga “Hindari pola umum”

### 💾 Fitur Produktivitas
- 📋 **Copy ke clipboard** dengan satu klik  
- 💾 **Simpan ke file** (`passwords.txt`) dengan timestamp  
- 📜 **History 5 password terakhir** (dengan auto-masking untuk privasi)  
- ➕ **Generate multiple passwords** sekaligus (1–20 sekaligus)

---

## 🚀 Cara Menggunakan

### Di Google Colab:
1. Buka [Google Colab](https://colab.research.google.com/)
2. Buat notebook baru
3. Salin seluruh kode ke dalam satu cell
4. Jalankan dengan `Shift + Enter`
5. GUI interaktif akan muncul langsung

### Instalasi Cepat (otomatis di Colab):
```python
!pip install pyperclip ipywidgets
```

### 🛠️ Teknologi yang Digunakan
- Python 3.8+ – Inti logika dan generasi
- ipywidgets – Antarmuka interaktif di notebook
- pyperclip – Integrasi clipboard
- Google Colab – Platform eksekusi cloud
- HTML/CSS – Styling UI yang estetik

### 🤝 Kontribusi
Ingin berkontribusi? aku menyambut hangat!

- Fork repositori ini
- Buat branch fitur: git checkout -b fitur-baru
- Commit perubahan: git commit -m 'Tambah fitur X'
- Push: git push origin fitur-baru
- Buka Pull Request
