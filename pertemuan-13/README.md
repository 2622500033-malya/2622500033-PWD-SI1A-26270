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
  -IDyan tidak valid : 'index.php?id=0#contact'

  **Catatan Hasil Pengujian:**
  ID Valid tidak menghasilkan pesan kesalahan karena parameternya tidak digantikan, nilai 'abc' dan
  '0' menghasilkan 'ID data tidak valid.'.

  **Status Pengujian:**
  berhasil

  **Catatan Kendala:**
  error karna salah penempatan dan kurang kata