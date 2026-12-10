# pertemuan-13

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**
`C: \ laragon \ www\ pwd\ 0344300002 - PWD- TI1A - 2627O \ pertemuan - 13 \ `
**Hasil pemeriksaan struktur direktori:**
- `index.php`: [Sesuai/Tidak sesuai]
- `fungsi.php`: [Tersedia/Tidak tersedia]
- `koneksi.php`: [Tersedia/Tidak tersedia]
- `script.js`: [Tersedia/Tidak tersedia]
- `style.css`: [Tersedia/Tidak tersedia]
- `README.md`: [Tersedia/Tidak tersedia]
- `db_pwd_nim.sql`: [Tersedia/Tidak tersedia]
- Direktori `img/` dan berkas `foto - profil.jpg`: [Tersedia/Tidak tersedia]
**Hasil pemeriksaan layanan:**
- Apache: [Berjalan/Tidak berjalan]
- MySQL: [Berjalan/Tidak berjalan]
**Alamat aplikasi P13:**
`http://localhost/pwd/0344300002 - PWD- TI1A - 2627O/pertemuan - 13/`
**Hasil pengujian aplikasi:**
- Halaman utama: [Dapat diakses/Tidak dapat diakses]
- Tampilan profil dan navigasi: [Sesuai/Tidak sesuai]
- Formulir Kontak: [Dapat ditampilkan/Tidak dapat ditampilkan]
- Penyajian data kontak: [Data berhasil ditam berhasil ditampilkan]
**Catatan hasil pemeriksaan:**
[Tuliskan hasil pemeriksaan aktual, yang ditemukan. Jika seluruh pemeriksaan
berhasil, jelaskan bahwa aplikasi P13 dapat diakses melalui localhost dan data kontak dapat
ditampilkan.]
**Status pemeriksaan:** [Berhasil/Belum berhasil]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]

