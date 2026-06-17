# Tech Stack

- Front-end: Tailwind CSS
- Back-end: PHP murni
- Visualisasi pada halaman Home: Power BI, Chart.js
- Peta pada Peta Sebaran Evakuasi: LeafletJS

# Gambaran Umum Struktur Website

Pada saat ini, SIGAP DESA memiliki dua role, yaitu role Warga dan role Admin. Warga hanya dapat mengakses halaman Profil Saya, yang berfungsi untuk mengakses dan mengedit data warga tersebut.

Role Admin dapat mengakses tiga halaman utama: Home, Input Data Penduduk, dan Peta Sebaran Evakuasi. 

**Home** digunakan untuk mengakses dashboard visualisasi. Dashboard visualisasi menunjukkan informasi seperti jumlah ibu hamil, jumlah Kartu Keluarga yang terdaftar, dan grafik-grafik seperti bar plot dan pie chart yang menunjukkan sebaran jenis kelamin penduduk dan kelompok usia.

**Input Data Penduduk** digunakan untuk menginput data seorang user dengan role Warga. Selain penginputan manual, Admin dapat juga memasukkan data melalui tombol Upload CSV. Tombol Lihat Daftar Warga dapat digunakan untuk melihat semua data warga.

**Peta Sebaran Evakuasi** digunakan untuk melihat lokasi penduduk dan melihat zona rawan bencana.

## login.php
Halaman ini digunakan untuk mengakses website SIGAP DESA. Tipe akun yang dapat dipilih ada dua, yaitu Admin dan Warga. Untuk user dengan role Warga, username dan password yang digunakan adalah NIK dan tanggal lahir (dengan format ddmmyyyy) yang ada pada sistem. Username dan password untuk role Admin dapat diminta dari Abah. 

## warga_dashboard.php
Halaman ini hanya dapat diakses oleh user dengan role Warga. User dapat melihat dan mengedit data berikut:
- NIK (tidak dapat diedit)
- Nama Lengkap
- Nomor Telepon
- Pekerjaan
Jika ada perubahan yang telah dibuat, perubahan tersebut dapat langsung disimpan dengan menekan tombol Update Data. Perubahan langsung dapat dilihat di halaman warga_dashboard.php dan daftar_warga.php. Sidebar dari halaman ini hanya menampilkan tombol Profil Saya (warga_dashboard.php) dan Logout.

## index.php (Home)
Halaman ini adalah dashboard utama yang hanya dapat diakses oleh user dengan role Admin. Jika belum login sebagai Admin, user akan otomatis diarahkan kembali ke login.php. Halaman ini menampilkan ringkasan dan visualisasi data kependudukan, dengan tiga kartu statistik di bagian atas:

* Total Warga Terdaftar — jumlah seluruh warga.
* Ibu Hamil — jumlah warga dengan status kehamilan aktif.
* KK Terdaftar — jumlah Kartu Keluarga yang tercatat.

Di bawahnya terdapat empat grafik, yaitu sebaran Jenis Kelamin (doughnut chart), Kelompok Usia yang dibagi menjadi Anak-anak (<18 tahun), Dewasa (18–59 tahun), dan Lansia (≥60 tahun) (bar chart), sebaran Agama (pie chart), dan Top 5 Pekerjaan (bar chart horizontal).
Seluruh angka dan grafik dapat disaring melalui panel Filter Data Visualisasi. Filter tersedia berdasarkan Provinsi, Kabupaten, Kecamatan, Desa, RT, dan RW. Dropdown wilayah bersifat cascading (pilihan Kabupaten baru muncul setelah Provinsi dipilih, dan seterusnya). Saat tombol Terapkan Filter ditekan, kartu statistik dan grafik diperbarui secara langsung tanpa memuat ulang halaman (menggunakan AJAX). Tombol Reset mengembalikan tampilan ke data tanpa filter. Selain itu, terdapat tombol Kontributor yang menampilkan modal berisi daftar kontributor proyek.

## input_data.php (Input Data Penduduk)
Halaman ini hanya dapat diakses oleh Admin dan digunakan untuk menginput data seorang user dengan role Warga. Di bagian atas terdapat tombol Upload CSV dan Lihat Daftar Warga (daftar_warga.php). Form penginputan manual dibagi menjadi beberapa bagian:

