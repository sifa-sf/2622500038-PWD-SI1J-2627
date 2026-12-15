# Pertemuan 13 - Pemilihan Data untuk Formulir Edit 

Nama : Sifa Sukma Fira
NIM : 2622500038
Kelas : SI1J
Mata Kuliah : Pemrograman Web Dasar
Program Studi : Sistem Informasi

## B.1 Pemeriksaan Artefak Baseline P12

- Direktori sumber: `pertemuan-12/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Formulir Kontak: Dapat ditampilkan
- Fitur READ: Data kontak berhasil ditampilkan
- Fitur CREATE: Data kontak baru berhasil disimpan

Catatan hasil pemeriksaan:
Aplikasi P12 dapat dijalankan melalui localhost. Data kontak dari tabel `tbl_kontak_2622500038` berhasil ditampilkan. Formulir tambah dapat digunakan untuk menyimpan data kontak baru. Direktori `pertemuan-12/` tidak diubah.

Status pemeriksaan: Berhasil

Catatan kendala:
Tidak ada.

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**
`C:\laragon\www\2622500038-PWD-SI1J-2627\pertemuan-13\`

**Hasil pemeriksaan struktur direktori:**

- `index.php`: Sesuai
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `db_pwd_nim.sql`: Tersedia
- Direktori `img/` dan berkas `foto-profil.jpeg`: Tersedia

**Hasil pemeriksaan layanan:**

- Apache: Berjalan
- MySQL: Berjalan

**Alamat aplikasi P13:**

`http://localhost/2622500038-PWD-SI1J-2627/pertemuan-13/`

**Hasil pengujian aplikasi:**

- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Formulir Kontak: Dapat ditampilkan
- Penyajian data kontak: Data berhasil ditampilkan

**Catatan hasil pemeriksaan:**

Aplikasi P13 dapat diakses melalui localhost dan data kontak dapat ditampilkan.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**

Tidak ada.

Perintah Git: `git commit -m "menyiapkan direktori dan lingkungan pengembangan pertemuan-13"`

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: `db_pwd_2622500038`
- Nama tabel: `tbl_kontak_2622500038`
- Atribut primary key: `id`
- Tipe data `id`: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: lebih dari satu record
- Record yang tersedia untuk pengujian: ID 1

Hasil pemeriksaan:

- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya

Catatan: Nama basis data dan tabel mengikuti penamaan proyek sendiri (NIM menggantikan `nim` pada contoh modul). Kolom jenis pesan pada tabel bernama `jenis pesan` (dengan spasi), sehingga pada kueri SQL ditulis dengan tanda backtick.

Perintah Git: `git commit -m "memeriksa kesiapan basis data dan tabel kontak P13"`

---

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key

**Hasil pemeriksaan tautan Edit:**

| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
| --- | --- | --- | --- |
| 1 | Dipilih | `id=1` | Sesuai |

**Contoh URL yang dihasilkan:**

- Record ID 1: `index.php?id=1#contact`

**Catatan hasil pengujian:**

Setiap record memiliki tautan Edit. Nilai parameter `id` pada URL sesuai dengan ID record yang dipilih, dan record lain menghasilkan nilai `id` yang berbeda sesuai primary key-nya. Tampilan diarahkan ke bagian formulir Kontak melalui `#contact`.

**Status pengujian:** Berhasil

**Catatan kendala:**

Tidak ada.

Perintah Git: `git commit -m "menambahkan tautan edit pada data kontak P13"`

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET

**Hasil pengujian:**

| Parameter ID | Kondisi yang Diuji | Hasil Aktual |
| --- | --- | --- |
| `1` | Bilangan bulat positif | Lolos validasi |
| `abc` | Bukan bilangan bulat | Ditolak |
| `0` | Di bawah batas minimal 1 | Ditolak |

**Contoh URL yang diuji:**

- ID valid: `index.php?id=1#contact`
- ID tidak valid: `index.php?id=abc#contact`
- ID tidak valid: `index.php?id=0#contact`

**Catatan hasil pengujian:**

Parameter `id` diterima melalui `$_GET` dan divalidasi dengan `filter_var()` memakai `FILTER_VALIDATE_INT` dan `min_range` 1. ID valid tidak menghasilkan pesan kesalahan validasi, sedangkan `abc` dan `0` menampilkan pesan `ID data tidak valid.`.

**Status pengujian:** Berhasil

**Catatan kendala:**

Tidak ada.

Perintah Git: `git commit -m "menambahkan penerimaan dan validasi id melalui get"`

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement

### 1. Kueri SELECT

Kueri yang digunakan untuk mengambil satu record berdasarkan primary key:

```sql
SELECT * FROM tbl_kontak_2622500038 WHERE id = ?
```

### 2. Penggunaan MySQLi Prepared Statement

- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement setelah seluruh pemeriksaan selesai.

### 3. Penanganan Kondisi

| Kondisi | Pesan aplikasi |
| --- | --- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan. |
| Eksekusi kueri gagal | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca | Hasil pengambilan data gagal dibaca. |
| Record tidak ditemukan | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan | Data berhasil ditemukan. |