## B.3 Pemeriksaan Basis Data dan Tabel Kontak
- Nama basis data: db_pwd_nim
- Nama tabel: tbl_kontak_nim
- Atribut primary key: id
- Tipe data id: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: [isi jumlah aktual]
- Record yang tersedia untuk pengujian: [isi ID aktual]
Hasil pemeriksaan:
- Basis data tersedia: Ya/Tidak
- Tabel kontak tersedia: Ya/Tidak
- Primary key dan AUTO_INCREMENT sesuai: Ya/Tidak
- Record kontak tersedia: Ya/Tidak
Catatan: [Tuliskan kendala jika ditemukan.]

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key
**Hasil pemeriksaan tautan Edit:**
| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
| --- | --- | --- | --- |
| 9 | Dipilih | `id=9` | [Sesuai/Tidak sesuai] |
| 10 | Dipilih | `id=10` | [Sesuai/Tidak sesuai] |
**Contoh URL yang dihasilkan:**
- Record ID 9: `index.php?id=9#contact`
- Record ID 10: `index.php?id=10#contact`
**Catatan hasil pengujian:**
[Tuliskan hasil pemeriksaan aktual. Pastikan nilai parameter ID pada URL sesuai dengan ID record
yang dipilih dan tampilan diarahkan ke bagian formulir Kontak.]
**Status pengujian:** [Berhasil/Belum berhasil]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET
**Hasil pengujian:**
| Parameter ID | Kondisi yang Diuji | Hasil Aktual |
| ------------ | ------------------------ | ------------------------ |
| `9` | Bilangan bulat positif | [Lolos validasi/Ditolak] |
| `abc` | Bukan bilangan bulat | [Ditolak/Diterima] |
| `0` | Di bawah batas minimal 1 | [Ditolak/Diterima] |
**Contoh URL yang diuji:**
- ID valid: `index.php?id=9#contact`
- ID tidak valid: `index.php?id=abc#contact`
- ID tidak valid: `index.php?id=0#contact`
**Catatan hasil pengujian:**
[Tuliskan hasil aktual. Jelaskan apakah ID valid tidak menghasilkan pesan kesalahan validasi dan
apakah nilai `abc` serta `0` menghasilkan pesan `ID data tidak valid.`.]
**Status pengujian:** [Berhasil/Belum berhasil]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement
### 1. Kueri SELECT
Kueri yang digunakan untuk mengambil satu record berdasarkan primary key:
```sql
SELECT * FROM tbl_kontak_nim WHERE id = ?
```
### 2. Penggunaan MySQLi Prepared Statement
- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.
### 3. Penanganan Kondisi
| Kondisi | Pesan aplikasi |
| ------------------------- | ---------------------------------------- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan. |
| Eksekusi kueri gagal | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca | Hasil pengambilan data gagal dibaca. |
| Record tidak ditemukan | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan | Data berhasil ditemukan. |
### 4. Hasil Pengujian
| ID yang Diuji | Kondisi Record | Pesan Aktual | Hasil |
| ------------- | --------------------- | ---------------------------- | --------------------- |
| 9 | Record tersedia | [Tuliskan pesan yang tampil] | [Sesuai/Tidak sesuai] |
| 122 | Record tidak tersedia | [Tuliskan pesan yang tampil] | [Sesuai/Tidak sesuai] |
### 5. Catatan Hasil Pengujian
[Tuliskan hasil pemeriksaan aktual. Jelaskan apakah aplikasi berhasil mengambil record berdasarkan
ID dan menampilkan pesan yang sesuai ketika record tidak ditemukan.]
**Status pengujian:** [Berhasil/Belum berhasil]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement
### 1. Kueri SELECT
Kueri yang digunakan untuk mengambil satu record berdasarkan primary key:
```sql
SELECT * FROM tbl_kontak_nim WHERE id = ?
```
### 2. Penggunaan MySQLi Prepared Statement
- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.
### 3. Penanganan Kondisi
| Kondisi | Pesan aplikasi |
| ------------------------- | ---------------------------------------- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan. |
| Eksekusi kueri gagal | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca | Hasil pengambilan data gagal dibaca. |
| Record tidak ditemukan | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan | Data berhasil ditemukan. |
### 4. Hasil Pengujian
| ID yang Diuji | Kondisi Record | Pesan Aktual | Hasil |
| ------------- | --------------------- | ---------------------------- | --------------------- |
| 9 | Record tersedia | [Tuliskan pesan yang tampil] | [Sesuai/Tidak sesuai] |
| 122 | Record tidak tersedia | [Tuliskan pesan yang tampil] | [Sesuai/Tidak sesuai] |
### 5. Catatan Hasil Pengujian
[Tuliskan hasil pemeriksaan aktual. Jelaskan apakah aplikasi berhasil mengambil record berdasarkan
ID dan menampilkan pesan yang sesuai ketika record tidak ditemukan.]
**Status pengujian:** [Berhasil/Belum berhasil]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]

$_SESSION["old_input"] ?? []; tetap tersedia. Catat hasil pemeriksaan aktual pada pertemuan - 13 \ README.md.
## G.1 Penentuan Sumber Nilai Formulir
**Variabel yang digunakan:**
| Variabel | Fungsi |
| ------------------ | ---------------------------------------------------------- |
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Menentukan sumber nilai awal formulir |
| `$oldInput` | Mempertahankan masukan sebelumnya pada formulir tambah |
**Hasil pemeriksaan kode:**
- Kode pengambilan `$oldInput` dari session: [Tetap tersedia/Tidak tersedia]
- Deklarasi `$modeEdit`: [Sesuai/Tidak sesuai]
- Deklarasi `$recordDitemukan`: [Sesuai/Tidak sesuai]
- Penentuan `$nilaiForm`: [Sesuai/Tidak sesuai]
**Catatan hasil pemeriksaan:**
[Tuliskan hasil pemeriksaan aktual dan pastikan sumber nilai formulir telah dibedakan antara data
record hasil SELECT dan old input.]
**Status pemeriksaan:** [Sesuai/Belum sesuai]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]

