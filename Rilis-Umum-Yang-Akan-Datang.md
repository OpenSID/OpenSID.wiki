##  Rilis Umum = (Rilis Premium - 6 Bulan)

Rilis Premium akan digabung ke Rilis Umum dengan jeda enam bulan setelah lunas. Yaitu Rilis Umum persis sama dengan Rilis Premium, hanya versi 6 bulan sebelumnya. 

Jadi kalau ingin memanfaatkan fitur baru lebih dulu, sebaiknya berlangganan Premium. Kalau sabar menunggu enam bulan, cukup gunakan Rilis Umum.

Tapi kalau ingin ikut membantu mengembangkan OpenSID, sebagai desa yg komit pada pemanfaatan SID, maka perlu berlangganan Premium. Dengan berlangganan Premium, desa anda akan membantu menjamin OpenSID terus dikembangkan. Informasi berlangganan Fitur Premium ada di https://opendesa.id/mengonlinekan-opensid/.

Sebagai informasi bagi pengguna, berikut ini didaftarkan fitur Rilis Premium yang akan digabung ke Rilis Umum yang akan datang.

## Masa Transisi dari jeda 3-bulan menjadi 6-bulan

Pada Rilis Umum v21.03, telah digabung Rilis Premium v20.11-premium, berdasarkan jeda 3-bulan yang berlaku pada saat itu. Jeda dari Rilis Premium ke Rilis Umum sekarang telah diubah menjadi 6-bulan.

Rilis Umum v21.04: Tidak ada penambahan fitur, karena dalam masa transisi dari jeda 3-bulan menjadi 6-bulan.

Rilis Umum v21.05: Tidak ada penambahan fitur, karena dalam masa transisi dari jeda 3-bulan menjadi 6-bulan.

Rilis Umum v21.06: Tidak ada penambahan fitur, karena dalam masa transisi dari jeda 3-bulan menjadi 6-bulan.

## Rilis Selanjutnya

### Rilis Umum v21.07 = v20.12-premium

Di rilis ini, versi 20.12-premium tersedia perbaikan proses permohonan surat di anjungan layanan mandiri. 

1. #3680: Di Identitas Desa, ambil kode dan nama wilayah dari TrackSID
2. Tampilkan lokasi desa pengguna OpenSID di Peta web
3. #3614: Sekarang di anjungan mandiri, pemohon surat dapat memilih membawa bukti syarat secara fisik ke kantor desa.
4. Rapikan dan hapus script tidak digunakan di halaman statis peta di web. [teknis]
5. #3750: Sekarang jenis kelamin tampil benar di daftar anggota kelompok di halaman statis web. [bug-fix]
6. #3748: Sediakan pengaturan tampilkan/sembunyikan keyboard virtual di anjungan layanan mandiri.
7. Di Layanan Mandiri, tampilkan notifikasi surat permohonan yang perlu perhatian. Beri warna status surat yang perlu perhatian.

### Rilis Umum v21.08 = v21.01-premium

Di rilis ini, versi 21.01-premium tersedia sinkronisasi data penduduk ke OpenDK menggunakan API. 

1. #3794: Sediakan opsi untuk menampilkan foto penduduk di dalam surat keterangan.
2. #3802: Sekarang data suplemen bisa ditampilkan di web melalui menu statis.
3. #3803: Kembalikan setting aplikasi sebutan_nip_desa yg terhapus saat migrasi dari rilis umum ke rilis premium. [bug-fix]
4. #3808: Layanan mandiri melalui anjungan tetap tersedia, meskipun layanan mandiri melalui web dinon-aktifkan.
5. Sinkronkan data penduduk ke OpenDK menggunakan API yg disediakan OpenDK.

### Rilis Umum v21.09 = v21.02-premium

Di rilis ini, versi 21.02-premium tersedia Buku Induk Penduduk dan Buku Mutasi Penduduk sesuai Permendagri No. 47/2016. 

1. Sediakan pengaturan latar belakang halaman login dan tema klasik/hadakewa.
2. #3069: Sediakan pencarian peserta program bantuan di daftar Penduduk dan Keluarga.
3. #2068: Sekarang bisa urut dusun/rw/rt di Info Desa > Wilayah Administratif.
4. #3881: Sederhanakan notifikasi admin supaya tidak memberatkan server. [teknis]
5. #1613: Sediakan paginasi untuk daftar Data Suplemen.
6. Sederhanakan script pemantauan rilis baru. (teknis)
7. p#54: Gunakan cache untuk data menu modul. (teknis)
8. #2543: Sediakan laporan status pembangunan.
9. #2659: Sekarang bisa isi lokasi peta tempat tinggal pada waktu menambah penduduk baru.
10. #3863: Sediakan pengaturan sebutan Kepala Desa, supaya bisa disesuaikan (misalnya 'Wali Nagari').
11. #3696: Rancang ulang tampilan Layanan Mandiri.
12. Penyederhanaan script form secara menyeluruh. [teknis]
13. p#49: Tampilkan 'halaman tidak ditemukan' jika mengakses layanan mandiri saat dinon-aktifkan.
14. #3917: Dokumen kelengkapan permohonan surat sekarang tampil di halaman periksa permohonan surat layanan mandiri. [bug-fix]
15. #3919: Perbaiki tampilan halaman periksa permohonan surat layanan mandiri.
16. #3672: Sekarang pengguna layanan mandiri harus mengubah PIN yg berbeda saat pertama kali login dan setiap kali dibuat ulang oleh petugas. [keamanan]
17. #2777: Sediakan Buku Administrasi Desa > Buku Induk Penduduk.
18. Rekam log hapus data penduduk dan gunakan untuk sinkronisasi dengan OpenDK. [teknis]
19. Sekarang membuka halaman Penduduk dan Buku Induk Penduduk sudah dipercepat. [teknis]
20. Sekarang membuka halaman Rumah Tangga sudah dipercepat. [teknis]
21. Sekarang membuka peta di web maupun admin sudah dipercepat. [teknis]
22. #3813: Perbaiki keterangan data orang tua dari calon pria dan calon wanita pada Surat Keterangan Untuk Nikah. [bug-fix]
23. #3949: Tampilkan lapisan peta pembangunan di pengaturan peta area/lokasi/garis.
24. Sederhanakan script mengambil data dusun/rw/rt. [teknis]
25. #2778: Sediakan Buku Administrasi Desa > Buku Mutasi Penduduk, dan sesuaikan Statistik > Laporan Bulanan.

