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
