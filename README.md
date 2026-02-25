# tugas_pab1# Shopping Cart App (Flutter)

## Deskripsi Aplikasi
Shopping Cart App adalah aplikasi mobile berbasis **Flutter** yang mensimulasikan proses belanja sederhana.  
Aplikasi ini menampilkan daftar produk, memungkinkan pengguna menambahkan produk ke keranjang, serta menghitung total harga secara otomatis menggunakan state management.

Aplikasi ini dibuat sebagai latihan penerapan:
- Flutter Widget
- State Management menggunakan Provider
- Struktur project Flutter yang rapi dan terpisah berdasarkan fungsi

---

## Fitur Aplikasi
- Menampilkan daftar produk
- Menambahkan produk ke dalam keranjang
- Menghapus produk dari keranjang
- Menampilkan jumlah item dalam keranjang
- Menghitung total harga belanja secara otomatis
- State aplikasi terkelola dengan `ChangeNotifier`

---

## Widget & Teknologi yang Digunakan
- **MaterialApp**
- **Scaffold**
- **AppBar**
- **ListView**
- **ListTile**
- **IconButton**
- **Text**
- **Provider (ChangeNotifierProvider)**
- **StatelessWidget**
- **State Management (Provider)**

---

---

## Penjelasan Singkat Kode Utama
- `main.dart`  
  Berfungsi sebagai entry point aplikasi dan melakukan inisialisasi `ChangeNotifierProvider`.

- `CartModel`  
  Mengelola data keranjang belanja seperti daftar item dan total harga menggunakan `ChangeNotifier`.

- `ProductListPage`  
  Menampilkan daftar produk dan berinteraksi langsung dengan `CartModel` melalui Provider.

---

## Author
Nama: Muh Haikal Adis Yafiq 
Nim : 2409116035
