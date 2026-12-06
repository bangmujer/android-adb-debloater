# Troubleshooting

Panduan pemecahan masalah untuk Android ADB Debloater. Jika masalah Anda tidak ada di sini, silakan laporkan melalui [Issues](https://github.com/bangmujer/android-adb-debloater/issues).

## Perangkat Tidak Terdeteksi

**Gejala:** menu "Cek Device Terhubung" tidak menampilkan nomor seri HP, atau daftar perangkat kosong.

1. Pastikan kabel yang digunakan adalah kabel **data** USB, bukan kabel charge saja. Coba kabel dan port USB lain.
2. Pastikan **USB Debugging** sudah aktif di HP (Pengaturan > Tentang Ponsel > ketuk **Build Number** 7 kali > Opsi Pengembang > aktifkan USB Debugging).
3. Periksa layar HP: jika muncul notifikasi **"Allow USB Debugging?"**, centang **Always allow** lalu ketuk **OK**.
4. Cabut dan colokkan kembali kabel USB, lalu jalankan menu 1 lagi.
5. Pastikan tidak ada software lain (misalnya Mi PC Suite, Samsung Kies, atau tool ADB lain) yang sedang memakai koneksi ADB pada saat yang sama.

## Status `unauthorized`

**Gejala:** di samping nomor seri HP tertulis `unauthorized`, bukan `device`.

Perangkat terdeteksi tetapi belum memberikan izin. Periksa layar HP dan izinkan USB Debugging (centang **Always allow**). Jika notifikasi izin tidak muncul, cabut kabel USB, matikan lalu aktifkan kembali USB Debugging, kemudian colokkan kabel lagi.

## ADB Tidak Ditemukan / Gagal Mengunduh Platform Tools

**Gejala:** tool melaporkan ADB belum ditemukan dan pengunduhan gagal.

1. Pastikan PC terhubung ke internet.
2. Jika pengunduhan otomatis tetap gagal, unduh Android Platform Tools secara manual dari [developer.android.com/tools/adb](https://developer.android.com/tools/adb), ekstrak, dan pastikan folder `platform-tools` berada di folder yang sama dengan `debloater.bat` atau sudah ada di `PATH` Windows.

## Aplikasi Terhapus Tanpa Sengaja

**Gejala:** aplikasi sistem hilang atau sistem menjadi error setelah penghapusan.

Gunakan menu **Restore Aplikasi** dan masukkan nama paket aplikasi tersebut. Penghapusan yang dilakukan tool ini hanya di level pengguna (`--user 0`), sehingga aplikasi dapat dipulihkan tanpa factory reset.

## HP Error atau Bootloop Setelah Menghapus Paket Sistem

**Gejala:** HP tidak bisa masuk ke sistem setelah menghapus paket sistem yang penting.

1. Coba pulihkan paket tersebut melalui menu Restore jika HP masih bisa terhubung ke ADB.
2. Sebagai jalan terakhir, lakukan **factory reset melalui Recovery Mode**. Cara masuk ke Recovery Mode berbeda untuk tiap merek HP — periksa panduan resmi untuk perangkat Anda. Factory reset akan menghapus semua data di HP.

## Cache Tidak Berkurang / Aplikasi Tetap Lambat

Membersihkan cache hanya menghapus file sementara. Jika aplikasi tetap bermasalah, masalahnya bukan pada cache — periksa penyimpanan HP atau pertimbangkan untuk menghapus data aplikasi (menu 7, berisiko tinggi karena semua data aplikasi akan hilang).

## Menu `pm clear` Meminta Konfirmasi Berulang

Menu Hapus Data App meminta konfirmasi eksplisit sebelum berjalan. Ini disengaja: `pm clear` menghapus semua data, login, pengaturan, dan riwayat aplikasi yang dipilih. Batalkan jika Anda tidak yakin.

## Perintah Satu Baris Gagal di CMD

Jika Metode 1 (satu perintah di CMD) gagal, gunakan Metode 2 (unduh manual) dari README. Pastikan perintah disalin secara lengkap dalam satu baris dan CMD dijalankan dari folder tempat Anda ingin menyimpan file.
