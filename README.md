<div align="center">

# Android ADB Debloater

**Kelola aplikasi bawaan Android dari Windows — tanpa root.**

[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](https://github.com/bangmujer/android-adb-debloater)
[![Batchfile](https://img.shields.io/badge/Batchfile-4D4D4D?logo=windowsterminal&logoColor=white)](https://github.com/bangmujer/android-adb-debloater)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

## Ringkasan

Android ADB Debloater adalah script batch interaktif untuk Windows yang mempermudah pengelolaan aplikasi di HP Android melalui ADB (Android Debug Bridge). Tool ini membantu menghapus aplikasi bawaan (bloatware), membersihkan cache, dan mengelola paket aplikasi — tanpa akses root dan tanpa unlock bootloader.

Tool ini dirancang agar *plug-and-play*: saat pertama kali dijalankan, tool otomatis memeriksa dan mengunduh Android Platform Tools resmi dari Google jika ADB belum terinstal di PC Anda. Semua penghapusan dilakukan di level pengguna (`--user 0`), sehingga aplikasi sistem tidak benar-benar terhapus dari partisi sistem dan dapat dipulihkan kembali.

Tool ini ditujukan untuk pengguna Windows yang ingin membersihkan HP Android mereka sendiri dengan cara yang terkendali dan dapat dibatalkan.

## Tangkapan Layar

Belum ada tangkapan layar di repositori ini. Tangkapan layar berikut direncanakan untuk ditambahkan:

1. Menu utama tool di jendela CMD.
2. Hasil pengecekan perangkat terhubung.
3. Daftar aplikasi sistem yang aman dihapus hasil pemindaian.
4. Konfirmasi penghapusan bloatware otomatis.

## Fitur

### Koneksi dan Deteksi

- Memeriksa perangkat Android yang terhubung melalui ADB.
- Menampilkan daftar perangkat yang terhubung (`adb devices`) — periksa sendiri bahwa perangkat berstatus `device` sebelum menjalankan tindakan lain; tidak ada pemeriksaan otomatis sebelum tiap menu.
- Mengunduh Android Platform Tools resmi dari Google secara otomatis jika ADB belum tersedia.

### Daftar dan Analisis Aplikasi

- Menampilkan daftar aplikasi pengguna (yang diinstal sendiri).
- Menampilkan daftar semua aplikasi sistem bawaan pabrik.
- Memindai aplikasi sistem dan menandai yang termasuk dalam daftar aman dihapus.

### Hapus Bloatware

- **Scan dan hapus otomatis:** memindai HP, membandingkannya dengan daftar bloatware umum (misalnya Google Play Movies, Facebook App Manager, AR Lens), lalu menghapus semuanya sekaligus setelah konfirmasi Anda.
- **Hapus manual:** menghapus aplikasi spesifik berdasarkan nama paket, beberapa paket sekaligus dengan pemisah spasi.

### Pulihkan Aplikasi

- Mengembalikan aplikasi sistem yang tidak sengaja terhapus, tanpa perlu factory reset.

### Perawatan

- **Bersihkan cache:** membersihkan file cache dari semua aplikasi. Aman — tidak menghapus akun, login, atau data penting.
- **Hapus data aplikasi (`pm clear`):** mereset aplikasi ke kondisi awal seperti baru diunduh. Berisiko tinggi: semua data login dan pengaturan di dalam aplikasi akan hilang.

### Utilitas

- Mengekspor daftar aplikasi di HP ke file `.txt` di PC untuk dibaca atau disalin.
- Reboot perangkat: normal, recovery, atau bootloader (fastboot).

### Kustomisasi

Anda tidak perlu mengedit file `.bat` untuk menambah target bloatware. Saat pertama kali dijalankan, tool otomatis membuat file `bloatware_list.txt` di folder yang sama. Buka file tersebut dan tambahkan nama paket yang ingin dihapus — satu paket per baris atau dipisah spasi.

## Keamanan — Baca Dahulu

> **Menghapus paket sistem yang penting dapat menyebabkan ketidakstabilan, aplikasi error, atau bootloop.** Gunakan daftar aman dihapus dan menu pemindaian terlebih dahulu. Jangan menghapus paket yang tidak Anda kenali.

- **Penghapusan bersifat reversibel.** Tool ini hanya melakukan uninstall di level pengguna (`--user 0`): aplikasi dihapus untuk pengguna saat ini (`--user 0`), bukan dihapus dari partisi sistem. Aplikasi dapat dipulihkan melalui menu Restore.
- **Jika sistem menjadi error setelah menghapus aplikasi,** pulihkan paket tersebut melalui menu Restore. Sebagai jalan terakhir, HP dapat dikembalikan dengan factory reset melalui Recovery Mode.
- **Hapus data aplikasi (`pm clear`) berisiko tinggi.** Fitur ini menghapus semua data, login, pengaturan, dan riwayat di dalam aplikasi yang dipilih. Gunakan hanya jika Anda yakin.
- **Periksa script sebelum menjalankannya.** Buka `debloater.bat` di Notepad dan baca isinya. Jangan menjalankan script dari sumber yang tidak Anda percayai.
- **Cadangkan data penting Anda** sebelum melakukan perubahan pada perangkat.

## Kompatibilitas

| Kebutuhan | Keterangan |
|---|---|
| PC / Laptop | Windows |
| HP | Android dengan USB Debugging aktif |
| Koneksi | Kabel data USB |
| Akses perangkat | Tanpa root, tanpa unlock bootloader |
| ADB | Android Platform Tools (diunduh otomatis jika belum ada) |

Tidak ada batasan versi Android atau Windows yang didokumentasikan. Jika Anda menguji tool ini pada versi tertentu, silakan laporkan hasilnya melalui Issues.

## Prasyarat

Sebelum memulai, pastikan:

1. Anda menggunakan PC atau laptop dengan OS **Windows**.
2. HP terhubung ke PC menggunakan kabel data USB.
3. **USB Debugging** di HP sudah **aktif**. Cara mengaktifkannya: buka Pengaturan > Tentang Ponsel > ketuk **Build Number** 7 kali > buka Opsi Pengembang / Developer Options > aktifkan USB Debugging.
4. Saat HP dicolokkan ke PC, jika muncul notifikasi **"Allow USB Debugging?"** di layar HP, centang **Always allow** lalu ketuk **OK**.

## Instalasi

### Metode 1: Satu Perintah di CMD (Paling Cepat)

1. Tekan `Windows + R`, ketik `cmd`, lalu tekan **Enter**.
2. Salin dan tempel perintah berikut, lalu tekan **Enter**:

   ```cmd
   curl -sL https://raw.githubusercontent.com/bangmujer/android-adb-debloater/main/debloater.bat -o debloater.bat && debloater.bat
   ```

3. Tool akan terunduh dan langsung terbuka.

### Metode 2: Unduh Manual

1. Di halaman GitHub ini, klik file `debloater.bat`.
2. Klik tombol **Download raw file** (ikon panah ke bawah) di pojok kanan atas area kode.
3. Simpan file di folder mana saja di PC Anda (misalnya Desktop).
4. Klik dua kali file `debloater.bat` tersebut untuk membukanya.

### Rilis

Belum ada rilis yang diterbitkan. Script didistribusikan sebagai satu file `debloater.bat` dari branch `main`. Halaman rilis: [Releases](https://github.com/bangmujer/android-adb-debloater/releases).

## Panduan Penggunaan

Saat program terbuka, Anda akan melihat menu berikut. Gunakan menu 1 terlebih dahulu untuk memastikan HP terdeteksi — harus ada tulisan `device` di samping nomor seri HP. Jika tertulis `unauthorized`, periksa layar HP dan izinkan USB Debugging.

| Menu | Fungsi |
|---|---|
| 1. Cek Device Terhubung | Memastikan HP terdeteksi oleh ADB |
| 2. Lihat Daftar Aplikasi | Daftar aplikasi pengguna, aplikasi sistem, atau aplikasi sistem yang aman dihapus |
| 3. Scan & Hapus Bloatware (Auto) | Pindai dan hapus bloatware dari daftar sekaligus setelah konfirmasi (`Y`) |
| 4. Hapus Aplikasi Manual | Hapus paket spesifik, beberapa sekaligus dipisah spasi (contoh: `com.google.ar.lens com.facebook.katana`) |
| 5. Restore Aplikasi | Pulihkan aplikasi sistem yang terhapus |
| 6. Bersihkan Semua Cache | Bersihkan cache semua aplikasi (aman) |
| 7. Hapus Data App / `pm clear` | Reset aplikasi ke kondisi awal — **risiko tinggi**, semua data aplikasi hilang |
| 8. Export Daftar Aplikasi | Simpan daftar aplikasi ke file `.txt` di PC |
| 9. Reboot Device | Restart ke mode normal, recovery, atau bootloader (fastboot) |

Detail pemecahan masalah ada di [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Pengembangan

Tidak ada langkah build. Proyek ini terdiri dari satu script batch (`debloater.bat`) yang dijalankan langsung di Windows.

- **Prasyarat:** Windows, editor teks, dan perangkat Android (atau emulator) dengan USB Debugging untuk pengujian.
- **Mengubah daftar bloatware bawaan:** edit `bloatware_list.txt` yang dibuat otomatis saat pertama kali menjalankan tool, atau ajukan perubahan melalui pull request.
- **Menguji perubahan:** uji pada perangkat cadangan terlebih dahulu. Jangan menguji penghapusan paket sistem pada perangkat utama Anda.
- **Kontribusi:** perbaikan dokumentasi dan penambahan daftar bloatware yang terverifikasi dapat dikirim melalui pull request.

## Privasi dan Keamanan

- Tool berjalan lokal di PC Anda; perintah dikirim ke HP melalui kabel USB. Tidak ada akun atau layanan cloud yang terlibat.
- Satu-satunya akses internet yang dilakukan tool adalah mengunduh Android Platform Tools resmi dari Google saat pertama kali dijalankan, jika ADB belum terinstal.
- Daftar aplikasi yang diekspor tersimpan sebagai file `.txt` lokal di PC Anda.
- Tool tidak meminta kredensial apa pun. Jangan pernah memasukkan kata sandi atau data sensitif ke dalam jendela CMD.

## Dokumentasi

- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — perangkat tidak terdeteksi, status `unauthorized`, pemulihan aplikasi, dan masalah umum lainnya.

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE). Copyright (c) 2026 Bang Mujer.

---

Maintained by Bang Mujer — MJR LABS.