### 4. Hasil Pengujian

| ID yang Diuji | Kondisi Record | Pesan Aktual | Hasil |
| --- | --- | --- | --- |
| 1 | Record tersedia | Data berhasil ditemukan. | Sesuai |
| 999 | Record tidak tersedia | Data dengan ID tersebut tidak ditemukan. | Sesuai |

### 5. Catatan Hasil Pengujian

Aplikasi berhasil mengambil record berdasarkan ID menggunakan prepared statement dan menampilkan pesan yang sesuai ketika record tidak ditemukan.

**Status pengujian:** Berhasil

**Catatan kendala:**

Pada percobaan awal muncul pesan `Kueri pengambilan data gagal disiapkan.` karena kueri masih memakai nama tabel contoh `tbl_kontak_nim`. Nama tabel diganti menjadi `tbl_kontak_2622500038`. Urutan `mysqli_stmt_get_result()`, `mysqli_free_result()`, dan `mysqli_stmt_close()` juga disesuaikan dengan struktur modul. Setelah perbaikan, pengujian berhasil.

Perintah Git: `git commit -m "mengambil satu record menggunakan mysqli prepared statement P13"`

---

## G.1 Penentuan Sumber Nilai Formulir

**Variabel yang digunakan:**

| Variabel | Fungsi |
| --- | --- |
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Menentukan sumber nilai awal formulir |
| `$oldInput` | Mempertahankan masukan sebelumnya pada formulir tambah |

**Hasil pemeriksaan kode:**

- Kode pengambilan `$oldInput` dari session: Tetap tersedia
- Deklarasi `$modeEdit`: Sesuai
- Deklarasi `$recordDitemukan`: Sesuai
- Penentuan `$nilaiForm`: Sesuai

**Catatan hasil pemeriksaan:**

`$modeEdit`, `$recordDitemukan`, dan `$nilaiForm` dideklarasikan setelah pengambilan data session. `$nilaiForm` bernilai `$dataEdit` ketika record ditemukan dan `$oldInput` ketika tidak, sehingga sumber nilai formulir edit dan formulir tambah terpisah. Kolom `jenis pesan` pada record dipetakan ke kunci `jenis_pesan` agar sesuai dengan nama input formulir.

**Status pemeriksaan:** Sesuai

**Catatan kendala:**

Tidak ada.

Perintah Git: `git commit -m "menentukan sumber nilai formulir tambah dan edit P13"`

## G.2 Pengolahan Data Minat untuk Checkbox

**Kode pengolahan:**

```php
$minatForm = $recordDitemukan
    ? array_map("trim", explode(",", $dataEdit["minat"]))
    : ($oldInput["minat"] ?? []);
```

**Hasil pemeriksaan kode:**

- Sumber data mode edit: `$dataEdit["minat"]`
- Pemisah data: koma (`,`)
- Fungsi pemisah teks: `explode()`
- Fungsi penghapus spasi: `array_map("trim", ...)`
- Sumber data mode tambah: `$oldInput["minat"]`

**Contoh perubahan data:**

Data teks: `HTML, CSS`

Hasil larik: `["HTML", "CSS"]`

**Catatan hasil pemeriksaan:**

Deklarasi `$minatForm` berada setelah `$nilaiForm`. Pada mode edit teks minat diubah menjadi larik, sedangkan pada mode tambah memakai `$oldInput["minat"]` atau larik kosong.

**Status pemeriksaan:** Sesuai

**Catatan kendala:**

Tidak ada.

Perintah Git: `git commit -m "menyiapkan data minat untuk prefill checkbox P13"`

## G.3 Penerapan Nilai Awal pada Input dan Textarea

**Elemen formulir yang diperbarui:**

| Elemen | Sumber nilai | Pengamanan keluaran |
| --- | --- | --- |
| Nama | `$nilaiForm["nama"]` | `bersihkan()` |
| Email | `$nilaiForm["email"]` | `bersihkan()` |
| Semester | `$nilaiForm["semester"]` | `bersihkan()` |
| Tanggal | `$nilaiForm["tanggal"]` | `bersihkan()` |
| Pesan | `$nilaiForm["pesan"]` | `bersihkan()` |

**Hasil pemeriksaan kode:**

- Input nama: Sesuai
- Input email: Sesuai
- Input semester: Sesuai
- Input tanggal: Sesuai
- Textarea pesan: Sesuai

**Catatan hasil pemeriksaan:**

Kelima elemen memakai `$nilaiForm` dan nilainya dibungkus `bersihkan()` sebelum ditampilkan. Nilai textarea ditulis di antara tag pembuka dan penutup, bukan memakai atribut `value`.

**Status pemeriksaan:** Sesuai

**Catatan kendala:**

Tidak ada.

Perintah Git: `git commit -m "menampilkan nilai awal input dan textarea formulir edit P13"`

## G.4 Pengujian Prefill Radio, Checkbox, dan Select

**Data pilihan pada record yang diuji:**

- ID record: 1
- Jenis pesan: Saran
- Minat: HTML, CSS
- Program studi: sesuai nilai pada record ID 1

**Hasil pemeriksaan formulir edit:**