### Rilis Umum v21.10 = v21.03-premium

Di rilis ini, versi 21.03-premium melengkapi Buku Administrasi Desa > Buku Administrasi Penduduk dan menyediakan fitur merekam foto penduduk langsung dari kamera HP/DSLR. 

1. Perbaiki jumlah KK di Statistik > Laporan Bulanan. [bug-fix]
2. #3977: Urut persentase di rincian pembangunan sudah diperbaiki. [bug-fix]
3. Sesuaikan gambar default penduduk dan pamong di semua tampilan berdasarkan jenis kelamin penduduk.
4. Perbaiki menampilkan foto anggota kelompok di Kependudukan > Kelompok. [bug-fix]
5. Seragamkan penerapan pemilihan dusun/rw/rt di form keluarga dan penduduk. [teknis]
6. Perbaiki urut daftar penduduk berdasarkan umur. [bug-fix]
7. #3985, Sekarang waktu komentar di widget Komentar sesuai dengan waktu komentar di artikel. [bug-fix]
8. Perbaiki pemanggilan setting_model supaya tidak berulang-ulang. [teknis]
9. Perjelas pilihan Pengaturan > Modul > Penggunaan Server, dan sesuaikan menu navigasi utama.
10. #4000: Sekarang filter dan cari daftar calon pemilih normal kembali. [bug-fix]
11. #4001: Sekarang filter program bantuan di daftar penduduk normal kembali. [bug-fix]
12. Sederhanakan query penduduk supaya lebih cepat. [teknis]
13. #3994: Unggah foto penduduk langsung ambil dari kamera HP/DSLR.
14. Sesuaikan laporan keuangan untuk transaksi dengan uang muka.
15. #3991: Tambahkan pencatatan identitas penduduk KIA (Kartu Identitas Anak).
16. #3992: Perbaiki beberapa error javascript di tema natra. [bug]
17. Kembali tampilkan breadcrumb dan tombol Kembali di form layanan cetak surat. [bug-fix]
18. Kembalikan pengambilan data covid untuk peta web dari api.kawalcorona.com.
19. #4011: Sediakan tombol mencetak surat PDF pada Layanan Surat > Cetak Surat.
20. Sediakan alternatif mencetak surat dalam format PDF menggunakan LibreOffice stand-alone. [teknis]
21. Perbaharui library HTML2PDF dan TCPDF. [teknis]
22. Hapus Library CIQRCODE dan gantikan dgn TCPDF untuk mengurangi duplikasi. [teknis]
23. #4030: Hapus pilihan menambah kepala keluarga melalui penduduk lahir. [bug-fix]
24. #2833: Sediakan Buku Administrasi Penduduk > Buku Rekapitulasi Jumlah Penduduk.
25. #2834: Sediakan Buku Administrasi Penduduk > Buku Penduduk Sementara.
26. #2835: Sediakan Buku Administrasi Penduduk > Buku Kartu Tanda Penduduk dan Buku Kartu Keluarga.
27. Perbaiki urut tabel data, seperti daftar penduduk, kembali menyeluruh dan tidak hanya per halaman. [bug-fix]

### Rilis Umum v21.11 = v21.04-premium

Rilis v21.04-premium masih dalam pengembangan. Fitur yang telah dirilis adalah sbb:

1. #4040: Petugas yang pertama kali memasukkan data penduduk kembali ditampilkan. [bug-fix]
2. #4041: Penambahan KK dan anggota keluarga baru sekarang normal kembali. [bug-fix]
3. Tidak tampilkan kolom isian Tanggal Lapor di form ubah biodata penduduk. [bug-fix]
4. Statistik > Laporan Bulanan di baris Kelahiran/Keluarga Baru sekarang dibatasi melaporkan keluarga baru yg dibentuk dari penduduk yang ada (mis. setelah pecah keluarga). [bug-fix]
5. #3962: Sekarang bisa sisipkan QRCode di layanan surat berisi tautan untuk verifikasi keabsahan surat.
6. #4036: Tampilkan notifikasi masa berlangganan layanan OpenDesa di header Admin.
7. #790: Sediakan fitur impor/ekspor Data Suplemen.
8. #4058: Sediakan fitur untuk membaca QR Code dari file atau dari kamera perangkat.
9. #4057: Gunakan scan e-KTP untuk login layanan mandiri, cari penduduk dan pilih penduduk di form surat.
10. ..... 


