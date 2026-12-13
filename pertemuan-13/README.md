# pertemuan-13 - Pemilihan Data dan Formulir Edit 
 ## B.1 Pemeriksaan Artefak Baseline P12
  -Direktori sumber : 'pertemuan-12'
  -Status Aplikasi : dapat dijalankan
  -Tampilan Profil dan navigasi : berfungsi 
  -Formulir kontak : dapat ditampilkan 
  -Fitur Read : data kontak berhasil ditampilkan 
  -fitur create : data kontak baru berhasil disimpan

  catatan hasil pemeriksaan :
  aplikasi P12 dapat dijalankan melalui localhost. data kontak dari tabel 'tbl_kontak_2622500033' berhasil ditampilkan. formulir tambah juga dapat digunakanuntuk menyimpan data kontak baru.

  status pemeriksaan : berhasil 

  catatan kendala : tidak ada 

  ## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan 
  **Lokasi direktori proyek:**
   'C:/laragon/www/pwd/2622500033-PWD-SI1A-26270/pertemuan-13' 

  **Hasil pemeriksaan struktur direktori:**
  -'index.php': sesuai
  -'fungsi.php': tersedia
  -'koneksi.php': tersedia
  -'script.js': tersedia
  -'style.css': tersedia
  -'readme.md': tersedia
  -'db_pwd_2622500033': tersedia 
  -direktori 'img/' dan berkas 'fotoi.jpg' : tersedia

  **Hasil pemeriksaan layanan:**
  -Apache : berjalan
  -MySQL : berjalan 

  'Alamat aplikasi P13:'
  'http://localhost/2622500033-PWD-SI1A-26270/pertemuan-13/'

  **Hasil pengujian aplikasi:**
  -halaman utama : dapat diakses
  -tampilan profil dan navigasi : sesuai
  -formulir kontak : dapat ditampilkan
  -penyajian data kontak : data berhasil ditampilkan 

  **Catatan hasil pengujian:**\
  P13 dapat diakses melalui localhost dan data kontak dapat ditampilkan.

  **Status pemeriksaan:**
  berhasil

  **Catatan Kendala:**
  tidak ada 

 ## B.3 Pemeriksaan Basis Data dan Tabel Kontak
  -nama basis data : db_pwd_26225000333
  -nama tabel : tbl_kontak_2622500033
  -atribut primary key : id
  -tipe data id : INT
  -AUTO_INCREMENT : Ya
  -jumlah record saat pemeriksaan : 6
  -record tersedia untuk pengujian : 6

  hasil pemeriksaan 
  -basis data tersedia : ya
  -tabel kontak tersedia : ya
  -primary key dan AUTO_INCREMENT sesuai : ya
  -record kontak tersedia : ya

  catatan : tidak ada 

 ## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key 
 
**Hasil pemeriksaan tautan Edit:** 
 
| ID Record | Tautan Edit | Parameter ID pada URL | Hasil | 
|---|---|---|---| 
| 1| Dipilih | `id=1` | Sesuai | 
| 2 | Dipilih | `id=2` | Sesuai | 
 
**Contoh URL yang dihasilkan:** 
 - Record ID 1: 'http://localhost/2622500033-PWD-SI1A-26270/pertemuan-13/index.php?id=1#contact'
 - Record ID 2: 'http://localhost/2622500033-PWD-SI1A-26270/pertemuan-13/index.php?id=2#contact'

**Catatan hasil pengujian:** 

Semua data yang di input dan diperiksa telah sesuai dengan data awal.
 
**Status pengujian:** Berhasil
 
**Catatan kendala:** 
"Tidak ada".

  ## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET 

  **Hasil pengujian:**
  | Parameter ID | Kondisi yang Diuji      | Hasil Aktual   |
  | ------------ | ------------------------| ------------   |
  | '9'          | Bilangan bulat positif  | Lolos validasi |
  | 'abc'        | Bukan bilangan bulat    | Diterima       |
  | '0'          | Di bawah atas minimal 1 | Diterima       |

  **Contoh yang Diuji:**
  -ID valid : 'index.php?id=1#contact'
  -ID yang tidak valid : 'index.php?id=abc#contact'
  -ID yang tidak valid : 'index.php?id=0#contact'

  **Catatan Hasil Pengujian:**
  ID Valid tidak menghasilkan pesan kesalahan karena parameternya tidak digantikan, nilai 'abc' dan
  '0' menghasilkan 'ID data tidak valid.'.

  **Status Pengujian:**
  berhasil

  **Catatan Kendala:**
  error karna salah penempatan dan kurang kata

   ## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement 

### 1. kueri SELECT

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
 