| Elemen | Data pada record | Hasil tampilan |
| --- | --- | --- |
| Radio jenis pesan | Saran | Sesuai |
| Checkbox HTML | Dipilih | Sesuai |
| Checkbox CSS | Dipilih | Sesuai |
| Select program studi | Nilai record | Sesuai |

**Pemeriksaan formulir tambah:**

- Radio jenis pesan: Sesuai
- Checkbox minat: Sesuai
- Select program studi: Sesuai

**Catatan hasil pengujian:**

Pilihan pada formulir edit sesuai dengan data record, dan mekanisme old input pada formulir tambah tetap berfungsi. Karena kolom database bernama `jenis pesan` (berspasi), nilainya dipetakan ke kunci `jenis_pesan` sebelum dipakai oleh radio.

**Status pengujian:** Berhasil

**Catatan kendala:**

Tidak ada.

Perintah Git: `git commit -m "menampilkan pilihan radio checkbox dan select formulir edit P13"`

## G.5 Pengujian Mode Formulir Tambah dan Edit

### 1. Mode Tambah

- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan
- Validasi JavaScript: Berfungsi

### 2. Mode Edit

- Data awal formulir: Sesuai
- Tombol Kirim: Tidak ditampilkan
- Tombol Batal: Tidak ditampilkan
- Keterangan penyimpanan perubahan P14: Ditampilkan
- Pengiriman formulir edit: Dicegah

**Catatan hasil pengujian:**

Formulir tambah tetap berfungsi seperti pada P12. Formulir edit hanya digunakan untuk menampilkan data awal: atribut `data-validation` tidak dipasang, `onsubmit="return false;"` dipasang, dan tombol diganti keterangan bahwa penyimpanan perubahan diterapkan pada P14.

**Batas implementasi P13:**

Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan pada P14.

**Status pengujian:** Berhasil

**Catatan kendala:**

Tidak ada.

Perintah Git: `git commit -m "menonaktifkan pengiriman formulir edit pada P13"`

---

## H. Penyempurnaan Mode Tambah dan Edit (Pengembangan Pendukung)

Bagian ini merupakan pengembangan pendukung yang tidak dipersyaratkan RPS. Implementasi disusun dari judul sub-bagian H pada modul.

- **H.1:** `$modeEdit` menandai adanya parameter `id`, sedangkan `$recordDitemukan` menandai keberhasilan pengambilan record.
- **H.2:** `$tampilkanForm = !$modeEdit || $recordDitemukan;` menentukan formulir boleh ditampilkan pada mode tambah atau mode edit dengan record ditemukan.
- **H.3:** Jika ID tidak valid atau record tidak ditemukan, formulir tidak ditampilkan. Aplikasi menampilkan pesan dan tautan **Kembali ke formulir tambah data**.
- **H.4:** Validasi JavaScript tetap berlaku pada formulir tambah karena atribut `data-validation="contact"` hanya dipasang pada mode tambah.

Status: Sesuai

Catatan kendala: Tidak ada.

## I. Penyempurnaan Tampilan (Pengembangan Pendukung)

Bagian ini merupakan pengembangan pendukung yang tidak dipersyaratkan RPS. CSS ditambahkan pada `style.css`.

- **I.1:** Formulir tambah dan edit memiliki judul serta warna yang berbeda (`judul-tambah`, `judul-edit`, `form-tambah`, `form-edit`).
- **I.2:** Formulir edit diberi latar dan kotak keterangan P14 yang berbeda.
- **I.3:** Data kontak ditampilkan sebagai kartu (`kartu-kontak`), dan kartu record yang sedang diedit diberi penanda (`kartu-aktif`).
- **I.4:** Tata letak kartu responsif memakai CSS Grid: 1 kolom, 2 kolom mulai 768px, dan 3 kolom mulai 1100px.
- **I.5:** Tautan Edit mengarah ke `index.php?id=...#contact`, dengan `scroll-margin-top` pada `#contact`.

Status: Sesuai

Catatan kendala: Tidak ada.

Perintah Git: `git commit -m "menyempurnakan mode formulir dan tampilan kartu data kontak P13 (bagian H dan I)"`

---

## Batas Implementasi

- Operasi UPDATE dan DELETE belum diterapkan pada P13 dan akan dikembangkan pada P14.
- Formulir edit hanya menampilkan data awal dan tidak dapat mengirim perubahan.

## Ekspor Basis Data

Basis data diekspor melalui phpMyAdmin (tab **Export**, metode **Quick**, format **SQL**). Hasilnya disimpan sebagai `db_pwd_nim.sql` pada direktori `pertemuan-13/` dan memuat struktur tabel `tbl_kontak_2622500038` beserta data kontak terbaru.

## Referensi

- PHP Group. *PHP Manual*. https://www.php.net/manual/en/
- Oracle Corporation. *MySQL 8.4 Reference Manual*. https://dev.mysql.com/doc/refman/8.4/en/
- OWASP Foundation. *OWASP Cheat Sheet Series*. https://cheatsheetseries.owasp.org/
- Chacon, S., & Straub, B. (2014). *Pro Git* (2nd ed.). Apress.