## G. 2 Pengolahan Data Minat untuk Checkbox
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
[Tuliskan hasil pemeriksaan aktual terhadap kode pengolahan data minat.]
**Status pemeriksaan:** [Sesuai/Belum sesuai]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]
## G.3 Penerapan Nilai Awal pada Input dan Textarea
**Elemen formulir yang diperbarui:**
| Elemen | Sumber nilai | Pengamanan keluaran |
| -------- | ------------------------ | ------------------- |
| Nama | `$nilaiForm["nama"]` | `bersihkan()` |
| Email | `$nilaiForm["email"]` | `bersihkan()` |
| Semester | `$nilaiForm["semester"]` | `bersihkan()` |
| Tanggal | `$ nilaiForm["tanggal"]` | `bersihkan()` |
| Pesan | `$nilaiForm["pesan"]` | `bersihkan()` |
**Hasil pemeriksaan kode:**
- Input nama: [Sesuai/Belum sesuai]
- Input email: [Sesuai/Belum sesuai]
- Input semester: [Sesuai/Belum sesuai]
- Input tanggal: [Sesuai/Belum sesuai]
- Textarea pesan: [Sesuai/Belum sesuai]
**Catatan hasil pemeriksaan:**
[Tuliskan hasil pemeriksaan aktual terhadap penggunaan `$nilaiForm` dan `bersihkan()` pada kelima
elemen.]
**Status pemeriksaan:** [Sesuai/Belum sesuai]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]

## G.4 Pengujian Prefill Radio, Checkbox, dan Select
**Data pilihan pada record yang diuji:**
- ID record: [Isi ID record]
- Jenis pesan: [Pertanyaan/Saran]
- Minat: [Isi pilihan minat]
- Program studi: [Sistem Informasi/Teknik Informatika]
**Hasil pemeriksaan formulir edit:**
| Elemen | Data pada record | Hasil tampilan |
| -------------------- | ----------------------- | --------------------- |
| Radio jenis pesan | [Nilai record] | [ Sesuai/Tidak sesuai] |
| Checkbox HTML | [Dipilih/Tidak dipilih] | [Sesuai/Tidak sesuai] |
| Checkbox CSS | [Dipilih/Tidak dipilih] | [Sesuai/Tidak sesuai] |
| Select program studi | [Nilai record] | [Sesuai/Tidak sesuai] |
**Pemeriksaan formulir tambah:**
- Radio jenis pesan: [Sesuai/Belum sesuai]
- Checkbox minat: [Sesuai/Belum sesuai]
- Select program studi: [Sesuai/Belum sesuai]
**Catatan hasil pengujian:**
[Tuliskan hasil aktual. Jelaskan apakah pilihan yang ditampilkan pada formulir edit sesuai dengan
data record dan apakah mekanisme old input pada formulir tambah tetap berfungsi.]
**Status pengujian:** [Berhasil/Belum berhasil]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]

## G.5 Pengujian Mode Formulir Tambah dan Edit
### 1. Mode Tambah
- Tombol Kirim: [Ditampilkan/Tidak ditampilkan]
- Tombol Batal: [Ditampilkan/Tidak ditampilkan]
- Validasi JavaScript: [Berfungsi/Tidak berfungsi]
### 2. Mode Edit
- Data awal formulir: [Sesuai/Tidak sesuai]
- Tombol Kirim: [Ditampilkan/Tidak ditampilkan]
- Tombol Batal: [Ditampilkan/Tidak ditampilkan]
- Keterangan penyimpanan perubahan P14: [Ditampilkan/Tidak ditampilkan]
- Pengiriman formulir edit: [Dicegah/Tidak dicegah]
**Catatan hasil pengujian:**
[Tuliskan hasil aktual pemeriksaan mode tambah dan mode edit. Pastikan formulir tambah tetap
berfungsi dan formulir edit hanya digunakan untuk menampilkan data awal.]
**Batas implementasi P13:**
Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan
pada P14.
**Status pengujian:** [Berhasil/Belum berhasil]
**Catatan kendala:**
[Tuliskan kendala yang ditemukan atau "Tidak ada".]