# TUGAS 8 - PERTEMUAN 10

```
Nama      : Gilang Happy Dwinugroho
NIM       : H1D023015
Shift     : C
Shift KRS : C
```

## Struktur Project

```
lib/
├── main.dart                 # Entry point aplikasi & konfigurasi theme
├── model/
│   ├── login.dart           # Model data login
│   ├── produk.dart          # Model data produk
│   └── registrasi.dart      # Model data registrasi
└── ui/
    ├── login_page.dart      # Halaman login
    ├── registrasi_page.dart # Halaman registrasi
    ├── produk_page.dart     # Halaman list produk
    ├── produk_form.dart     # Form tambah/edit produk
    └── produk_detail.dart   # Detail produk
```

## Penjelasan Code

### 1. **main.dart**
File utama yang mengkonfigurasi tema aplikasi dengan Material Design 3

### 2. **Model (model/)**
Berisi class model untuk data aplikasi:
- `Produk`: Menyimpan data id, kodeProduk, namaProduk, hargaProduk
- `Login`: Model untuk data login pengguna
- `Registrasi`: Model untuk data registrasi akun baru

### 3. **UI Pages (ui/)**

#### **login_page.dart**
- Form login dengan email & password validation
- Button login 
- Link navigasi ke halaman registrasi

#### **registrasi_page.dart**
- Form registrasi: nama, email, password, konfirmasi password
- Input validation untuk semua field
- Password minimal 6 karakter, email dengan regex validation

#### **produk_page.dart**
- **AppBar** dengan tombol tambah produk
- **Drawer** menu dengan gradient merah dan avatar pengguna
- **List produk** dalam card dengan: Nama produk, kode, dan harga dengan format Rupiah

#### **produk_form.dart**
- Form untuk tambah/edit produk dengan 3 field:
  - Kode Produk 
  - Nama Produk 
  - Harga 
- **Dynamic title**: "Tambah" atau "Ubah" berdasarkan mode

#### **produk_detail.dart**
- **Detail rows** menampilkan:
  - Kode Produk 
  - Nama Produk
  - Harga 
- **Action buttons**:
  - Edit: Gradient merah, navigasi ke ProdukForm

## Validasi Form

### Login
- Email: Wajib diisi
- Password: Wajib diisi

### Registrasi
- Nama: Minimal 3 karakter
- Email: Format email valid (regex pattern)
- Password: Minimal 6 karakter
- Konfirmasi Password: Harus sama dengan password

### Produk Form
- Kode Produk: Wajib diisi
- Nama Produk: Wajib diisi
- Harga: Wajib diisi (numeric)

## Navigasi
- `LoginPage` → `ProdukPage` (setelah login)
- `LoginPage` ↔ `RegistrasiPage`
- `ProdukPage` → `ProdukForm` (tambah/edit)
- `ProdukPage` → `ProdukDetail` (tap card)
- `ProdukDetail` → `ProdukForm` (edit)
- Back navigation dengan `Navigator.pop()`

## Screenshot Aplikasi
<img height="400" alt="image" src="screenshots/login.png"/>
<img height="400" alt="image" src="screenshots/registrasi.png" />
<img height="400" alt="image" src="screenshots/produk.png" />
<img height="400" alt="image" src="screenshots/drawer.png" />
<img height="400" alt="image" src="screenshots/produk_form.png" />
<img height="400" alt="image" src="screenshots/produk_detail.png" />
