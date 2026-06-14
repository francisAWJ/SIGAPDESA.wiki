# Tech Stack

- Front-end: Tailwind CSS
- Back-end: PHP murni
- Visualisasi pada halaman Home: Power BI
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