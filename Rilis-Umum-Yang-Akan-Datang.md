##  Rilis Umum = (Rilis Premium - 6 Bulan)

Rilis Premium akan digabung ke Rilis Umum dengan jeda enam bulan setelah lunas. Yaitu Rilis Umum persis sama dengan Rilis Premium, hanya versi 6 bulan sebelumnya. 

Jadi kalau ingin memanfaatkan fitur baru lebih dulu, sebaiknya berlangganan Premium. Kalau sabar menunggu enam bulan, cukup gunakan Rilis Umum.

Tapi kalau ingin ikut membantu mengembangkan OpenSID, sebagai desa yg komit pada pemanfaatan SID, maka perlu berlangganan Premium. Dengan berlangganan Premium, desa anda akan membantu menjamin OpenSID terus dikembangkan. Informasi berlangganan Fitur Premium ada di https://opendesa.id/mengonlinekan-opensid/.

Sebagai informasi bagi pengguna, berikut ini didaftarkan fitur Rilis Premium yang akan digabung ke Rilis Umum yang akan datang. Perhatikan penomoran versi menggunakan format `dua-digit-tahun.dua-digit-bulan`. Jadi v21.07 adalah versi yg dirilis pada tanggal 1 Juli 2021.

## Rilis Selanjutnya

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

Di rilis ini, versi 21.04-premium, menyediakan QR Code untuk surat layanan dan membaca e-KTP otomatis. 

**Perbaikan bug:**

1. #4040: Petugas yang pertama kali memasukkan data penduduk kembali ditampilkan. [bug-fix]
2. #4041: Penambahan KK dan anggota keluarga baru sekarang normal kembali. [bug-fix]
3. Tidak tampilkan kolom isian Tanggal Lapor di form ubah biodata penduduk. [bug-fix]
4. Statistik > Laporan Bulanan di baris Kelahiran/Keluarga Baru sekarang dibatasi melaporkan keluarga baru yg dibentuk dari penduduk yang ada (mis. setelah pecah keluarga). [bug-fix]
5. Tutup celah SQL injection di tampilan analisis di Web. [security-fix]
6. #4078: Sekarang pilihan layanan mandiri di form pengaturan surat baru tersimpan benar. [bug-fix]
7. #4069: Perbaiki tampilkan data wilayah di laporan cetak Data Kependudukan Wilayah. [bug-fix]
8. Tutup celah pengguna layanan mandiri bisa lihat dokumen penduduk lain. [security-fix]
9. #4062: Sekarang jumlah peserta di statistik program bantuan tampil benar untuk kasus di mana ada penduduk yang kolom lokasi tempat tinggal kosong. [bug-fix]
10. #4087: Sekarang di laporan cetak statistik kependudukan, penandatangan tampil benar untuk kasus di mana perangkat desa yg dipilih sebelumnya diubah di Pemerintahan Desa dari Tidak Terdata menjadi Dari Database Penduduk. [bug-fix]
11. #4020: Sekarang di form Pembangunan lokasi menampilkan semua wilayah, termasuk dusun yg tidak ada RW atau RT. [bug-fix]
12. #4081: Sekarang penandatangan laporan cetak inventaris sesuai dengan yang dipilih. [bug-fix]
13. #4092: Sekarang di form Persil lokasi menampilkan semua wilayah, termasuk dusun yg tidak ada RW atau RT. [bug-fix]
14. #4088: Perbaiki alur permohonan surat layanan mandiri supaya membatasi akses menu sesuai status permohonan. [security-fix]
15. #4096: Perbaiki dan perjelas alur pengelolaan permohonan surat layanan mandiri di modul Admin supaya membatasi akses menu sesuai status permohonan. [bug-fix]
16. #4084: Perbaiki urutan Rumah Tangga. [bug-fix]
17. #3356: Sekarang tidak bisa lagi memasukkan peserta duplikat ke program bantuan. [bug-fix]
18. #3629: Tampilkan semua persil di pilihan persil di form tambah persil C-Desa, termasuk persil yang lokasinya diisi manual atau wilayahnya telah dihapus. [bug-fix]
19. #4102: Sekarang nomor telepon tampil di halaman Offline Mode (web sementara tidak dapat diakses). [bug-fix]
20. #4104: Pengaturan offline mode sekarang normal kembali. [bug-fix]

**Penambahan fitur:**