* Data Identitas — NIK, Nama Lengkap, Tempat Lahir, Tanggal Lahir, dan Jenis Kelamin.
* Data Pribadi — Golongan Darah, Agama, dan Status Perkawinan.
* Data Kontak & Pekerjaan — Pekerjaan, Nomor Telepon, Jenis Penghasilan, dan Status Domisili.
* Data Kesehatan — Status Kehamilan, Perkiraan Tanggal Lahir, serta Kategori dan Keterangan Disabilitas.
* Data Keluarga & Domisili — Nomor KK dan penanda apakah warga merupakan Kepala Keluarga. Jika Nomor KK belum terdaftar, sistem akan membuat data Keluarga baru secara otomatis.
* Data Alamat — Alamat Lengkap, Provinsi, Kabupaten, Kecamatan, Desa (dropdown cascading), RT, RW, jenis konstruksi rumah, serta status zona rawan bencana (Tsunami, Longsor, Banjir, Pergerakan Tanah, Gunung Meletus, Kekeringan, dan Puting Beliung). Pada bagian ini terdapat peta LeafletJS untuk menentukan titik koordinat rumah: Admin dapat mengklik atau menyeret marker pada peta, atau mencari lokasi berdasarkan nama, sehingga kolom Latitude dan Longitude terisi otomatis.

Saat disimpan, data dimasukkan ke dalam satu transaksi database (rumah, keluarga, lalu warga) sehingga apabila salah satu proses gagal, seluruh perubahan dibatalkan.

Tombol Upload CSV membuka modal untuk mengimpor banyak data warga sekaligus. Modal ini menampilkan format kolom CSV yang diperlukan dan menyediakan tautan Download Template CSV. File dapat diunggah dengan klik atau drag-and-drop, lalu diproses oleh proses_upload_csv.php, dengan indikator progres serta ringkasan hasil dan daftar error impor.

## daftar_warga.php (Daftar Warga)
Halaman ini menampilkan seluruh data warga dalam bentuk tabel (menggunakan DataTables, sehingga mendukung pencarian, pengurutan, dan paginasi). Halaman ini diakses melalui tombol Lihat Daftar Warga pada input_data.php. Di bagian atas tersedia tombol Tambah Data Warga dan Kembali ke Input Data yang keduanya mengarah ke input_data.php.

Tersedia panel Filter Data berdasarkan Provinsi, Kabupaten, Kecamatan, Desa (dropdown cascading), RT, dan RW. Tabel menampilkan kolom seperti NIK, Nama, Tempat/Tanggal Lahir, Jenis Kelamin, Alamat, RT/RW, wilayah administratif, Golongan Darah, Agama, Status Perkawinan, dan Pekerjaan. Pada kolom Aksi, setiap baris memiliki tombol untuk melihat laporan (report.php), mengedit data (edit_warga.php), dan menghapus data (hapus_warga.php, dengan konfirmasi terlebih dahulu).

## peta_sebaran.php (Peta Sebaran Evakuasi)
Halaman ini hanya dapat diakses oleh Admin dan digunakan untuk melihat lokasi penduduk serta zona rawan bencana di atas peta LeafletJS. Hanya rumah yang memiliki koordinat (latitude dan longitude) yang ditampilkan. Setiap rumah ditandai sebagai sebuah marker, dan warna marker membedakan kelompok warga yang menempatinya. Kelompok rentan ditentukan secara otomatis dari data, yaitu Lansia (≥60 tahun), Balita (≤5 tahun), Ibu Hamil, dan Disabilitas; rumah tanpa anggota kelompok rentan ditampilkan sebagai Warga Umum. Saat marker diklik, muncul popup berisi detail rumah (nama keluarga, alamat, RT/RW) dan rincian jumlah anggota per kelompok.

Pada panel Saring Data di sisi kanan, Admin dapat menampilkan atau menyembunyikan kelompok tertentu (Warga Umum, Lansia, Balita, Ibu Hamil, Disabilitas, dan Titik Evakuasi) serta menyaring berdasarkan RW. Panel ini juga menampilkan ringkasan statistik (Total Warga, Lansia, Balita, Ibu Hamil, Disabilitas) yang menyesuaikan dengan filter aktif. Terdapat kotak pencarian untuk mencari berdasarkan nama keluarga, NIK, atau RT/RW, serta tombol pengganti tampilan peta (Jalanan, Gelap, dan Satelit).

Halaman ini juga mendukung titik evakuasi. Admin dapat menambahkan titik evakuasi baru dengan klik dua kali pada peta, lalu mengisi modal berisi Nama Lokasi, koordinat (terisi otomatis), Kapasitas, dan Keterangan. Data titik evakuasi dimuat melalui get_evakuasi.php dan disimpan melalui simpan_evakuasi.php, kemudian ditampilkan sebagai marker khusus di peta.