## 🎯 Tanggung Jawab
- Mendesain dan membuat struktur database.
- Menentukan hubungan antar tabel & membuat ERD.
- Mengoptimalkan query untuk kecepatan akses.
- Menjaga keamanan data anggota & transaksi.
- Memastikan semua trigger berjalan dengan baik.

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

# 🛢️ Urutan Implementasi Trigger Database

### 1. 📚 **Trigger untuk Mengurangi Stok Buku Ketika Peminjaman**
**Deskripsi:**
- Setelah transaksi peminjaman dilakukan, trigger ini akan mengurangi stok buku yang dipinjam. Hal ini memastikan bahwa jumlah buku yang tersedia selalu terupdate secara otomatis setiap kali ada peminjaman.

**Contoh Kasus:**
- **Kasus:** Seorang anggota perpustakaan meminjam buku "Pemrograman Dasar". Stok buku "Pemrograman Dasar" sebelumnya adalah 10. Setelah peminjaman, stoknya akan berkurang menjadi 9.
- **Trigger:** Setelah transaksi peminjaman berhasil (data peminjaman dimasukkan ke tabel peminjaman), trigger ini akan mengupdate stok buku menjadi lebih sedikit.

---

### 2. 🔄 **Trigger untuk Mengupdate Stok Buku Jika Data Buku Diperbarui**
**Deskripsi:**
- Trigger ini memastikan bahwa perubahan data buku (seperti jumlah stok yang ditambahkan atau dihapus) tidak mengganggu konsistensi data stok.

**Contoh Kasus:**
- **Kasus:** Admin menambahkan 5 buku baru ke dalam kategori "Pemrograman Lanjutan". Sebelumnya, stoknya adalah 10, setelah update menjadi 15.
- **Trigger:** Setelah admin mengubah data buku (misalnya menambah stok buku), trigger ini akan memastikan bahwa perubahan stok tersebut tercatat dengan benar.

---

### 3. 🚫 **Trigger untuk Mencegah Pengembalian Buku yang Tidak Dipinjam**
**Deskripsi:**
- Trigger ini memastikan bahwa hanya buku yang benar-benar dipinjam yang dapat dikembalikan. Hal ini mencegah kesalahan pengembalian buku yang tidak tercatat.

**Contoh Kasus:**
- **Kasus:** Seorang anggota mencoba untuk mengembalikan buku "Java for Beginners" yang tidak pernah dipinjam.
- **Trigger:** Trigger ini akan menolak transaksi pengembalian jika buku tersebut tidak tercatat dalam transaksi peminjaman.

---

### 4. 💸 **Trigger untuk Menangani Denda Keterlambatan**
**Deskripsi:**
- Trigger ini akan menghitung denda berdasarkan selisih antara tanggal pengembalian yang sebenarnya dan tanggal jatuh tempo. Denda akan disimpan dan statusnya (lunas/belum lunas) akan diperbarui.

**Contoh Kasus:**
- **Kasus:** Seorang anggota mengembalikan buku "Advanced Python" 3 hari setelah tanggal jatuh tempo. Jika denda ditetapkan sebesar Rp 5.000 per hari, maka total denda adalah Rp 15.000.
- **Trigger:** Trigger ini menghitung denda (selisih antara tanggal pengembalian dan tanggal jatuh tempo) dan memperbarui status denda (lunas atau belum lunas).

---

### 5. ⚠️ **Trigger untuk Menghindari Duplikasi Peminjaman Buku**
**Deskripsi:**
- Trigger ini memastikan bahwa anggota tidak bisa meminjam buku yang sama dua kali pada waktu yang bersamaan.

**Contoh Kasus:**
- **Kasus:** Seorang anggota mencoba untuk meminjam buku "Data Science" lagi meskipun dia sudah meminjamnya sebelumnya dan masih dalam status "Dipinjam".
- **Trigger:** Trigger ini akan mencegah peminjaman tersebut dengan memberi peringatan atau menolak transaksi jika buku tersebut masih berstatus "Dipinjam".

---

### 6. 🔄 **Trigger untuk Menangani Pengembalian Buku**
**Deskripsi:**
- Trigger ini akan mengubah status peminjaman menjadi "Dikembalikan" setelah transaksi pengembalian buku berhasil dilakukan dan mengupdate stok buku yang dipinjam.

**Contoh Kasus:**
- **Kasus:** Anggota mengembalikan buku "Database Management". Stok buku tersebut sebelumnya berkurang menjadi 0 (karena dipinjam). Setelah pengembalian, stok buku kembali menjadi 1.
- **Trigger:** Trigger ini akan mengubah status peminjaman menjadi "Dikembalikan" dan mengembalikan stok buku yang dipinjam.

---

### 7. 🗑️ **Trigger untuk Menangani Penghapusan Buku yang Dipinjam**
**Deskripsi:**
- Sebelum buku dihapus dari database, trigger ini memastikan bahwa buku yang sedang dipinjam tidak dapat dihapus, untuk menghindari data yang tidak konsisten.

**Contoh Kasus:**
- **Kasus:** Admin mencoba menghapus buku "Data Structures" dari database, tetapi buku ini sedang dipinjam oleh anggota.
- **Trigger:** Trigger ini akan menolak penghapusan buku jika buku tersebut masih dipinjam, sehingga memastikan bahwa data transaksi tetap valid.

---

### 8. 📋 **Trigger untuk Menambahkan Data Transaksi Peminjaman ke Log**
**Deskripsi:**
- Trigger ini akan mencatat setiap transaksi peminjaman ke dalam tabel log. Tabel log ini berguna untuk audit dan pelacakan sejarah transaksi.

**Contoh Kasus:**
- **Kasus:** Anggota meminjam buku "Machine Learning". Setiap transaksi peminjaman akan tercatat dalam tabel log.
- **Trigger:** Setelah data peminjaman dimasukkan ke dalam tabel peminjaman, trigger ini akan otomatis mencatatnya dalam tabel log untuk keperluan audit dan analisis di masa depan.


### Rangkuman
- Trigger yang lebih sederhana, seperti pengurangan stok buku atau update stok, lebih mudah diimplementasikan dan dapat dilakukan lebih awal.
- Trigger yang lebih kompleks, seperti menangani pengembalian dan log transaksi, lebih baik diletakkan di urutan akhir, setelah memvalidasi trigger yang lebih dasar.
