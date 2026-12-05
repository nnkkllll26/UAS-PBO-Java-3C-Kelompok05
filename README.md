# CarWashApp

Sistem Manajemen Car Wash dan Auto Detailing berbasis Java Swing dan basis data MySQL atau MariaDB.

Proyek Ujian Akhir Semester (UAS) mata kuliah Pemrograman Berorientasi Objek (SYS61516), Program Studi S1 Sistem Informasi, Fakultas Ilmu Komputer, Universitas Singaperbangsa Karawang. Dosen pengampu: Taufik Ridwan.

## Identitas Kelompok

Kelompok 05, Kelas 3C

| Nama | NIM |
|---|---|
| Nikel Pancaran Suryaman | 2510631250042 |
| Audryan Nafil Rizky Aulia | 2510631250027 |
| Gathan Abramovic | 2510631250063 |

## Tema Proyek

Sistem Manajemen Car Wash dan Auto Detailing (tema nomor 10 pada soal UAS).

## Deskripsi Singkat Aplikasi

CarWashApp adalah aplikasi desktop untuk mengelola operasional usaha cuci kendaraan. Setiap kendaraan yang datang dicatat sebagai antrean dengan nomor otomatis (A001, A002, dan seterusnya). Harga dan estimasi waktu selesai dihitung dari paket cuci dan jenis kendaraan, washer yang mengerjakan dipantau statusnya, dan pendapatan dapat direkap per periode tanggal. Struk transaksi dan laporan pendapatan dapat disimpan sebagai PDF.

| Modul | Fungsi |
|---|---|
| Data Pelanggan | Tambah, ubah, hapus, dan cari pelanggan |
| Data Kendaraan | Tambah, ubah, hapus, dan cari kendaraan (validasi plat nomor, pemilik, jenis) |
| Paket Cuci | Daftar paket (reguler, hydraulic, nano coating) beserta harga dasar dan durasi |
| Antrean dan Transaksi | Tambah antrean, mulai proses dengan washer, selesaikan, batalkan, cetak struk PDF |
| Laporan Pendapatan | Filter periode tanggal, total pendapatan, cetak, dan ekspor PDF |

## Penerapan 4 Pilar PBO

| Pilar | Penerapan |
|---|---|
| Encapsulation | Atribut `private` dengan getter dan setter berisi validasi pada `Pelanggan`, `Kendaraan`, dan `Transaksi` |
| Inheritance | `CuciReguler`, `CuciHydraulic`, dan `NanoCoating` mewarisi `PaketCuci`. Semua frame mewarisi `JFrame` |
| Polymorphism | Method `hitungHarga()` di-override pada tiap subclass `PaketCuci`, dipanggil lewat tipe induk pada `Transaksi.baru()` |
| Abstraction | `abstract class PaketCuci` dan `interface Cetakable` (diimplementasi `Transaksi`) |

## Kebutuhan Sistem

| Komponen | Versi |
|---|---|
| JDK | 11 atau lebih baru (diuji dengan JDK 21) |
| DBMS | MySQL atau MariaDB (diuji pada MariaDB 10.11), bisa lewat XAMPP |
| Driver JDBC | MySQL Connector/J 26.10.0 (sudah disertakan di `release/lib/`) |

## Langkah Menjalankan Program

1. Aktifkan server MySQL atau MariaDB (misalnya lewat XAMPP).
2. Impor `database/carwash.sql` (lewat phpMyAdmin tab Import, atau `mysql -u root -p < database/carwash.sql`). Skrip ini membuat database `carwash_db` beserta data awal. Perhatian, skrip menghapus dan membuat ulang semua tabel.
3. Koneksi bawaan memakai pengguna `root` tanpa password pada `localhost`. Jika berbeda, ubah konstanta `URL`, `USER`, dan `PASSWORD` pada `src/carwash/config/DatabaseConnection.java`, lalu buat ulang jar (lihat bagian di bawah).
4. Jalankan aplikasi dari folder `release`:

```
cd release
java -jar CarWashApp.jar
```

Folder `lib` harus tetap berada di samping `CarWashApp.jar` karena berisi driver MySQL. Jika koneksi berhasil, Menu Utama menampilkan tulisan **Database: terhubung**.

### Menjalankan dari kode sumber

Dari folder utama repositori (Linux atau macOS):

```
javac -d out $(find src -name '*.java')
java -cp "out:release/lib/*" carwash.view.MenuUtama
```

Di Windows, gunakan `;` sebagai pengganti `:` pada classpath. Daftar berkas sumber dibuat dengan `dir /s /b src\*.java > sumber.txt`, lalu `javac -d out @sumber.txt`. Di VS Code, tambahkan `release/lib/mysql-connector-j-26.10.0.jar` ke Referenced Libraries dan jalankan class `carwash.view.MenuUtama`.

### Membuat ulang berkas jar

Buat berkas `manifest.txt` berisi dua baris berikut (dengan baris kosong di akhir):

```
Main-Class: carwash.view.MenuUtama
Class-Path: lib/mysql-connector-j-26.10.0.jar
```

Lalu jalankan `jar cfm release/CarWashApp.jar manifest.txt -C out .`

## Struktur Repositori

```
UAS-PBO-Java-3C-Kelompok05/
|-- README.md
|-- src/carwash/          kode sumber Java
|   |-- config/           koneksi JDBC
|   |-- dao/              akses data ke database
|   |-- exception/        exception khusus
|   |-- model/            kelas model (4 pilar PBO)
|   |-- util/             format dan pembuat PDF
|   `-- view/             tampilan Java Swing
|-- database/             carwash.sql (struktur tabel dan data awal)
|-- docs/
|   |-- laporan/          laporan akhir (PDF)
|   `-- perancangan/      Class Diagram lengkap dan ringkas, ERD (PNG)
|-- release/              CarWashApp.jar dan lib/ (MySQL Connector/J)
|-- screenshot/           tangkapan layar aplikasi
`-- presentasi-progres/   slide presentasi
```

## Dokumentasi

- Laporan akhir: `docs/laporan/Laporan-Akhir-UAS-PBO-CarWashApp.pdf` (Class Diagram, potongan kode, dan Black-Box Testing)
- Class Diagram lengkap resolusi tinggi: `docs/perancangan/class-diagram-lengkap.png`
- Class Diagram ringkas: `docs/perancangan/class-diagram-ringkas.png`
- ERD: `docs/perancangan/erd-carwash.png`