1. #3962: Sekarang bisa sisipkan QRCode di layanan surat berisi tautan untuk verifikasi keabsahan surat.
2. #4036: Tampilkan notifikasi masa berlangganan layanan OpenDesa di header Admin.
3. #790: Sediakan fitur impor/ekspor Data Suplemen.
4. #4058: Sediakan fitur untuk membaca QR Code dari file atau dari kamera perangkat.
5. #4057: Gunakan scan e-KTP untuk login layanan mandiri, cari penduduk dan pilih penduduk di form surat.
6. #4029: Tampilkan batas ukuran unggahan dokumen kelengkapan penduduk di Layanan Mandiri dan menu Penduduk.
7. Pilih pamong penandatangan secara otomatis di form cetak Wilayah Administratif, Pembangunan dan Data Suplemen.
8. #3524: Sekarang kepala desa di Identitas Desa diambil dari pamong di Pemerintahan Desa.
9. #4077: Kode indikator & pertanyaan analisis sekarang bisa berisi huruf.
10. #3999: Di Web desa, tampilkan data peserta program bantuan sesuai kartu peserta.

### Rilis Umum v21.12 = v21.05-premium

Di rilis ini, versi 21.05-premium, menyediakan Impor Survei Google Form ke Master Analisis. 

#### Penambahan Fitur
1. [#4108](https://github.com/OpenSID/OpenSID/issues/4108) - Filter arsip surat menurut bulan.
2. [#3986](https://github.com/OpenSID/OpenSID/issues/3986) - Samarkan data penduduk di server yang khusus digunakan untuk data publik saja, tidak untuk pengelolaan data penduduk.
3. [#3986](https://github.com/OpenSID/OpenSID/issues/3986) - Sinkronkan data penduduk dan keluarga dari offline ke server data publik melalui impor file.
4. [#4121](https://github.com/OpenSID/OpenSID/issues/4121) - Tampilkan evaluasi SDGs Kemendesa di web.
5. [#1994](https://github.com/OpenSID/OpenSID/issues/1994) - Sediakan fitur untuk membuat grup pengguna tambahan yg bisa diatur hak aksesnya.
6. Tampilkan catatan rilis di Dashboard Admin.
7. [#4054](https://github.com/OpenSID/OpenSID/issues/4054) - Bisa impor survei Google Form ke master Analisis.
8. [#2836](https://github.com/OpenSID/OpenSID/issues/2836) - Sediakan Buku Tanah Desa sesuai Permendagri 47/2016.
9. [#2837](https://github.com/OpenSID/OpenSID/issues/2837) - Sediakan Buku Tanah Kas Desa sesuai Permendagri 47/2016.

#### Perbaikan BUG
1. Perketat pemeriksaan file pada Database > Restore.
2. Daftar penduduk tampil normal pada sql_mode = ONLY_FULL_GROUP_BY.
3. Modul Pertanahan sekarang menampilkan penjelasan kalau lokasi persil tidak ditemukan.
4. [#4091](https://github.com/OpenSID/OpenSID/issues/4091) - Sekarang menu navigasi tampil di atas tombol peta pada waktu hover mouse.
5. [#4123](https://github.com/OpenSID/OpenSID/issues/4123) - Sekarang penandatangan lampiran Surat Biodata Penduduk, Surat Permohonan Kartu Keluarga dan Surat Permohonan Perubahan Kartu Keluarga tampil benar.
6. [#4118](https://github.com/OpenSID/OpenSID/issues/4118) - Sekarang urut pertanyaan/indikator analisis berdasarkan kode lebih konsisten.
7. [#4113](https://github.com/OpenSID/OpenSID/issues/4113) - Perbaiki bisa cari nama penduduk atau nama lain yg berisi tanda kutip (').
8. [#4129](https://github.com/OpenSID/OpenSID/issues/4129) - Sekarang menambah anggota keluarga sudah normal kembali.
9. [#1486](https://github.com/OpenSID/OpenSID/issues/1486) - Hapus isian yg tidak digunakan di form Surat Pernyataan Belum Memiliki Akta Lahir.
10. [#3352](https://github.com/OpenSID/OpenSID/issues/3352) - Perbaiki pencatatan data pengunjung web.
11. [#4131](https://github.com/OpenSID/OpenSID/issues/4131) - Sekarang tidak tampil penduduk duplikat setelah pecah atau keluarkan anggota keluarga.
12. [#4130](https://github.com/OpenSID/OpenSID/issues/4130) - Sekarang pilihan huruf yg dapat dibaca penduduk tampil pada waktu menambah KK dan anggota keluarga.
13. Tampilkan status IDM untuk tahun 2021.
14. [#3593](https://github.com/OpenSID/OpenSID/issues/3593) - Tambahkan kolom status_dasar di file impor/ekspor data penduduk.
15. [#4135](https://github.com/OpenSID/OpenSID/issues/4135) - Sekarang halaman statis Daftar Calon Pemilih tampil normal kembali di web.
16. [#4133](https://github.com/OpenSID/OpenSID/issues/4133) - Sekarang peta tidak membatasi jumlah area yg dapat ditampilkan.
17. [#4136](https://github.com/OpenSID/OpenSID/issues/4136) - Sekarang penduduk dengan status dasar selain hidup tidak lagi tampil duplikat.
18. [#4140](https://github.com/OpenSID/OpenSID/issues/4140) - Sekarang jumlah rincian data suplemen yang tampil melalui menu statis web tidak dibatasi.
19. [#4143](https://github.com/OpenSID/OpenSID/issues/4143) - Kurangi jumlah link halaman pada paginasi Pengaturan Peta > Area supaya terlihat lebih rapi.
20. [#4148](https://github.com/OpenSID/OpenSID/issues/4148) - Sekarang bisa cari arsip layanan surat menggunakan nama penduduk berisi tanda petik (').
21. [#4150](https://github.com/OpenSID/OpenSID/issues/4150) - Sekarang NIK ganda tidak bisa dimasukkan lagi. [bug-fix]
22. [#4152](https://github.com/OpenSID/OpenSID/issues/4152) - Sekarang penduduk mati/pindah/hilang yg belum kawin tidak lagi muncul di daftar penduduk lepas pada waktu menambah anggota keluarga dari penduduk yg ada.
23. Sekarang penduduk mati/pindah/hilang tidak lagi muncul di daftar pilihan terdata data suplemen.
24. Tulis ulang log_keluarga dan tulis ulang penghitungan statistik laporan kependudukan bulanan.
25. [#4154](https://github.com/OpenSID/OpenSID/issues/4154) - Sekarang urut pertanyaan/indikator di unduh data sensus/survei analisis lebih konsisten.
26. Ubah keterangan Google Key menjadi Mapbox Key di pengaturan aplikasi.
27. Sekarang bisa kembali tambah penduduk dengan NIK 0.
28. Tampilkan penandatangan yg benar di Laporan Penduduk per Wilayah, Surat Keluar dan Buku Data Aparat Pemerintahan Desa.

#### Perubahan Teknis
1. Pindahkan folder cache ambil status release dan status IDM ke folder 'cache'.

### Rilis Umum v22.01 = v21.06-premium

Di rilis ini, versi 21.06-premium, menyediakan Buku Inventaris dan Kekayaan Desa sesuai Permendagri 47/2016. 

#### Penambahan Fitur
1. [#4137](https://github.com/OpenSID/OpenSID/issues/4137) Sekarang Status IDM Desa bisa ditampilkan untuk tahun pilihan.
2. [#4171](https://github.com/OpenSID/OpenSID/issues/4171) Di Pengaturan > QR Code scan tombol Kunjungi Website sekarang hanya tampil jika ada url valid di isi QR Code yg di-scan.
3. [#4183](https://github.com/OpenSID/OpenSID/issues/4183) Tampilkan / Sembunyikan PIN saat Ganti PIN Layanan Mandiri.
4. [#3918](https://github.com/OpenSID/OpenSID/issues/3918) Sekarang bisa kirim pesan belum lengkap pada waktu memeriksa permohonan surat layanan mandiri.
5. [#4124](https://github.com/OpenSID/OpenSID/issues/4124) Sekarang jabatan Kependudukan > Kelompok dapat diisi secara manual.
6. [#4055](https://github.com/OpenSID/OpenSID/issues/4055) Sekarang bisa ambil foto penduduk anggota kelompok dan Pemerintahan Desa menggunakan kamera HP/webcam.
7. [#4037](https://github.com/OpenSID/OpenSID/issues/4037) Pengguna Layanan Mandiri sekarang dapat memberi penilaian kepuasan pelayanan.
8. Tampilkan isi logs di Pengaturan > Info Sistem, untuk memudahkan pengguna melaporkan masalah.
9. [#4200](https://github.com/OpenSID/OpenSID/issues/4200) Sediakan tombol untuk memperbaharui data status IDM, mengganti yg tersimpan di cache.
10. [#3875](https://github.com/OpenSID/OpenSID/issues/3875) Sembunyikan Dokumen Persyaratan Surat pada permohonan surat Layanan Mandiri jika syarat surat tidak diperlukan.
11. [#4202](https://github.com/OpenSID/OpenSID/issues/4202) Sediakan tombol untuk menampilkan dokumen kelengkapan pada waktu memeriksa permohonan surat Layanan Mandiri.
12. [#4210](https://github.com/OpenSID/OpenSID/issues/4210) Di form ubah biodata penduduk, sediakan tombol kembali ke Daftar Anggota Keluarga jika dibuka dari situ.
13. [#2838](https://github.com/OpenSID/OpenSID/issues/2838) Sediakan Buku Inventaris dan Kekayaan Desa sesuai Permendagri 47/2016.

#### Perbaikan BUG
1. [#4162](https://github.com/OpenSID/OpenSID/issues/4162) Batasi tidak bisa ubah data Penduduk, Keluarga, Kelompok, Data Suplemen, Layanan Surat, Info Desa, Admin Web, Layanan Mandiri, Bantuan, Sekretariat, Pembangunan, Pertanahan dan Rumah Tangga kalau pengguna tidak mempunyai hak ubah.
2. [#4170](https://github.com/OpenSID/OpenSID/issues/4170) Sekarang data keluarga tersimpan normal pada impor data penduduk.
3. [#4165](https://github.com/OpenSID/OpenSID/issues/4165) Sekarang penandatangan tampil benar di cetak/unduh Buku Agenda - Surat Masuk dan Buku Ekspedisi.
4. [#4167](https://github.com/OpenSID/OpenSID/issues/4167) Sekarang laporan cetak/unduh Sekretariat > Informasi Publik ada blok penandatangan.
5. [#4172](https://github.com/OpenSID/OpenSID/issues/4172) Data rincian peserta bantuan sekarang tampil benar di Layanan Mandiri.
6. [#4168](https://github.com/OpenSID/OpenSID/issues/4168) Pindahkan Buku Tanah di Desa dan Buku Tanah Kas Desa ke Buku Administrasi Umum.
7. Perbaiki jumlah luas total dan pemeriksaan rincian luas di Buku Tanah di Desa.
8. [#4184](https://github.com/OpenSID/OpenSID/issues/4184) Nama desa sekarang tampil di cetak laporan Sekretariat > Informasi Publik.
9. [#4186](https://github.com/OpenSID/OpenSID/issues/4186) Munculkan keyboard virtual di anjungan bagi semua surat bawaan sistem yang tersedia di Layanan Mandiri.
10. [#4191](https://github.com/OpenSID/OpenSID/issues/4191) Sesuaikan keyboard virtual di anjungan supaya tidak menutup keseluruhan form.
11. [#4193](https://github.com/OpenSID/OpenSID/issues/4193) Sekarang Pamong di Pemerintahan Desa bisa diubah dari Database Penduduk menjadi Tidak Terdata.
12. Sekarang tidak menggantung jika gagal koneksi ke website eksternal, seperti ke https://pantau.opensid.or.id.
13. Sekarang pilihan pendaftar layanan mandiri tetap tampil di form tulis pesan jika setting database sql_mode termasuk only_full_group_by.
14. Tampilkan foto perangkat desa di widget Aparatur Desa dan Bagan bagi perangkat dari penduduk desa.
15. [#4175](https://github.com/OpenSID/OpenSID/issues/4175) Perbaiki centang entri input manual data keuangan sesuai jenis anggaran.
16. Perbaiki migrasi kalau grup pengguna Satgas Covid dihapus.
17. [#4203](https://github.com/OpenSID/OpenSID/issues/4203) Sekarang blok tandatangan tampil benar di laporan cetak/unduh Buku Peraturan Desa.
18. [#4204](https://github.com/OpenSID/OpenSID/issues/4204) Sekarang blok tandatangan tampil benar di laporan cetak/unduh Buku Keputusan Kepala Desa.
19. [#4205](https://github.com/OpenSID/OpenSID/issues/4205) Sekarang blok tandatangan tampil benar di laporan cetak/unduh Buku Lembaran Desa Dan Berita Desa.
20. [#4206](https://github.com/OpenSID/OpenSID/issues/4206) Sekarang blok tandatangan tampil benar di laporan cetak/unduh Statistik Laporan Bulanan.
21. [#4201](https://github.com/OpenSID/OpenSID/issues/4201) Sekarang penduduk tidak tetap yang ditambahkan melalui Satgas Covid-19 > Pendataan tersimpan dengan benar.
22. [#4207](https://github.com/OpenSID/OpenSID/issues/4207) Sekarang kembalikan status dasar kepala keluarga mati/hilang/pindah terhitung benar di Statistik > Laporan Bulanan.

#### Perubahan Teknis
1. Perbaiki penulisan script Buku Tanah di Desa dan Buku Kas Tanah Desa.
2. Gunakan modal cetak global.
3. Sesuaikan migrasi dengan versi database.
4. Sederhanakan query modul Pembangunan.
5. Sesuaikan link status SDGs Desa supaya menggunakan format slug menu lainnya dan tidak perlu diawali 'first'.
6. Sederhanakan dan mengurangi duplikasi script pada Layanan Mandiri.
7. Hapus script tidak digunakan di modul Layanan Surat.
8. Sediakan opsi memanggil data eksternal tanpa menggunakan SSL. Ambil data SDGs tanpa menggunakan SSL, karena sertifikat portal Kemendesa yg bermasalah. Data SDGs tidak dirahasiakan, dan aman diambil tanpa SSL.
9. Kirim statistik tambahan ke TrackSID.

### Rilis Umum v22.07 = v21.07-premium
Di rilis ini, versi 21.07-premium, menyediakan Lapak Desa dan Penambahan Peta Area Pada Pertanahan. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada Mokhamad Afila yang terus berkontribusi.

Lengkapnya, isi rilis versi v21.07-premium - 2021-07-01 adalah sebagai berikut:


#### Penambahan Fitur
1. [#4099](https://github.com/OpenSID/OpenSID/issues/4099) Tampilkan lokasi persil dalam peta desa.
2. [#4235](https://github.com/OpenSID/OpenSID/issues/4235) Tambahkan tombol ubah persil di rincian C-Desa.
3. [#3541](https://github.com/OpenSID/OpenSID/issues/3541) Sediakan lapak desa untuk ditampilkan di web.
4. [#4266](https://github.com/OpenSID/OpenSID/issues/4266) Sekarang setelah logout layanan mandiri kembali ke form sesuai login awal. Juga untuk login eKTP, sekarang scan dilakukan sebelum mengisi PIN.
5. [#3464](https://github.com/OpenSID/OpenSID/issues/3464) Sekarang peta wilayah desa dan dusun dapat terdiri dari lebih dari satu bagian terpisah.
6. [#4262](https://github.com/OpenSID/OpenSID/issues/4262) Sekarang bisa kosongkan peta wilayah dan area.
7. [#4223](https://github.com/OpenSID/OpenSID/issues/4223) Tambahkan data suku/etnis pada biodata penduduk.
8. Sekarang Info Desa > Layanan Pelanggan menyediakan status semua pemesanan layanan dari OpenDesa, termasuk faktur pemesanan dan bukti pembayaran.
9. Sediakan pengaturan Layanan Pelanggan terpisah diakses dari header dan pesan peringatan.


#### Perbaikan BUG
1. [#4162](https://github.com/OpenSID/OpenSID/issues/4162) Batasi tidak bisa ubah data Pemetaaan, Buku Administrasi Umum, Keuangan, Siaga Covid-19, Pengaturan, SMS dan Analisis kalau pengguna tidak mempunyai hak ubah.
2. Sekarang keluarga yang kepala keluarganya meninggal, hilang atau pindah dilaporkan di Laporan Bulanan pada bulan sesuai dengan Tanggal Lapor peristiwa yang bersangkutan.
3. Sekarang filter tahun berjalan normal di Buku Inventaris dan Kekayaan Desa.
4. [#4234](https://github.com/OpenSID/OpenSID/issues/4234) Sekarang foto default pengguna yg login ditampilkan kembali.
5. [#3293](https://github.com/OpenSID/OpenSID/issues/3293) Sekarang modal untuk membuat folder baru di Responsive File Manager tampil ditengah pada layar HP dan dapat diisi.
6. Sekarang menambah pemudik Covid-19 tersimpan dengan benar.
7. [#3419](https://github.com/OpenSID/OpenSID/issues/3419) Sekarang tidak error kalau tidak berhasil memperoleh informasi rilis dari Github.
8. [#4247](https://github.com/OpenSID/OpenSID/issues/4247) Perkecil judul Status IDM Desa supaya muat status panjang seperti 'BERKEMBANG'.
9. [#4101](https://github.com/OpenSID/OpenSID/issues/4101) Sekarang penjumlahan luas tanah basah dan kering di laporan Data C-Desa sudah benar.
10. Foto pengguna sekarang diisi foto default pada waktu membuat pengguna baru.
11. [#4267](https://github.com/OpenSID/OpenSID/issues/4267) Sekarang keluarga tidak bisa tersimpan dengan lokasi wilayah kosong.
12. [#4263](https://github.com/OpenSID/OpenSID/issues/4263) Di Buku Induk Penduduk, sekarang anggota keluarga dengan Nomor KK 0 terurut dengan benar.
13. [#4294](https://github.com/OpenSID/OpenSID/issues/4294) Sekarang bisa cari C-Desa menggunakan nama pemilik luar desa.
14. Perbaiki impor Excel data penduduk supaya data keluarga tersimpan.

#### Perubahan Teknis
1. Hapus tabel dan script Provinsi yg tidak digunakan lagi.
2. Gunakan dialog konfirmasi global di aksi keluarga, penduduk dan log penduduk.
3. Hapus script popup modal yang tidak digunakan.

### Rilis Umum v22.08 = 21.08-premium

Di rilis ini, versi 21.08-premium, menyediakan [untuk diisi]. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada [untuk diisi] yang terus berkontribusi. Terima kasih pula pada [untuk diisi] yang baru mulai berkontribusi.


#### Penambahan Fitur
1. [#4224](https://github.com/OpenSID/OpenSID/issues/4224) Tambahkan kolom BPJS Ketenagakerjaan di biodata penduduk, beserta statistiknya.
2. Perjelas judul Asuransi menjadi Asuransi Kesehatan di biodata penduduk.
3. [#3598](https://github.com/OpenSID/OpenSID/issues/3598) Sekarang Buku Peraturan Desa dan Buku Keputusan Kepala Desa dapat dipilah berdasarkan tahun.
4. [#4299](https://github.com/OpenSID/OpenSID/issues/4299) Tambahkan ID BDT pada data Kependudukan > Rumah Tangga dan Statistik > Kependudukan > Rumah Tangga.
5. [#4300](https://github.com/OpenSID/OpenSID/issues/4300) Tampilkan ID BDT di Surat Keterangan Kurang Mampu.
6. [#2321](https://github.com/OpenSID/OpenSID/issues/2321) Kirim laporan Siskeudes ke OpenDK melalu API


#### Perbaikan BUG
1. [#4301](https://github.com/OpenSID/OpenSID/issues/4301) Perbaiki id validasi yang duplikat di form pembuatan surat dan global modal setting.
2. [#4305](https://github.com/OpenSID/OpenSID/issues/4301) Perbaiki peta dusun yang tidak tampil semua.
3. [#4271](https://github.com/OpenSID/OpenSID/issues/4271) Perbaiki input nama dan deskripsi produk pada Modul Lapak.
4. Sekarang impor peta data persil tersimpan dan tampil benar.
5. [#4311](https://github.com/OpenSID/OpenSID/issues/4311) Sekarang blok tanda tangan di Lembar Disposisi sesuai dengan pilihan petugas.
6. [#4287](https://github.com/OpenSID/OpenSID/issues/4287) Sekarang dari statistik kependudukan, bisa tampilkan data penduduk yang belum mengisi Kepemilikan KTP.
7. [#4309](https://github.com/OpenSID/OpenSID/issues/4309) Perbaiki paginasi pada modul Menu Statis.
8. [#4310](https://github.com/OpenSID/OpenSID/issues/4310) Perbaiki penyimpanan mutasi C-Desa dan penghapusan pemilik awal.
9. [#4313](https://github.com/OpenSID/OpenSID/issues/4313) Perbaiki form input data penduduk pada kolom data yg harus diketik, enter menyebabkan mengarah ke peta.


#### Perubahan Teknis
1. Kembalikan commit 6d7d4f776c6a39871a2310dc6d6b0b973aa9e572 yang tertimpa.
2. Rapikan script di form setting untuk kategori readonly demo_mode.
3. Otomatis simpan token pelanggan terbaru jika pelanggan melalakukan pemesanan.
4. Default server tracker/pantau dan layanan.
5. Sederhanakan modul menu

### Rilis Umum v22.09 = 21.09-premium

Di rilis ini, versi 21.09-premium, menyediakan Modul pendataan lembaga desa dan buku rencana kerja pembangunan. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @agungsugiarto dan @afa28 yang terus berkontribusi. Terima kasih pula pada @cwicaksono yang baru mulai berkontribusi.

#### Penambahan Fitur
1. [#4330](https://github.com/OpenSID/OpenSID/issues/4330) Kenali gawai anjungan layanan mandiri menggunakan MAC Address.
2. [#4339](https://github.com/OpenSID/OpenSID/issues/4339) Tampilkan ketentuan layanan di Info Desa > Layanan Pelanggan.
3. [#369](https://github.com/OpenSID/premium/issues/369) Modul pendataan lembaga desa.
4. [#3613](https://github.com/OpenSID/OpenSID/issues/3613) Sediakan fitur cetak nomor registrasi/antrian untuk anjungan mandiri.
5. [#4178](https://github.com/OpenSID/OpenSID/issues/4178) Sediakan Buku Rencana Kerja Pembangunan di Buku Administrasi Pembangunan.

#### Perbaikan BUG
1. [#4346](https://github.com/OpenSID/OpenSID/issues/4346) Perbaiki program bantuan yang tidak dapat terhapus.
2. [#4289](https://github.com/OpenSID/OpenSID/issues/4289) Perbaiki session cari yang bentrok saat membuat C-Desa.
3. [#4348](https://github.com/OpenSID/OpenSID/issues/4348) Perbaiki batasi akses cetak kk untuk penduduk lepas di layanan mandiri.
4. [#4334](https://github.com/OpenSID/OpenSID/issues/4334) Perbaiki captcha ke matematik.
5. [#4269](https://github.com/OpenSID/OpenSID/issues/4269) Perbaiki permohonan surat berstatus Sedang Diperiksa.
6. [#3105](https://github.com/OpenSID/OpenSID/issues/3105) Perbaiki jangan tampilkan dusun jika - pada program bantuan.
7. [#4357](https://github.com/OpenSID/OpenSID/issues/4357) Perbaiki pengaturan khusus untuk modul pelanggan.
8. [#4360](https://github.com/OpenSID/OpenSID/issues/4360) Perbaiki status sdgs ketika tidak berhasil mendapatkan respon.
9. [#4363](https://github.com/OpenSID/OpenSID/issues/4363) Perbaiki impor peta type .gpx setelah impor menjadi blank.
10. [#4343](https://github.com/OpenSID/OpenSID/issues/4343) Perbaiki Data di ID BDT tidak dapat di filter antara sudah terisi dan belum mengisi.
11. [#4327](https://github.com/OpenSID/OpenSID/issues/4327) Perbaiki format Data Penduduk .xls Sinkronisasi Dari OpenSID ke OpenDK tidak sesuai.
12. [#4354](https://github.com/OpenSID/OpenSID/issues/4354) Perbaiki hak akses tambah/ubah dokumen, ekspedisi.
13. [#356](https://github.com/OpenSID/premium/issues/356) Perbaiki URL verifikasi surat tidak menampilkan data penduduk seperti NIK. [security]
14. [#4388](https://github.com/OpenSID/OpenSID/issues/4388) Perbaiki pencatatan log penduduk saat ubah data.
15. Tutup celah privasi data Arsip Layanan. [security]
15. Tutup celah privasi data Dokumen. [security]
16. [#3417](https://github.com/OpenSID/OpenSID/issues/3417) Ubah NIK Sementara dari 0 menjadi 16 digit diawali 0, dengan format 0[kode-desa-10-digit][nomor-urut-5-digit]
17. [#4356](https://github.com/OpenSID/OpenSID/issues/4356) Sekarang Title dan Author berkas RTF dan PDF hasil cetak surat berisi nama jenis surat dan nama desa.
18. [#360](https://github.com/OpenSID/premium/issues/360) Tambah validasi form isian data penduduk.

#### Perubahan Teknis
1. Perbaiki migrasi gagal pada penambahan indeks dengan nama kolom tertentu.
2. Sesuaikan contoh data awal modul menu.
3. Penanganan pelanggan premium. [security]