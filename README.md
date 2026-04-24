# Kasir Web - Point of Sale System

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34C26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

Sistem Manajemen Point of Sale (POS) modern yang dibangun dengan HTML5, CSS3, dan JavaScript vanilla. Aplikasi ini menyediakan antarmuka pengguna yang intuitif untuk mengelola penjualan, inventori, dan laporan transaksi.

© Rifqi-Mita

## 🎯 Fitur Utama

### 📊 Dashboard Admin
- Ringkasan penjualan harian
- Produk terlaris
- Data penjualan real-time
- **Export ke Excel** semua transaksi

### 🛍️ Point of Sale (POS)
- Scan barcode atau pencarian nama produk
- Manajemen keranjang belanja
- Aplikasi diskon dan pajak
- **Cetak struk otomatis**

### 📦 Manajemen Inventori
- Daftar produk lengkap
- Stock tracking
- Highlight produk habis (merah)
- Operasi CRUD (Admin only)

### 📈 Laporan & Analitik
- **Penjualan Harian** - Grafik tren penjualan
- **History Penjualan** - Detail transaksi per kasir
- Filter berdasarkan tanggal
- Export data ke Excel

### 👥 Manajemen Pengguna
- Role-based access: Admin & Kasir
- Sistem login sederhana
- Persetujuan akun pengguna baru

## 🚀 Instalasi & Setup

### Prerequisites
- Browser modern (Chrome, Firefox, Safari, Edge)
- Web server lokal atau GitHub Pages

### Untuk Pengembangan Lokal

1. **Clone Repository**
```bash
git clone https://github.com/yourusername/kasir-web.git
cd kasir-web
```

2. **Jalankan dengan Live Server**
   - VS Code: Install extension "Live Server"
   - Right-click `index.html` → "Open with Live Server"

   Atau buka langsung:
   ```
   file:///path/to/kasir-web/index.html
   ```

3. **Default Login**
   - Username: `admin`
   - Password: `admin123`
   
   Atau kasir:
   - Username: `kasir1`
   - Password: `kasir123`

## 📋 Struktur Folder

```
kasir-web/
├── index.html                 # Halaman login
├── css/
│   └── style.css             # Stylesheet utama
├── js/
│   ├── auth.js               # Sistem autentikasi
│   ├── storage.js            # LocalStorage manager
│   ├── app.js                # Logika aplikasi utama
│   └── utils.js              # Fungsi utilitas
├── pages/
│   ├── dashboard.html        # Dashboard admin
│   ├── pos.html              # Halaman POS
│   ├── inventory.html        # Manajemen inventori
│   ├── reports.html          # Laporan & analitik
│   └── history.html          # History penjualan
├── data/
│   └── sample.json           # Data sampel produk
├── docs/
│   ├── SECURITY.md           # Panduan keamanan
│   └── FEATURES.md           # Dokumentasi fitur
├── README.md                 # File ini
├── LICENSE                   # Lisensi MIT
└── .gitignore               # Git ignore rules
```

## 🔐 Keamanan

**CATATAN PENTING**: Versi ini adalah demo web-based tanpa backend. Untuk penggunaan production, implementasikan:

- Autentikasi backend yang aman
- Enkripsi data sensitive
- HTTPS untuk semua koneksi
- Database server yang proper
- API validation dan sanitization

Lihat [SECURITY.md](./SECURITY.md) untuk detail lebih lanjut.

## 💾 Penyimpanan Data

Aplikasi ini menggunakan **Browser LocalStorage** untuk demo. Data akan hilang jika:
- Cache browser dihapus
- Browser di-clear
- Aplikasi digunakan di browser/device berbeda

### Untuk Production:
Gunakan backend API (Node.js, PHP, Python, etc) dengan database MySQL/PostgreSQL.

## 📊 Fitur Export Excel

Klik tombol "📄 Export Excel" untuk:
- Export semua transaksi ke format `.xls`
- Includes: ID, Kasir, Tanggal, Total, Diskon, Pajak

## 🎨 Teknologi

- **HTML5** - Struktur markup
- **CSS3** - Styling dan responsive design (Tailwind classes)
- **Vanilla JavaScript** - Logic dan interaktivitas
- **Chart.js** - Visualisasi grafik penjualan
- **LocalStorage API** - Client-side data persistence

## 📝 Lisensi

Proyek ini dilisensikan di bawah [MIT License](./LICENSE).

## 👨‍💼 Author

**Rifqi-Mita**

## 🤝 Kontribusi

Kontribusi welcome! Silakan:

1. Fork repository
2. Buat branch feature (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

## ⚠️ Disclaimer

Aplikasi ini adalah **DEMO untuk pembelajaran**. Untuk penggunaan bisnis real-world:
- Integrasikan dengan backend server yang aman
- Gunakan database production-grade
- Implementasikan enkripsi dan autentikasi proper
- Backup data secara berkala

## 📞 Support

Jika ada pertanyaan atau bug, buat issue di repository ini atau hubungi via:
- Email:  rifqirifky2@gmail.com
- GitHub Issues: [kasir-web/issues]([https://github.com/yourusername/kasir-web/issues](https://github.com/Arthur-pendragon1))

---

**Happy coding! 🚀**