| Kondisi                   | Pesan aplikasi                           | 
| ------------------------- | ---------------------------------------- | 
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan.  | 
| Eksekusi kueri gagal      | Kueri pengambilan data gagal dijalankan. | 
| Hasil kueri gagal dibaca  | Hasil pengambilan data gagal dibaca.     | 
| Record tidak ditemukan    | Data dengan ID tersebut tidak ditemukan. | 
| Record ditemukan          | Data berhasil ditemukan.                 | 
 
### 4. Hasil Pengujian 
 
| ID yang Diuji | Kondisi Record        | Pesan Aktual                         | Hasil                 | 
| ------------- | --------------------- | ----------------------------         | --------------------- | 
| 1             | Record tersedia       | [Data berhasil ditemukan.]           | [Sesuai]              | 
| 122           | Record tidak tersedia | [Data dengan ID tsb tidak ditemukan] | [Sesuai]              | 
 
### 5. Catatan Hasil Pengujian
aplikasi berhasil mengambil record berdasarkan ID dan menampilkan pesan yang sesuai ketika record tidak ditemukan.
 
**Status pengujian:** Berhasil
 
**Catatan kendala:** 
"Tidak ada".

## G.1 Penentuan Sumber Nilai Formulir 
 
**Variabel yang digunakan:** 
 
| Variabel           | Fungsi                                                     | 
| ------------------ | ---------------------------------------------------------- | 
| `$modeEdit`        | Menentukan apakah URL memuat parameter `id`                | 
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT | 
| `$nilaiForm`       | Menentukan sumber nilai awal formulir                      | 
| `$oldInput`        | Mempertahankan masukan sebelumnya pada formulir tambah     | 
 
**Hasil pemeriksaan kode:** 
 - Kode pengambilan `$oldInput` dari session: Tetap tersedia 
 - Deklarasi `$modeEdit`: Sesuai
 - Deklarasi `$recordDitemukan`: Sesuai
 - Penentuan `$nilaiForm`: Sesuai
 
**Catatan hasil pemeriksaan:** 
berhasil.
 
**Status pemeriksaan:** Sesuai 
 
**Catatan kendala:** 
"Tidak ada".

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
 - 
 
**Status pemeriksaan:** Sesuai 
 
**Catatan kendala:** 
"Tidak ada".

## G.3 Penerapan Nilai Awal pada Input dan Textarea 
 
**Elemen formulir yang diperbarui:** 
 
| Elemen   | Sumber nilai             | Pengamanan keluaran | 
| -------- | ------------------------ | ------------------- | 
| Nama     | `$nilaiForm["nama"]`     | `bersihkan()`       | 
| Email    | `$nilaiForm["email"]`    | `bersihkan()`       | 
| Semester | `$nilaiForm["semester"]` | `bersihkan()`       | 
| Tanggal  | `$ nilaiForm["tanggal"]` | `bersihkan()`       | 
| Pesan    | `$nilaiForm["pesan"]`    | `bersihkan()`       | 
 
**Hasil pemeriksaan kode:** 
 - Input nama: Sesuai
 - Input email: Sesuai 
 - Input semester: Sesuai 
 - Input tanggal: Sesuai 
 - Textarea pesan: Sesuai 
 
**Catatan hasil pemeriksaan:** 
- 
 
**Status pemeriksaan:** Sesuai
 
**Catatan kendala:** 
"Tidak ada".

## G.4 Pengujian Prefill Radio, Checkbox, dan Select 
 
**Data pilihan pada record yang diuji:** 
 - ID record: [Isi ID record] 
 - Jenis pesan: Pertanyaan
 - Minat: HTML 
 - Program studi: Sistem Informasi
 
**Hasil pemeriksaan formulir edit:** 
 
| Elemen               | Data pada record        | Hasil tampilan        | 
| -------------------- | ----------------------- | --------------------- | 
| Radio jenis pesan    | [Nilai record]          | [Sesuai]              | 
| Checkbox HTML        | [Dipilih]               | [Sesuai]              | 
| Checkbox CSS         | [Dipilih]               | [Sesuai]              | 
| Select program studi | [Nilai record]          | [Sesuai]              | 
 
**Pemeriksaan formulir tambah:** 
 - Radio jenis pesan: Sesuai
 - Checkbox minat: Sesuai 
 - Select program studi: Sesuai 
 
**Catatan hasil pengujian:** 
sesuai dengan data record dan mekanisme old input pada formulir tambah tetap berfungsi. 
 
**Status pengujian:** Berhasil 
 
**Catatan kendala:** 
"Tidak ada".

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
berhasil  

**Batas implementasi P13:** 
Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan 
pada P14. 

**Status pengujian:** Berhasil 

**Catatan kendala:** 
"Tidak ada" 