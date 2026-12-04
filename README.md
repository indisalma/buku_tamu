// judul : Prediksi input modul 11.1 Memetakan kunci sebelum mengubah penerima
// tujuan : Mengetahui penggunaan name nama dan nama lengkap
// hasil : Pada saat "name=nama" diganti dengan "nama_lengkap=nama" maka nama yang diinputkan tidak muncul

# 11.3 Menguji satu nilai sebelum memperluasnya
Judul: Pengujian penerimaan satu kolom input
Tujuan: Memastikan proses.php dapat menerima input nama dari form, menghapus spasi tepi, dan menolak akses langsung metode GET.

Hasil pengujian:
W11-1: Input nama Rani, hasil output muncul Nama: Rani
W11-2: Input nama Rani dengan spasi didepan, hasilnya spasi didepan hilang dan output muncul Nama:Rani
W11-03: Membuka proses.php langsung dari address bar, hasil permintaan GET ditolak dengan status 405

# 11.6 Membuktikan Output dan Melihat Permintaan
Judul: Pengujian Integrasi Tiga Kolom Input  
Tujuan: Memastikan ketiga kolom input dapat diterima bersamaan, mempertahankan baris baru, dan menampilkan tag HTML sebagai teks biasa.

Hasil Pengujian:
W11-05: Input nama Rani, email rani@example.com, dan pesan Halo kampus, hasil nama, email, dan pesan tampil sesuai isian
W11-06: Input pesan <b>Halo</b>, hasil tag terlihat sebagai teks biasa dan tidak menjadi huruf tebal
W11-07: Input pesan dua baris, hasil baris baru tetap terlihat dua baris pada respons 
W11-08: Membuka ulang proses.php lewat address bar, hasil akses GET tetap ditolak dengan status 405

# Pengujian pratikum 12
Pengujian pada Praktikum 12 berfokus pada validasi sisi server di proses.php, meliputi pengecekan kolom kosong, validasi format email, serta pembatasan panjang karakter menggunakan mb_strlen().

W12-01: Mengirimkan nama, email, dan pesan sesuai ketentuan. Sistem meloloskan validasi dan menampilkan ringkasan data berhasil diterima.
W12-02: Mengirimkan kolom nama kosong atau hanya berisi spasi. Sistem menolak pengiriman dan menampilkan pesan nama wajib diisi.
W12-03: Mengirimkan email tanpa format yang sah. Sistem menolak melalui `filter_var()` dan menampilkan pesan format email tidak valid.
W12-04: Mengirimkan kolom pesan kosong atau hanya spasi. Sistem menggagalkan proses dan menampilkan pesan bahwa pesan wajib diisi.
W12-05: Mengirimkan nama tepat 80 karakter. Sistem menerima data karena masih sesuai batas maksimum.
W12-06: Mengirimkan nama 81 karakter dengan menonaktifkan pembatasan sisi peramban. Sistem menolak dan menampilkan pesan nama maksimal 80 karakter.
W12-07: Menguji pengiriman email 120 dan 121 karakter. Email 120 karakter diterima, sedangkan 121 karakter ditolak dengan pesan maksimal 120 karakter.
W12-08: Menguji pengiriman pesan 500 dan 501 karakter. Pesan 500 karakter diterima, sedangkan 501 karakter ditolak dengan pesan maksimal 500 karakter.
W12-09: Mengirimkan 80 karakter beraksen UTF-8 dan mengakses proses.php lewat metode GET. Karakter multi-byte lulus hitungan mb_strlen(), sedangkan akses GET tetap ditolak (status 405).
