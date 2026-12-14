# GrafikaKomputer_TataSurya

Proyek ini menggunakan Three.js r160 untuk menampilkan objek-objek tata surya beserta animasi rotasi, revolusi, transformasi geometris, hierarki objek induk–anak, dan interaksi kamera secara langsung melalui browser.
Deskripsi Proyek
Taman Sains Tata Surya 3D merupakan aplikasi pembelajaran visual yang membantu pengguna memahami konsep gerak benda langit, khususnya perbedaan antara rotasi dan revolusi.

Aplikasi menampilkan Matahari, Bumi, Bulan, Mars, satelit buatan, dan wahana pengamat dalam satu lingkungan tiga dimensi. Setiap objek disusun menggunakan geometri primitif dan hierarki objek sehingga transformasi pada objek induk dapat memengaruhi objek turunannya.

Selain visualisasi, pengguna dapat mengubah sudut pandang kamera, memilih jenis proyeksi, mengatur kecepatan animasi, mengubah pencahayaan, serta melihat informasi transformasi melalui panel telemetri.
Fitur Utama
- Visualisasi objek 3D: Menampilkan Matahari, Bumi, Bulan, Mars, satelit buatan, dan wahana pengamat.
- Hierarki objek induk–anak: Menerapkan hubungan hierarki pada sistem Bumi, Bulan, dan satelit.
- Transformasi geometris: Menampilkan perubahan translasi, rotasi, dan skala pada sistem Bumi melalui keadaan A dan B.
- Animasi rotasi dan revolusi: Menjalankan pergerakan benda langit berdasarkan waktu simulasi.
- Kamera interaktif: Mendukung orbit, pan, dan zoom.
- Dua jenis proyeksi kamera: Perspektif dan ortografis.
- Pencahayaan dinamis: Menyediakan mode cahaya Matahari dan lingkungan terang.
- Kontrol animasi: Mendukung jeda, lanjut, langkah waktu, dan pengaturan kecepatan.
- Elemen visual pendukung: Menampilkan lintasan orbit, sumbu rotasi, label objek, latar bintang, dan alas grid.
- HUD atau telemetri: Menampilkan informasi posisi lokal, posisi dunia, jarak induk–anak, serta sudut rotasi.
- Screenshot: Menyimpan tampilan aplikasi dalam format PNG.
Teknologi yang Digunakan
Teknologi	Kegunaan
HTML5	Struktur aplikasi web
CSS3	Pengaturan tampilan dan antarmuka
JavaScript ES Modules	Logika aplikasi dan interaksi
Three.js r160	Pemodelan dan visualisasi 3D
WebGL	Rendering grafis 3D
OrbitControls	Pengaturan sudut pandang kameraPersyaratan Sistem
Untuk menjalankan aplikasi, diperlukan:
- Browser modern yang mendukung WebGL dan JavaScript ES Modules.
- Koneksi internet untuk memuat pustaka Three.js dari CDN.
- Perangkat yang mendukung akselerasi grafis WebGL.
Aplikasi menggunakan mekanisme pemuatan CDN cadangan melalui jsDelivr dan unpkg.
Cara Menjalankan Aplikasi
1. Clone repositori:
   git clone <URL_REPOSITORI>
2. Masuk ke direktori proyek:
   cd <NAMA_REPOSITORI>
3. Jalankan file tubes_grafika.html menggunakan server lokal, misalnya melalui ekstensi Live Server pada Visual Studio Code.
4. Buka alamat lokal yang diberikan Live Server melalui browser.
5. Tunggu hingga aplikasi selesai memuat dan visualisasi tata surya muncul.
Catatan: Koneksi internet diperlukan untuk mengunduh pustaka Three.js dari CDN. Jika aplikasi tidak dapat dimuat, periksa koneksi internet dan dukungan WebGL pada browser.
Panduan Kontrol Aplikasi
Kontrol	Fungsi
Seret mouse kiri	Memutar sudut pandang kamera (Orbit)
Seret mouse kanan	Menggeser sudut pandang (Pan)
Roda mouse	Memperbesar atau memperkecil tampilan (Zoom)
Spasi	Jeda atau lanjutkan animasi
.	Maju satu langkah waktu saat animasi dijeda
[	Mengurangi kecepatan simulasi
]	Menambah kecepatan simulasi
C	Mengganti proyeksi perspektif dan ortografis
R	Mengembalikan kamera ke posisi awal
L	Mengganti mode pencahayaan
T	Mengganti transformasi sistem Bumi antara keadaan A dan B
O	Menampilkan atau menyembunyikan lintasan orbit
X	Menampilkan atau menyembunyikan sumbu rotasi
N	Menampilkan atau menyembunyikan label objek
S	Menyimpan screenshot dalam format PNG
H	Menyembunyikan atau menampilkan panel antarmukaStruktur Repositori

Anggota Kelompok
Proyek ini dikerjakan oleh mahasiswa Program Studi Informatika, Universitas Atma Jaya Yogyakarta.
No.	Nama	NPM	Tanggung Jawab
1	Adna Devin Aryadana	230712346	Pemodelan, tata letak, primitif, dan hierarki objek
2	Axel Nathaniel Kurniawan	230712382	Transformasi geometris, titik poros, kamera, dan proyeksi
3	Farhan Januarizal	230712388	Animasi, interaksi, pencahayaan, dan HUD
4	Hizkia Satria Mahambara	230712337	Integrasi, pengujian, README, dan demoTujuan Pembelajaran
Melalui proyek ini, mahasiswa menerapkan konsep-konsep grafika komputer, meliputi:
1. Pemodelan objek tiga dimensi menggunakan geometri primitif.
2. Penerapan hierarki objek induk–anak.
3. Implementasi transformasi geometris berupa translasi, rotasi, dan skala.
4. Perbandingan proyeksi perspektif dan ortografis.
5. Penerapan pencahayaan pada lingkungan 3D.
6. Pembuatan animasi berbasis waktu.
7. Implementasi interaksi pengguna pada aplikasi visualisasi 3D.
Lisensi
Proyek ini dikembangkan untuk keperluan akademik sebagai bagian dari Tugas Besar mata kuliah Grafika Komputer.

Three.js merupakan pustaka pihak ketiga yang digunakan dalam proyek ini dan memiliki lisensi tersendiri.
