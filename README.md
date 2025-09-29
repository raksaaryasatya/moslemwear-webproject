# 🛍️ MoslemWear Project

**MoslemWear** adalah aplikasi e-commerce berbasis **Spring Boot** untuk penjualan pakaian muslim.  
Project ini memiliki dua role: **User** (pembeli) dan **Admin** (pengelola produk).  

---

## 🚀 Fitur Utama

### 👤 User
- Registrasi & Login User
- Melihat daftar produk
- Detail akun & saldo
- Top Up saldo
- Menambahkan produk ke keranjang belanja
- Melihat isi keranjang
- Melakukan transaksi:
  - Validasi saldo & stok
  - Pengurangan saldo otomatis
  - Update stok produk
- Melihat riwayat transaksi
- Logout

### 🛠️ Admin
- Login Admin
- Dashboard / Home Admin
- Manajemen Produk:
  - Tambah produk baru (dengan upload gambar)
  - Edit detail produk
  - Hapus produk
  - Pencarian produk
- Manajemen Kategori (Variety)
- Logout

---

## 🛠️ Teknologi yang Digunakan
- **Backend:** Spring Boot (Java)
- **Template Engine:** Thymeleaf
- **Database:** Spring Data JPA (Hibernate)
- **File Upload:** MultipartFile (disimpan di `/static/`)
- **Arsitektur:** MVC (Model-View-Controller)

---

## 📂 Struktur Direktori (ringkas)
src/
└── main/
├── java/com/moslemwear/bismillahproject/
│ ├── controllers/ # Controller untuk Admin, User, Cart, Item, dll.
│ ├── models/ # Entity JPA (User, Admin, Item, Cart, History, Variety, dll.)
│ └── repositories/ # Interface JPA Repository
└── resources/
├── static/ # File statis (gambar produk yang di-upload)
└── templates/ # View (HTML dengan Thymeleaf)

## ▶️ Cara Menjalankan Project

1. Clone repository ini:
   ```bash
   git clone https://github.com/username/moslemwear-project.git
