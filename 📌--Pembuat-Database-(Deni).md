## 🎯 Tanggung Jawab
- Mendesain dan membuat struktur database.
- Menentukan hubungan antar tabel & membuat ERD.
- Mengoptimalkan query untuk kecepatan akses.
- Menjaga keamanan data anggota & transaksi.

## 📂 Struktur Database

### 📖 Tabel `buku`
Menyimpan informasi buku.

| Kolom        | Tipe Data     | Keterangan                          |
|--------------|---------------|-------------------------------------|
| `id_buku`    | INT (PK)      | ID unik untuk buku                  |
| `kode_buku`  | VARCHAR       | Kode unik buku                      |
| `judul`      | VARCHAR       | Judul buku                          |
| `penulis`    | VARCHAR       | Nama penulis                        |
| `penerbit`   | VARCHAR       | Nama penerbit                       |
| `tahun_terbit` | INT          | Tahun terbit                        |
| `kategori`   | VARCHAR       | Kategori buku                       |
| `stok`       | INT           | Jumlah stok tersedia                |

### 👤 Tabel `anggota`
Menyimpan data anggota perpustakaan.

| Kolom        | Tipe Data     | Keterangan                          |
|--------------|---------------|-------------------------------------|
| `id_anggota` | INT (PK)      | ID unik anggota                     |
| `nomor_anggota` | VARCHAR     | Nomor keanggotaan unik              |
| `nama`       | VARCHAR       | Nama lengkap anggota                |
| `alamat`     | TEXT          | Alamat anggota                      |
| `email`      | VARCHAR       | Email anggota                       |
| `telepon`    | VARCHAR       | Nomor telepon anggota               |

### 📆 Tabel `peminjaman`
Menyimpan transaksi peminjaman.

| Kolom        | Tipe Data     | Keterangan                          |
|--------------|---------------|-------------------------------------|
| `id_peminjaman` | INT (PK)    | ID unik peminjaman                  |
| `id_anggota` | INT (FK)      | ID anggota yang meminjam            |
| `id_buku`    | INT (FK)      | ID buku yang dipinjam               |
| `tanggal_pinjam` | DATE       | Tanggal peminjaman                  |
| `tanggal_kembali` | DATE     | Tanggal jatuh tempo pengembalian    |
| `status`     | ENUM          | Status peminjaman (Dipinjam, Dikembalikan) |

### 🔄 Tabel `pengembalian`
Menyimpan transaksi pengembalian.

| Kolom                 | Tipe Data     | Keterangan                          |
|-----------------------|---------------|-------------------------------------|
| `id_pengembalian`     | INT (PK)      | ID unik pengembalian                |
| `id_peminjaman`       | INT (FK)      | ID transaksi peminjaman             |
| `tanggal_kembali_aktual` | DATE       | Tanggal pengembalian sebenarnya     |
| `denda`               | INT           | Denda keterlambatan (jika ada)      |
| `status_denda`        | ENUM          | Status denda (Lunas, Belum Lunas)   |

## 🔐 Keamanan Database
- ✅ Gunakan `foreign key` untuk menjaga integritas data.
- ✅ Buat index pada kolom pencarian seperti `kode_buku` dan `nomor_anggota` agar lebih cepat.
- ✅ Gunakan constraint untuk mencegah input data duplikat.

# Kebutuhan Trigger Database

Berikut adalah daftar kebutuhan trigger yang harus dibuat untuk mendukung integritas data, pengelolaan transaksi, dan otomatisasi beberapa proses dalam sistem manajemen perpustakaan:

## 1. Trigger untuk Menangani Pengembalian Buku
**Deskripsi:**
- Setelah pengembalian buku dilakukan, trigger ini akan:
  - Mengubah status peminjaman menjadi "Dikembalikan".
  - Mengupdate stok buku yang dipinjam.

## 2. Trigger untuk Menangani Denda Keterlambatan
**Deskripsi:**
- Sebelum data pengembalian dimasukkan, trigger ini akan:
  - Menghitung denda berdasarkan selisih antara tanggal pengembalian aktual dan tanggal jatuh tempo.
  - Menyimpan denda dan status denda (Lunas/Belum Lunas).

## 3. Trigger untuk Mencegah Pengembalian Buku yang Tidak Dipinjam
**Deskripsi:**
- Trigger ini akan memastikan bahwa hanya buku yang dipinjam yang bisa dikembalikan, dengan memvalidasi ID peminjaman yang sesuai.

## 4. Trigger untuk Menghindari Duplikasi Peminjaman Buku
**Deskripsi:**
- Sebelum data peminjaman dimasukkan, trigger ini akan:
  - Memastikan bahwa anggota belum meminjam buku yang sama dengan status "Dipinjam".

## 5. Trigger untuk Mengurangi Stok Buku Ketika Peminjaman
**Deskripsi:**
- Setelah transaksi peminjaman dilakukan, trigger ini akan:
  - Mengurangi stok buku yang dipinjam.

## 6. Trigger untuk Mengupdate Stok Buku Jika Data Buku Diperbarui
**Deskripsi:**
- Trigger ini akan memastikan bahwa perubahan data buku tidak mengganggu konsistensi stok buku.

## 7. Trigger untuk Menangani Penghapusan Buku yang Dipinjam
**Deskripsi:**
- Sebelum buku dihapus, trigger ini akan:
  - Memastikan bahwa buku yang masih dipinjam tidak dapat dihapus.

## 8. Trigger untuk Menambahkan Data Transaksi Peminjaman ke Log
**Deskripsi:**
- Setelah transaksi peminjaman dilakukan, trigger ini akan:
  - Mencatat transaksi peminjaman ke dalam tabel log untuk keperluan audit.

---

## Rangkuman
- Trigger-Trigger ini dirancang untuk menjaga integritas data, mempercepat proses transaksi, dan mengelola status peminjaman dan pengembalian buku.
- Pastikan trigger ini diterapkan sesuai dengan struktur tabel yang ada dan logika bisnis sistem yang telah ditentukan.


