##  Rilis Umum = (Rilis Premium - 6 Bulan)

Rilis Premium akan digabung ke Rilis Umum dengan jeda enam bulan setelah lunas. Yaitu Rilis Umum persis sama dengan Rilis Premium, hanya versi 6 bulan sebelumnya. 

Jadi kalau ingin memanfaatkan fitur baru lebih dulu, sebaiknya berlangganan Premium. Kalau sabar menunggu enam bulan, cukup gunakan Rilis Umum.

Tapi kalau ingin ikut membantu mengembangkan OpenSID, sebagai desa yg komit pada pemanfaatan SID, maka perlu berlangganan Premium. Dengan berlangganan Premium, desa anda akan membantu menjamin OpenSID terus dikembangkan. Informasi berlangganan Fitur Premium ada di https://opendesa.id/mengonlinekan-opensid/.

Sebagai informasi bagi pengguna, berikut ini didaftarkan fitur Rilis Premium yang akan digabung ke Rilis Umum yang akan datang. Perhatikan penomoran versi menggunakan format `dua-digit-tahun.dua-digit-bulan`. Jadi v21.07 adalah versi yg dirilis pada tanggal 1 Juli 2021.

## Rilis Selanjutnya

### Rilis Umum v22.11 = 22.04-premium
#### [22.04-premium]

Di rilis ini, versi 22.04-premium menyediakan Penambahan fitur kehadiran perangkat desa. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @totoprayogo1916 yang terus berkontribusi.

#### Penambahan Fitur
1. [#4995](https://github.com/OpenSID/OpenSID/issues/4995) Penyesuaian lokasi impor dan ekspor data penduduk dari modul database ke modul penduduk.
2. [#4997](https://github.com/OpenSID/OpenSID/issues/4997) Penyesuaian aturan impor data BIP.
3. [#4998](https://github.com/OpenSID/OpenSID/issues/4998) Penyesuaian ekspor data penduduk.
4. [#4323](https://github.com/OpenSID/OpenSID/issues/4323) Penambahan fitur kehadiran perangkat desa.
5. [#4996](https://github.com/OpenSID/OpenSID/issues/4996) Penyesuaian aturan impor penduduk.
6. [#5068](https://github.com/OpenSID/OpenSID/issues/5068) Penyesuaian kelengkapan info sistem minimal dan maksimal versi php dan mysql/mariadb yang dibutuhkan.


#### Perbaikan BUG

1. [#4985](https://github.com/OpenSID/OpenSID/issues/4985) Perbaiki url sitemap.xml.
2. [#4988](https://github.com/OpenSID/OpenSID/issues/4988) Perbaiki validasi log error yg ditampilkan pada modul Pengaturan > Info Sistem > Log.
3. [#4991](https://github.com/OpenSID/OpenSID/issues/4991) Perbaiki unduh data rumah tangga yang tidak tampil.
4. [#4984](https://github.com/OpenSID/OpenSID/issues/4984) Periksa dan perbaiki kasus ada tabel yg hilang autoincrement.
5. [#4993](https://github.com/OpenSID/OpenSID/issues/4993) Periksa dan perbaiki kasus ada field id_cluster yang terisi null pada tabel tweb_keluarga.
6. [#4978](https://github.com/OpenSID/OpenSID/issues/4978) Perbaiki tidak dapat menghapus ataupun mengubah format surat desa tambahan.
7. [#4986](https://github.com/OpenSID/OpenSID/issues/4986) Periksa dan perbaiki kasus username ganda pada tabel user.
8. [#4999](https://github.com/OpenSID/OpenSID/issues/4999) Perbaiki tidak ada notifikasi yang muncul saat menonaktifkan/mengaktifkan modul.
9. [#5007](https://github.com/OpenSID/OpenSID/issues/5007) Perbaiki error 500 ketika berkas widget tidak ditemukan.
10. [#5005](https://github.com/OpenSID/OpenSID/issues/5005) Perbaiki error illegal mix of collations pada saat impor data vaksin.
11. [#5009](https://github.com/OpenSID/OpenSID/issues/5009) Perbaiki validasi tambah dan ubah data pada modul Pemetaan > Pengaturan Peta > Area.
12. [#5018](https://github.com/OpenSID/OpenSID/issues/5018) Perbaiki semua tabel dengan collation yang bukan utf8_general_ci.
13. [#5008](https://github.com/OpenSID/OpenSID/issues/5008) Perbaiki pop up rincian data wilayan (statistik, pengurus, dll) tidak tampil kosong pada tambah/ubah data peta.
14. [#5021](https://github.com/OpenSID/OpenSID/issues/5021) Perbaiki ekspor data suplemen tidak mengambil semua data yang ada.
15. [#5015](https://github.com/OpenSID/OpenSID/issues/5015) Perbaiki nama hari di surat keterangan kematian yang tidak sesuai.
16. [#5020](https://github.com/OpenSID/OpenSID/issues/5020) Periksa dan perbaiki kasus no_kk ganda pada tabel tweb_keluarga.
17. [#5029](https://github.com/OpenSID/OpenSID/issues/5029) Perbaiki nama pada tempat tanda tangan kepala desa pada form lampiran surat keterangan pindah penduduk bukan nama kepala desa yang dipilih.
18. Perbaiki error jika url yg diakses adalah error code 404.
19. [#4836](https://github.com/OpenSID/OpenSID/issues/4836) Perbaiki status perkawinan "KAWIN TERCATAT SEMUA".
20. [#5036](https://github.com/OpenSID/OpenSID/issues/5036) Perbaiki notifikasi kosongkan lokasi peta tidak berfungsi.
21. [#5030](https://github.com/OpenSID/OpenSID/issues/5030) Periksa dan perbaiki tabel referensi persil dan inventaris kosong.
22. [#5037](https://github.com/OpenSID/OpenSID/issues/5037) Perbaiki data lengenda pada peta agar tidak menutupi tombol ubah.
23. [#5044](https://github.com/OpenSID/OpenSID/issues/5044) Perbaiki ukuran tampilan struktur organisasi pemerintah desa.
24. [#5053](https://github.com/OpenSID/OpenSID/issues/5053) Perbaiki judul grafik keuangan pada peta tidak sesuai dengan yang ditampilkan.
25. [#5049](https://github.com/OpenSID/OpenSID/issues/5049) Perbaiki akses modul vaksinasi yang lambat.
26. [#5054](https://github.com/OpenSID/OpenSID/issues/5054) Perbaiki cetak peta pada web tidak memunculkan nama desa dan arah mata angin.
27. [#5055](https://github.com/OpenSID/OpenSID/issues/5055) Perbaiki pencarian nama non-warga di arsip layanan surat.
28. [#5065](https://github.com/OpenSID/OpenSID/issues/5065) Perbaiki hapus surat desa agar tidak menghapus keseluruhan surat desa yang ada.
29. [#5022](https://github.com/OpenSID/OpenSID/issues/5022) Perbaiki jenis peraturan desa setelah diubah selalu berubah jadi angka 1 pada Bumindes-> Buku Peraturan Desa.
30. [#5066](https://github.com/OpenSID/OpenSID/issues/5066) Perbaiki validasi pembuatan surat baru.
31. [#5084](https://github.com/OpenSID/OpenSID/issues/5084) Perbaiki error console pada daftar arsip / permohonan surat layanan mandiri.
32. [#5083](https://github.com/OpenSID/OpenSID/issues/5083) Perbaiki error console saat masuk layanan mandiri.
33. [#5086](https://github.com/OpenSID/OpenSID/issues/5086) Perbaiki mode pemeliharaan untuk pilihan web non-aktif sama sekali.
34. [#5039](https://github.com/OpenSID/OpenSID/issues/5039) Perbaiki collation ketika restore database.
35. [#5071](https://github.com/OpenSID/OpenSID/issues/5071) Perbaiki penamaan kategori umur di bawah 1 tahun menjadi 0 s/d 1 tahun.
36. [#5099](https://github.com/OpenSID/OpenSID/issues/5099) Perbaiki surat desa tidak tampil saat cetak surat setelah mengubah nama surat.
37. [#5100](https://github.com/OpenSID/OpenSID/issues/5100) Perbaiki data anggota kelompok pada web tidak tampil.


#### Perubahan Teknis

1. [#5017](https://github.com/OpenSID/OpenSID/issues/5017) Nonaktifkan menu Buku Administrasi Desa > Buku Keuangan.
2. Tambahkan docblock property pada MY_Controller.php dan MY_Model.php.
3. Hapus $this->json_output() dan ganti dengan helper json() mengurangi duplikasi.
4. Gunakan view blade untuk halaman periksa database.
5. Gunakan helper currentVersion() untuk pengecekan.
6. Penambahan informasi forum OpenDesa pada home.

### Rilis Umum v22.12 = 22.05-premium
#### [22.05-premium]
Di rilis ini, versi 22.05-premium menyediakan modul hubung warga dan komunikasi antar desa dan kecamatan. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada  totoprayogo1916 yang terus berkontribusi. Terima kasih pula pada eltociear dan  balongbesuk yang baru mulai berkontribusi.


#### Penambahan Fitur
1. [#5095](https://github.com/OpenSID/OpenSID/issues/5095) Tambahkan informasi data keluarga dengan No KK sementara.
2. [#5091](https://github.com/OpenSID/OpenSID/issues/5091) Tambahkan fitur bersihkan pada bantuan / daftar peserta bantuan.
3. [#5124](https://github.com/OpenSID/OpenSID/issues/5124) Tambahkan informasi ukuran file database dan folder desa.
4. [#4389](https://github.com/OpenSID/OpenSID/issues/4389) Tambahkan fitur disable tombol perbaharui Status IDM jika tersedia informasi data.
5. [#5131](https://github.com/OpenSID/OpenSID/issues/5131) Pisahkan halaman idm web dan admin.
6. [#4940](https://github.com/OpenSID/OpenSID/issues/4940) Pisahkan pengaturan tanggal data lengkap dan tanggal data lengkap aktif sesuai modul.
7. [#2600](https://github.com/OpenSID/OpenSID/issues/2600) Tambahkan data widget jam pelayanan desa.
8. [#5066](https://github.com/OpenSID/OpenSID/issues/5066) Tambahkan validasi penamaan surat.
9. [#5136](https://github.com/OpenSID/OpenSID/issues/5136) Tambahkan noindex pada halaman /periksa.
10. [#4956](https://github.com/OpenSID/OpenSID/issues/4956) Tambahkan tombol lihat dokumen pada Buku Agenda Surat Keluar.
11. [#4798](https://github.com/OpenSID/OpenSID/issues/4798) Tambahkan penyesuaian modul laporan rentan.
12. [#4979](https://github.com/OpenSID/OpenSID/issues/4979) File unduh kartu keluarga menggunakan format date dd-mm-yyyy.
13. [#4839](https://github.com/OpenSID/OpenSID/issues/4839) Tambahkan pengurutan data keluarga berdasarkan tanggal cetak.
14. [#4552](https://github.com/OpenSID/OpenSID/issues/4552) Tambahkan data lembaga ke halaman web.
15. [#5067](https://github.com/OpenSID/OpenSID/issues/5067) Sesuaikan tampilan informasi yang ada di home ke sidebar kanan.
16. [#4982](https://github.com/OpenSID/OpenSID/issues/4982) Sesuaikan panjang karakter pada kolom klasifikasi analisis.
17. [#4367](https://github.com/OpenSID/OpenSID/issues/4367) Sesuaikan menyimpan pendataan warga terkena covid yang bukan dari asal mudik.
18. [#712](https://github.com/OpenSID/OpenSID/issues/712) Tambahakan halaman pemerintah desa.
19. [#4481](https://github.com/OpenSID/OpenSID/issues/4481) Mekarkan modul SMS menjadi modul Hubung Warga.
20. [#310](https://github.com/OpenSID/OpenDK/issues/310) Tambahkan sinkronisasi profil desa OpenSID ke OpenDK.
21. [#218](https://github.com/OpenSID/OpenDK/issues/218) Sediakan kotak pesan untuk komunikasi dengan desa.


#### Perbaikan BUG

1. [#5110](https://github.com/OpenSID/OpenSID/issues/5110) Perbaiki gagal tambah dan ubah pengguna yang tidak diperuntukkan untuk rekam kehadiran serta validasi kolom unik untuk email, username, dan pamong_id.
2. [#5109](https://github.com/OpenSID/OpenSID/issues/5109) Perbaiki gagal ekspor data rekapitulasi kehadiran.
3. [#5119](https://github.com/OpenSID/OpenSID/issues/5119) Perbaiki rekam kehadiran perangkat desa menggunakan ektp yang terdaftar pada data penduduk serta validasi kolom unik untuk tag_id_card_pamong (tweb_desa_pamong) dengan tag_id_card (tweb_penduduk).
4. [#5112](https://github.com/OpenSID/OpenSID/issues/5112) Sesuaikan notifikasi rekam kehadiran untuk kehadiran masuk dan keluar yang tidak sesuai.
5. [#5123](https://github.com/OpenSID/OpenSID/issues/5123) Perbaiki gagal ekspor excel data penduduk.
6. [#5128](https://github.com/OpenSID/OpenSID/issues/5128) Perbaiki statistik bpjs ketenagakerjaan.
7. [#4950](https://github.com/OpenSID/OpenSID/issues/4950) Perbaiki tampilan tombol impor pada menu rumah tangga di tampilan handphone.
8. [#4163](https://github.com/OpenSID/OpenSID/issues/4163) Perbaiki hasil ekspor lampiran f.101, f.15, f16 di tanggal pembuatan surat.
9. [#5050](https://github.com/OpenSID/OpenSID/issues/5050) Perbaiki tampilan tabel statistik pada halaman peta yang bertumpuk.
10. [#5118](https://github.com/OpenSID/OpenSID/issues/5118) Perbaiki perhitungan dan grafik APBDes pada Pelaksanaan Pembiayaan.
11. [#5042](https://github.com/OpenSID/OpenSID/issues/5042) Perbaiki laporan ulang meengenai info layanan.
12. [#5137](https://github.com/OpenSID/OpenSID/issues/5137) Perbaiki notifikasi baris gagal ketika impor penduduk tidak muncul.
13. [#5140](https://github.com/OpenSID/OpenSID/issues/5140) Perbaiki latar login mandiri gambar tidak berubah.
14. [#5122](https://github.com/OpenSID/OpenSID/issues/5122) Perbaiki unduh excel pembangunan berantakan.
15. [#5145](https://github.com/OpenSID/OpenSID/issues/5145) Perbaiki artikel yang di awali dengan angka akan di arahkan ke artikel lain.
16. [#5113](https://github.com/OpenSID/OpenSID/issues/5113) Perbaiki konfirmasi jika kehadiran kurang 1 menit.
17. [#5135](https://github.com/OpenSID/OpenSID/issues/5135) Perbaiki menu tidak terpilih saat melakukan ubah data.
18. [#5158](https://github.com/OpenSID/OpenSID/issues/5158) Perbaiki impor data program bantuan.
19. [#5164](https://github.com/OpenSID/OpenSID/issues/5164) Perbaiki form penduduk jika tanggal pindah masuk dan lapor melampaui hari penginputan.
20. [#5165](https://github.com/OpenSID/OpenSID/issues/5165) Perbaiki urutan tanggal pada info sistem logs.
21. [#5166](https://github.com/OpenSID/OpenSID/issues/5166) Perbaiki ejaan sinkronisasi.
22. [#5153](https://github.com/OpenSID/OpenSID/issues/5153) Perbaiki pengaturan hapus spasi pada input ip.
23. [#5163](https://github.com/OpenSID/OpenSID/issues/5163) Perbaiki database contoh data awal mengikuti standar.
24. [#5173](https://github.com/OpenSID/OpenSID/issues/5173) Perbaiki perhitungan laporan keuangan impor dan manual tidak konsisten.
25. [#5187](https://github.com/OpenSID/OpenSID/issues/5187) Perbaiki kosongkan DB, jam kerja pada modul kehadiran juga terhapus.
26. [#5189](https://github.com/OpenSID/OpenSID/issues/5189) Perbaiki nilai setting tidak tampil saat periksa database.
27. [#5174](https://github.com/OpenSID/OpenSID/issues/5174) Perbaiki hapus fitur sebaran data covid di peta web.
18. [#5175](https://github.com/OpenSID/OpenSID/issues/5175) Perbaiki hapus fitur covid provinsi di web.
19. [#5192](https://github.com/OpenSID/OpenSID/issues/5192) Perbaiki notifikasi saat kembalikan ke pengaturan default server selalu error.
20. [#5181](https://github.com/OpenSID/OpenSID/issues/5181) Perbaiki sesi login gagal mengulangi waktu hitung tunggu untuk login kembali.
21. [#5183](https://github.com/OpenSID/OpenSID/issues/5183) Perbaiki notifikasi persetujuan penggunaan aplikasi OpenSID.
22. [#5194](https://github.com/OpenSID/OpenSID/issues/5194) Perbaiki error ketika klik bantuan pada layanan mandiri.
23. [#5106](https://github.com/OpenSID/OpenSID/issues/5106) Perbaiki deteksi MAC Address Gawai Kehadiran.
24. [#5197](https://github.com/OpenSID/OpenSID/issues/5197) Perbaiki tampilan produk lapak mandiri berantakan.


#### Perubahan Teknis

1. Update index.php
2. Sesuaikan notifikasi rilis untuk rilis resmi.
3. Perbaiki kesalahan penulisan domain berputar.
4. Perbaiki helper setting.
5. [#5010](https://github.com/OpenSID/OpenSID/pull/5010), [#5011](https://github.com/OpenSID/OpenSID/pull/5011) Update htaccess.txt
6. Perbaiki penulisan GitHub.
7. Hapus tabel tidak digunakan.
8. Perbaiki Local arbitrary file code execution.
9. Helper sebutan desa.
10. Perbaiki job dan kosongkan DB.
11. Perbaiki duplikasi penamaan fuction grup akses.


### Rilis Umum v23.01 = 22.06-premium
#### [22.06-premium]

Di rilis ini, versi 22.06-premium menyediakan Sinkronisasi data Program Bantuan dan Pembangunan ke OpenDK. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada balongbesuk yang terus berkontribusi.

#### Penambahan Fitur

1. [#34](https://github.com/OpenSID/wiki-layanan-opendesa/issues/34) Sesuaikan aturan mengaktifkan pemesanan layanan OpenSID.
2. [#4919](https://github.com/OpenSID/OpenSID/issues/4919) Munculkan isian KITAS hanya pada status WNA.
3. [#5132](https://github.com/OpenSID/OpenSID/issues/5132) Sediakan pengaturan untuk mengganti latar halaman rekam kehadiran.
4. [#5127](https://github.com/OpenSID/OpenSID/issues/5127) Wajibkan isian alamat sebelumnya pada penambahan penduduk datang / masuk.
5. [#5159](https://github.com/OpenSID/OpenSID/issues/5159) Sediakan demo akun untuk Layanan Mandiri.
6. [#5147](https://github.com/OpenSID/OpenSID/issues/5147) Sediakan metode pengenalan gawai rekam kehadiran yang lebih aman.
7. [#5004](https://github.com/OpenSID/OpenSID/issues/5004) Sederhanakan penggunaan qrcode agar tidak membebankan hosting.
8. [#4895](https://github.com/OpenSID/OpenSID/issues/4895) Sembunyikan harga jual jika status jenis mutasi "Disumbangkan" pada detail mutasi.
9. [#5014](https://github.com/OpenSID/OpenSID/issues/5014) Sediakan seeder untuk instalasi awal.
10. [#302](https://github.com/OpenSID/OpenDK/issues/302) Kirim peta desa ke OpenDK.
11. [#5085](https://github.com/OpenSID/OpenSID/issues/5085) Tambah captcha pada fitur lupa password siteman.
12. [#3909](https://github.com/OpenSID/OpenSID/issues/3909) Sinkronisasi data Pembangunan OpenSID ke OpenDK.
13. [#5208](https://github.com/OpenSID/OpenSID/issues/5208) Hapus folder desa-contoh dan buat folder desa menggunakan script.
14. [#5179](https://github.com/OpenSID/OpenSID/issues/5179) Sediakan Daftar Kontak Penduduk pada modul Hubung Warga.
15. [#5167](https://github.com/OpenSID/OpenSID/issues/5167) Tambah pengaturan logo burung garuda pada surat.
16. [#5205](https://github.com/OpenSID/OpenSID/issues/5205) Isi kode desa dari desa/config/config.php saat instalasi awal.
17. [#5209](https://github.com/OpenSID/OpenSID/issues/5209) Sediakan backup folder desa berukuran besar melalui aplikasi.
18. [#5245](https://github.com/OpenSID/OpenSID/issues/5245) Sinkronisasi data Program Bantuan OpenSID ke OpenDK.
19. [#5246](https://github.com/OpenSID/OpenSID/issues/5246) Sediakan ekspor data Program Bantuan untuk Impor di OpenDK.
20. [#5003](https://github.com/OpenSID/OpenSID/issues/5003) Sediakan tombol untuk hapus foto profil penduduk yang sudah di unggah.

#### Perbaikan BUG

1. [#5207](https://github.com/OpenSID/OpenSID/issues/5207) Perbaiki gagal impor siskuedes (Error : Data too long for column 'Keterangan' tabel keuangan_ta_spj_sisa).
2. [#5170](https://github.com/OpenSID/OpenSID/issues/5170) Perbaiki tampilan informasi staf untuk absensi pada modul pengguna.
3. [#5198](https://github.com/OpenSID/OpenSID/issues/5198) Perbaiki gagal simpan pemudik non domisili pada modul siaga covid-19.
4. [#5212](https://github.com/OpenSID/OpenSID/issues/5212) Perbaiki kirim pesan ke OpenDK jika token kosong.
5. [#4883](https://github.com/OpenSID/OpenSID/issues/4883) Perbaiki tombol kembali pada arsip desa untuk dokumen penduduk.
6. [#5217](https://github.com/OpenSID/OpenSID/issues/5217) Perbaiki pengaturan aktif/nonaktifkan halaman kehadiran yang tidak berfungsi.
7. [#5214](https://github.com/OpenSID/OpenSID/issues/5214) Perbaiki daftar dokumen surat keterangan kematian yang tampil tidak sesuai.
8. [#5176](https://github.com/OpenSID/OpenSID/issues/5176) Perbaiki akta perkawinan dan tanggal menikah ikut terhapus ketika status status kawin diubah menjadi cerai hidup / cerai mati.
9. [#5202](https://github.com/OpenSID/OpenSID/issues/5202) Sembunyikan icon pesan OpenDK pada header jika modul dimatikan.
10. [#5224](https://github.com/OpenSID/OpenSID/issues/5224) Perbaiki hari kelahiran pada lampiran Surat Keterangan Kelahiran yang tampil tidak benar.
11. [#5219](https://github.com/OpenSID/OpenSID/issues/5219) Perbaiki daftar perangkat desa di kehadiran yang tidak tampil dengan benar.
12. [#5243](https://github.com/OpenSID/OpenSID/issues/5243) Perbaiki sebutan kepala desa dan sebutan desa pada template surat yang tidak sesuai.

#### Perubahan Teknis

1. Hapus menu login admin dan layanan mandiri pada contoh_data_awal.
2. Satukan helper underscore() dan ununderscore().
3. Perbaiki migrasi berulang tipe data kolom value dari varchar ke text.
4. Penyesuaian pengecekan rilis aplikasi OpenSID Premium dan Umum.
5. Penyesuaian repositori rilis premium dari berputar menjadi rilis-premium.
6. Lewati ganti passwod default untuk ENVIRONMENT Development.
7. Pindahkan versi kirim aplikasi ke layanan hanya jika melakukan migrasi.
8. Sesuaikan tampilan halaman home.
9. Sediakan tombol perbarui cache layanan pelanggan.
10. Sesuaikan sebutan desa pada modul identitas desa yang tidak sesuai.
11. [#5237](https://github.com/OpenSID/OpenSID/issues/5237) Sederhanakan pemanggilan tracksid dengan menghapus token_opensid, gunakan token_pantau.
12. Perpanjang layanan.
13. [#63](https://github.com/OpenSID/wiki-layanan-opendesa/issues/63) Batasi jalankan migrasi sesuai versi dan masa langganan.

### Rilis Umum v23.02 = 22.07-premium
#### [22.07-premium]

Di rilis ini, versi 22.07-premium menyediakan integrasi aplikasi stunting ke OpenSID dan fitur baru surat TinyMCE. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada balongbesuk yang terus berkontribusi.

#### Penambahan Fitur

1. [#5206](https://github.com/OpenSID/OpenSID/issues/5206) Tampilkan peringatan langganan SaaS akan berakhir.
2. [#5210](https://github.com/OpenSID/OpenSID/issues/5210) Backup folder desa secara inkremental.
3. [#4680](https://github.com/OpenSID/OpenSID/issues/4680) Integrasikan aplikasi stunting oleh komunitas ke OpenSID.
4. [#5108](https://github.com/OpenSID/OpenSID/issues/5108) Buat template surat menggunakan TinyMCE.


#### Perbaikan BUG

1. [#5249](https://github.com/OpenSID/OpenSID/issues/5249) Perbaiki impor data penduduk terbaca ganda.
2. [#5255](https://github.com/OpenSID/OpenSID/issues/5255) Perbaiki qr code surat yaang mengarah ke github opensid.
3. [#5261](https://github.com/OpenSID/OpenSID/issues/5261) Perbaiki data lampiran surat keterangan pindah penduduk tidak tampil.
4. [#5264](https://github.com/OpenSID/OpenSID/issues/5264) Perbaiki IDM Kemendes tidak dapat di perbaharui jika respon dari api tidak sesuai.
5. [#5263](https://github.com/OpenSID/OpenSID/issues/5263) Perbaiki statistik pada peta wilayah dusun tidak tampil.
6. [#5177](https://github.com/OpenSID/OpenSID/issues/5177) Perbaiki data jumlah keluarga tidak tampil pada Statistik Penduduk Laporan Bulanan.
7. [#5267](https://github.com/OpenSID/OpenSID/issues/5267) Perbaiki isian jumlah biaya pembangunan tidak bisa lebih dari 9 digit.
8. [#5265](https://github.com/OpenSID/OpenSID/issues/5265) Perbaiki duplikasi peserta program bantuan pada semua sasaran bantuan.
9. [#5269](https://github.com/OpenSID/OpenSID/issues/5269) Perbaiki error saat ubah artikel dengan grup pengguna bukan bawaan sistem.
10. [#5272](https://github.com/OpenSID/OpenSID/issues/5272) Perbaiki tidak bisa tampilkan feed.
11. [#5279](https://github.com/OpenSID/OpenSID/issues/5279) Perbaiki an/ub pada menu permohonan surat tidak muncul.
12. [#5277](https://github.com/OpenSID/OpenSID/issues/5277) Perbaiki masih bisa hapus pengguna yang sudah lakukan absensi kehadiran.
13. [#5285](https://github.com/OpenSID/OpenSID/issues/5285) Perbaiki notifikasi status langganan.
14. [#5286](https://github.com/OpenSID/OpenSID/issues/5286) Perbaiki error console [Uncaught TypeError: Cannot read properties of undefined (reading 'settings')]
15. [#5287](https://github.com/OpenSID/OpenSID/issues/5287) Perbaiki surat keterangan pindah penduduk.
16. [#5289](https://github.com/OpenSID/OpenSID/issues/5289) Perbaiki gagal install v22.06-premium di shared hosting.
#### Perubahan Teknis

1. [#1070](https://github.com/OpenSID/premium/pull/1070) Teknis perbaiki view database blank, rubah ke error 500.
2. [#1075](https://github.com/OpenSID/premium/pull/1075) Teknis perbaiki backup tidak jalan di VPS.
3. [#1080](https://github.com/OpenSID/premium/pull/1080) Teknis perbaiki hapus fungsi yang tidak diperlukan.
4. [#109](https://github.com/OpenSID/wiki-layanan-opendesa/issues/109) Teknis tidak bisa cetak nota pelanggan jika ada layanan yg belum lunas.


### Rilis Umum v23.03 = 22.08-premium
#### [22.08-premium]

Di rilis ini, versi 22.08-premium menyediakan pengaturan masa berlaku surat agar bisa dipilih untuk dihilangkan atau ditampilkan pada form surat. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada Irvan1609 yang terus berkontribusi.

#### Penambahan Fitur

1. [#5311](https://github.com/OpenSID/OpenSID/issues/5311) Bersihkan cache blade setiap selesai migrasi.
2. [#5307](https://github.com/OpenSID/OpenSID/issues/5307) Menambahkan masa berlaku surat agar bisa dipilih untuk dihilangkan atau ditampilkan pada form surat.
3. [#5306](https://github.com/OpenSID/OpenSID/issues/5306) Mengalihkan ke arsip atau daftar surat setelah cetak surat.
4. [#5313](https://github.com/OpenSID/OpenSID/issues/5313) Periksa database pengguna dan kata sandi bawaan.
5. [#5305](https://github.com/OpenSID/OpenSID/issues/5305) Menambahkan pengaturan jenis huruf bawaan.
6. [#5405](https://github.com/OpenSID/OpenSID/issues/5405) Menambahkan info email yg terkirim untuk verifikasi pendaftaran kerjasama.
7. [#5409](https://github.com/OpenSID/OpenSID/issues/5409) Surat yang sudah selesai dibuatkan pdf dan hasilnya tersimpan di dalam server.

#### Perbaikan BUG

1. [#5321](https://github.com/OpenSID/OpenSID/issues/5321) Merapikan informasi report ketika ada duplicate data tanggal.
2. [#5314](https://github.com/OpenSID/OpenSID/issues/5314) Membatasi Impor data penduduk dengan No KK < 16 digit akan gagal import.
3. [#5339](https://github.com/OpenSID/OpenSID/issues/5339) Mengatasi paging halaman tidak ditemukan pada album galeri yang lebih dari 10 gambar.
4. [#5341](https://github.com/OpenSID/OpenSID/issues/5341) Mengatasi tombol batal pada popup pengaturan pelanggan yang tidak berfungsi.
5. [#5322](https://github.com/OpenSID/OpenSID/issues/5322) Menambahkan keterangan & notifikasi tidak bisa input kode lembaga & kelompok.
6. [#5312](https://github.com/OpenSID/OpenSID/issues/5312) Mengatasi duplikat atas nama di pengurus & memperbarui penyesuaian a.n pamong ketika di update.
7. [#5320](https://github.com/OpenSID/OpenSID/issues/5320) Menghilangkan menu pertahanan didalam grup stunting pada pengguna.
8. [#5323](https://github.com/OpenSID/OpenSID/issues/5323) Mengatasi penambahan surat baru dengan cara menambahkannya di folder desa/template-surat.
9. [#5369](https://github.com/OpenSID/OpenSID/issues/5369) Manampilkan token dari layanan di opensid untuk dicopy oleh pengguna.
10. [#5352](https://github.com/OpenSID/OpenSID/issues/5352) Menampilkan QR Code yang tidak muncul saat surat dicetak padahal sudah diatur di pengaturan surat.
11. [#5310](https://github.com/OpenSID/OpenSID/issues/5310) Mengatasi Foto dan JK pada KK kosong yang tidak sesuai.
12. [#5370](https://github.com/OpenSID/OpenSID/issues/5370) Menambahkan validasi dan ketentuan-ketentuan yang berhubungan dengan pendaftaran kerjasama.
13. [#5377](https://github.com/OpenSID/OpenSID/issues/5377) Merapikan typo pada alert saat menambah hari libur dengan tanggal yang sama.
14. [#5379](https://github.com/OpenSID/OpenSID/issues/5379) Mengatasi error saat cetak PDF di menu cetak surat saat hanya ada a.n.
15. [#5380](https://github.com/OpenSID/OpenSID/issues/5380) Mengatasi error saat cetak surat menggunakan tinyMce.
16. [#5351](https://github.com/OpenSID/OpenSID/issues/5351) Mengatasi penginputan NIK lebih dari 16 digit saat mencetak surat domisili non warga.
17. [#5357](https://github.com/OpenSID/OpenSID/issues/5357) Mengatasi tidak bisa mengisi umur lebih dari 12 bulan pada data stunting pemantauan bulanan anak 0-2 tahun
18. [#5373](https://github.com/OpenSID/OpenSID/issues/5373) Mengatasi gambar gagal disimpan tapi alert nya berhasil disimpan.
19. [#5389](https://github.com/OpenSID/OpenSID/issues/5389) Perbaikan upload dokumen kerjasama menjadi tidak wajib.
20. [#5374](https://github.com/OpenSID/OpenSID/issues/5374) Perbaiki validasi saat input token pelanggan dan perbaiki notif yang tidak muncul.
21. [#5402](https://github.com/OpenSID/OpenSID/issues/5402) Perbaiki tampilan keterangan gambar di peta agar bisa enter ke bawah.
22. [#5390](https://github.com/OpenSID/OpenSID/issues/5390) Merubah cara backup inkremental yang memberatkan menjadi lebih ringan.
23. [#5394](https://github.com/OpenSID/OpenSID/issues/5394) Mengatasi menu aktif pada saat klik kategori lembaga.
24. [#5346](https://github.com/OpenSID/OpenSID/issues/5346) Menambahkan notifikasi gagal masuk jika akun staf / perangkat desa di non-aktifkan.
25. [#5416](https://github.com/OpenSID/OpenSID/issues/5416) Memperbaiki struktur perangkat tidak akan tampil/ tidak tersusun jika salah satu nama menggunakan tanda petik.
26. [#5390](https://github.com/OpenSID/OpenSID/issues/5390) Menambahkan daftar folder pada backup inkremental.
27. [#5180](https://github.com/OpenSID/OpenSID/issues/5180) Menampilkan icon waktu pada posting artikel & edit artikel.
28. [#5366](https://github.com/OpenSID/OpenSID/issues/5366) Memperbaiki tombol edit pada menu stunting bulanan ibu hamil.
29. [#5420](https://github.com/OpenSID/OpenSID/issues/5420) Merapikan tombol pada edit data penduduk.
30. [#5418](https://github.com/OpenSID/OpenSID/issues/5418) Memperbaiki tidak bisa hapus data hasil dari input stunting bulanan ibu hamil.
31. [#5427](https://github.com/OpenSID/OpenSID/issues/5427) Menampilkan data Logo, alamat, telepon pada halaman maintenace ketika mode offline yang sebelumnya tidak tampil.
32. [#5426](https://github.com/OpenSID/OpenSID/issues/5426) Memperbaiki tidak bisa menghapus surat tinymce yang dibuat baru di Pengaturan surat.
33. [#5419](https://github.com/OpenSID/OpenSID/issues/5419) Memperbaiki hasil expor DB yang tidak bisa di impor kembali krn adanya tgl 0000-000-000 00:00:00.
34. [#5325](https://github.com/OpenSID/OpenSID/issues/5325) Memperbaiki solusi croping gambar slider menjadi menyesuaikan panjang dan lebar slider.
35. [#1132](https://github.com/OpenSID/premium/issues/1132) Memperbaiki permohonan surat di layanan mandiri yang tidak bisa dibatalkan.
36. [#5268](https://github.com/OpenSID/OpenSID/issues/5268) Memperbaiki gagal buka halaman jika tidak bisa akses layanan.
37. [#5359](https://github.com/OpenSID/OpenSID/issues/5359) Memperbaiki realisasi APBDes tidak sama antara OpenSID dan Siskeudes.
38. [#5431](https://github.com/OpenSID/OpenSID/issues/5431) Menambahkan kategori di feed.
39. [#5421](https://github.com/OpenSID/OpenSID/issues/5421) Memperbaiki laporan jumlah awal bulan tidak sesuai denga akhir bulan sebelumnya.

#### Perubahan Teknis

1. [#5260](https://github.com/OpenSID/OpenSID/issues/5260) Menghilangkan fitur kosongkan database.
2. Update .gitignore.

### Rilis Umum v23.04 = 22.09-premium
#### [22.09-premium]

Di rilis ini, versi 22.09-premium menyediakan fitur TTE dan penyesuaian alur pemeriksaan surat. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada Irvan1609 yang terus berkontribusi.

#### Penambahan Fitur

1. [#5232](https://github.com/OpenSID/OpenSID/issues/5232) Penambahan pengaturan default jenis peta yang digunakan.
2. [#5308](https://github.com/OpenSID/OpenSID/issues/5308) Penambahan unduh template rtf bawaan sistem yang sudah di ubah.
3. [#5266](https://github.com/OpenSID/OpenSID/issues/5266) Penambahan tampilan dan pencarian tag id card pada data pemilih.
4. [#5304](https://github.com/OpenSID/OpenSID/issues/5304) Penambahan format surat TinyMCE kepermohonan surat layanan mandiri.
5. [#5270](https://github.com/OpenSID/OpenSID/issues/5270) Sesuaikan alur pemeriksaan surat.
6. [#5273](https://github.com/OpenSID/OpenSID/issues/5273) Penambahan notifikasi ketika ada surat permintaan surat untuk diperiksa atau ditandatangani.
7. [#5412](https://github.com/OpenSID/OpenSID/issues/5412) Penambahan fitur untuk menentukan kepala desa dan sekdes hanya di pemerintah desa.
8. [#5233](https://github.com/OpenSID/OpenSID/issues/5233) Penambahan menu tupoksi pada menu pemerintah desa.
9. [#4962](https://github.com/OpenSID/OpenSID/issues/4962) Penambahan filter data pencarian pendudukan bukan peserta program bantuan.
10. [#5301](https://github.com/OpenSID/OpenSID/issues/5301) Penambahan input ibu dengan status di kk selain istri tidak bisa ( menantu dll ) dan anak ( cucu dll) di menu kia.
11. [#4464](https://github.com/OpenSID/OpenSID/issues/4464) Penambahan opsi sembunyikan luas area di map.
12. [#5271](https://github.com/OpenSID/OpenSID/issues/5271) Penambahan penyesuaian alur pemeriksaan surat pada layanan mandiri.
13. [#1161](https://github.com/OpenSID/premium/issues/1161) Penyesuaian fungsi tombol a.n dan u.b pada pengaturan perangkat desa.
14. [#5480](https://github.com/OpenSID/OpenSID/issues/5480) Menyediakan fungsi untuk menghapus cache desa dan blade pada menu pengaturan info sistem diadmin.
15. [#4838](https://github.com/OpenSID/OpenSID/issues/4838) Penambahan tidak menggunakan akseptor KB pada data penduduk.
16. [#5495](https://github.com/OpenSID/OpenSID/issues/5495) Penambahan default orientasi kertas dan ukuran kertas pada tinymce.
17. [#5295](https://github.com/OpenSID/OpenSID/issues/5295) Penambahan Form input hasil ukur berat & tinggi pada menu stunting.
18. [#5324](https://github.com/OpenSID/OpenSID/issues/5324) Penambahan detail data alamat ibu saat menginput data kia.
19. [#5489](https://github.com/OpenSID/OpenSID/issues/5489) Penambahan menu SDGS.
20. [#5492](https://github.com/OpenSID/OpenSID/issues/5492) Penambahan alasan tolak ketika verifikasi surat.
21. [#5319](https://github.com/OpenSID/OpenSID/issues/5319) Penambahan filter data anak berdasarkan nomor kk ibu.
22. [#5424](https://github.com/OpenSID/OpenSID/issues/5424) Penambahan log keluarga pindah datang pada laporan bulanan.
23. [#4835](https://github.com/OpenSID/OpenSID/issues/4835) Penambahan pengaturan untuk mengaktifkan / non aktifkan modul tte.
24. [#5410](https://github.com/OpenSID/OpenSID/issues/5410) Penambahan pengisian passphrase yang hanya bisa dilakukan oleh kepala desa dan hanya saat tte aktif.
25. [#5407](https://github.com/OpenSID/OpenSID/issues/5407) Penambahan template untuk penempatan kotak Info BSRE di surat TinyMCE.
26. [#4853](https://github.com/OpenSID/OpenSID/issues/4853) Penambahan penanganan exception dalam proses TTE.
27. [#5501](https://github.com/OpenSID/OpenSID/issues/5501) Penambahan validasi anjungan dari layanan.
28. [#5448](https://github.com/OpenSID/OpenSID/issues/5448) Penambahan tombol memberhentikan proses backup inkremental.
29. [#5503](https://github.com/OpenSID/OpenSID/issues/5503) Penambahan inputan waktu pemeriksaan dimenu stunting.
30. [#5315](https://github.com/OpenSID/OpenSID/issues/5315) Penambahan pengaturan surat untuk menampilkan header dan footer surat TinyMCE.
31. [#5302](https://github.com/OpenSID/OpenSID/issues/5302) Penambahan pilih data penduduk dinamis pada surat TinyMCE.
32. [#4835](https://github.com/OpenSID/OpenSID/issues/4835) Penambahan fitur TTE versi demo.

#### Perbaikan BUG

1. [#5452](https://github.com/OpenSID/OpenSID/issues/5452) Menghilangkan tampil tag ["desa"] pada halaman periksa.
2. [#5457](https://github.com/OpenSID/OpenSID/issues/5457) Menambahkan inputan manual untuk nama desa jika tidak ada respon dari pantau.
3. [#1188](https://github.com/OpenSID/premium/issues/1188) Menambahkan notifikasi beberapa modul gagal muat jika tidak terhubung ke internet.
4. [#5472](https://github.com/OpenSID/OpenSID/issues/5472) Mengatasi data entri NIK warga luar desa tidak bisa input lebih dari satu kali di menu buku tanah.
5. [#5471](https://github.com/OpenSID/OpenSID/issues/5471) Memperbaiki perintah group by pada Laporan rincian realisasi hasil dari impor siekudes.
6. [#5456](https://github.com/OpenSID/OpenSID/issues/5456) Memperbaiki buat surat tinymce yang tidak berhasil generate pdf.
7. [#1202](https://github.com/OpenSID/premium/issues/1202) Menghapus pengecekan url tidak valid di identitas desa.
8. [#5475](https://github.com/OpenSID/OpenSID/issues/5475) Perbaiki last login tidak diperbarui setelah login.
9. [#5478](https://github.com/OpenSID/OpenSID/issues/5478) Memperbaiki jJudul pada jumlah covid desa tidak tampil.
10. [#5477](https://github.com/OpenSID/OpenSID/issues/5477) Memperbaiki notifikasi saat mengembalikan status dasar penduduk.
11. [#5486](https://github.com/OpenSID/OpenSID/issues/5486) Memperbaiki pencarian nama ibu dari tambah anak ke 2 dari menu kia.
12. [#5487](https://github.com/OpenSID/OpenSID/issues/5487) Memperbaiki tampilan konsisten infrastruktur desa yang ditampilkan pada web dan admin.
13. [#5497](https://github.com/OpenSID/OpenSID/issues/5497) Memperbaiki tampilan inputan klasifikasi pindah pada form lampiran F-1.03.
14. [#5504](https://github.com/OpenSID/OpenSID/issues/5504) Memperbaiki tampilan data pada tabel status gizi anak menjadi singkatan huruf.
15. [#5513](https://github.com/OpenSID/OpenSID/issues/5513) Memperbaiki tampilan pengaturan margin.
16. [#5498](https://github.com/OpenSID/OpenSID/issues/5498) Memperbaiki laporan analisis saat di unduh datanya tidak tampil.
17. [#1187](https://github.com/OpenSID/premium/issues/1187) Cek koneksi saat memanggil asset external agar dapat opensid jalan tanpa internet.
18. [#5476](https://github.com/OpenSID/OpenSID/issues/5476) Memperbaiki luas tanah tidak bisa tersimpan di menu bumindes tanah kas desa.
19. [#5522](https://github.com/OpenSID/OpenSID/issues/5522) Memperbaiki footer surat mepet dengan isi surat.
20. [#5482](https://github.com/OpenSID/OpenSID/issues/5482) Merubah nama file foto aparatur desa yang menampilkan NIK.
21. [#5528](https://github.com/OpenSID/OpenSID/issues/5528) Memperbaiki pengaturan masa berlaku tidak berfungsi pada surat pengantar.
22. [#5527](https://github.com/OpenSID/OpenSID/issues/5527) Memperbaiki edit sebelum cetak PDF tidak berfungsi.
23. [#5505](https://github.com/OpenSID/OpenSID/issues/5505) Memperbaiki scorecard konvergensi pada tabel jumlah sasaran dan tabel hasil pengukuran tidak berfungsi dengan benar.
24. [#5545](https://github.com/OpenSID/OpenSID/issues/5545) Memperbaiki judul peraturan desa tidak tersimpan / kosong.
25. [#5541](https://github.com/OpenSID/OpenSID/issues/5541) Memperbaiki surat rtf mengganti masa berlaku menjadi "-" ketika pengaturan masa berlaku 0.
26. [#1277](https://github.com/OpenSID/OpenSID/issues/1277) Perbaiki sinkronisasi program bantuan yang terhapus di opendk.

#### Perubahan Teknis

1. Teknis rapikan penulisan code seeder data awal.
2. Pengecekan validasi premium dimulai dari identitas desa.
3. Merapikan select option pada pilih tahun id menu status desa.
4. Menambahkan required pada form edit album.
5. Mengembalikan fungsi pencarian cetak surat.
6. Menambahkan penjelasan tambahan di impor analisis.
7. Memperbarui .gitignore.
8. Deploy Website Berputar.

### Rilis Umum v23.05 = 22.10-premium
#### [22.10-premium]

#### Penambahan Fitur
1. [#5544](https://github.com/OpenSID/OpenSID/issues/5544) Menambahkan paginasi di halaman peraturan_desa pada halaman depan.
2. [#5001](https://github.com/OpenSID/OpenSID/issues/5001) Menambahkan robots.txt.
3. [#5595](https://github.com/OpenSID/OpenSID/issues/5595) Menambahkan pengaturan untuk menampilkan teks berjalan pada anjungan/layanan mandiri.
4. [#5345](https://github.com/OpenSID/OpenSID/issues/5345) Membatasi akses tombol perbarui surat hanya pada group administrator saja.
5. [#5549](https://github.com/OpenSID/OpenSID/issues/5549) Mengubah responsive navbar OpenSID.
6. [#2565](https://github.com/OpenSID/OpenSID/issues/2565) Menambahkan inputan link dokumen pada menu sekretariat di sub menu informasi publik.
7. [#5076](https://github.com/OpenSID/OpenSID/issues/5076) Menambahkan perhitungan otomatis umur tahun dan bulan di form pemantauan bulanan anak 0 - 2 tahun.
8. [#5309](https://github.com/OpenSID/OpenSID/issues/5309) Menambahkan kode isian dinamis pada surat TinyMCE.
9. [#5515](https://github.com/OpenSID/OpenSID/issues/5515) Menambahkan pengaturan min dan max zoom pada peta.
10. [#5508](https://github.com/OpenSID/OpenSID/issues/5508) Menambahkan cara membaca perangkat anjungan dengan menggunakan ID Browser.
11. [#5563](https://github.com/OpenSID/OpenSID/issues/5563) Menambahkan tombol peninjauan surat pada pengaturan surat TinyMCE.
12. [#1325](https://github.com/OpenSID/premium/issues/1325) Penyesuaian footer TTE bawaan sistem pada surat TinyMCE.
13. [#5296](https://github.com/OpenSID/OpenSID/issues/5296) Menambahkan pencarian spesifik penduduk berdasarkan umur.
14. [#5555](https://github.com/OpenSID/OpenSID/issues/5555) Menambahkan font bookman old style ke pengaturan surat TinyMCE.
15. [#5297](https://github.com/OpenSID/OpenSID/issues/5297) Menambahkan pengaturan dimensi logo.
16. [#5538](https://github.com/OpenSID/OpenSID/issues/5538) Menambahkan pengaturan pesan telegram untuk informasi pengajuan surat.
17. [#3255](https://github.com/OpenSID/OpenSID/issues/3255) Menambahkan gelar depan & belakang untuk pemerintah desa yg diambil dari data penduduk.
18. [#5274](https://github.com/OpenSID/OpenSID/issues/5274) Menambahkan daftar anggota dari kartu anggota keluarga dalam penambahan anggota rumah tangga.
19. [#4719](https://github.com/OpenSID/OpenSID/issues/4719) Menambahkan tombol penduduk dan keluarga datang lagi pada log penduduk.
20. [#4943](https://github.com/OpenSID/OpenSID/issues/4943) Penyesuaian template format F-1.01 dengan model terbaru.
21. [#5247](https://github.com/OpenSID/OpenSID/issues/5247) Menambahkan restore folder desa melalui OpenSID.
22. [#5675](https://github.com/OpenSID/OpenSID/issues/5675) Menambahkan status penggunaan TTE dari OpenSID.
23. [#5596](https://github.com/OpenSID/OpenSID/issues/5596) Menambahkan pengaturan untuk artikel anjungan.
24. [#5594](https://github.com/OpenSID/OpenSID/issues/5594) Menambahkan pengaturan untuk menampilkan menu-menu anjungan.
25. [#5662](https://github.com/OpenSID/OpenSID/issues/5662) Menambahkan menu anjungan tersendiri dan menghapus menu anjungan dari layanan mandiri.
26. [#1332](https://github.com/OpenSID/premium/issues/1332) Menambahkan Integrasi OpenSID dengan API TTE.
27. [#5178](https://github.com/OpenSID/OpenSID/issues/5178) Menambahkan jenis pilihan pada tombol keluar di fitur kehadiran dan rekapitulasi.
28. [#4944](https://github.com/OpenSID/OpenSID/issues/4944) Penyesuaian format surat model F-1.02 dengan model terbaru.
29. [#5303](https://github.com/OpenSID/OpenSID/issues/5303) Menambahkan lampiran pada surat TinyMCE.
30. [#5593](https://github.com/OpenSID/OpenSID/issues/5593) Menambahkan panggilan view anjungan ke domain utama jika status langganan.
31. [#5240](https://github.com/OpenSID/OpenSID/issues/5240) Menambahkan pilihan dari input dinamis jenis peraturan desa.
32. [#1256](https://github.com/OpenSID/premium/issues/1256) Menambahkan tampilan layout tema anjungan.
33. [#5689](https://github.com/OpenSID/OpenSID/issues/5689) Tambahkan tombol copy id pengunjung di halaman masuk layanan mandiri.

#### Perbaikan BUG

1. [#5557](https://github.com/OpenSID/OpenSID/issues/5557) Perbaikan ejaan pada pengaturan TTE.
2. [#5560](https://github.com/OpenSID/OpenSID/issues/5560) Perbaikan surat lama tidak tampil di arsip surat pada akun sekdes dan kades.
3. [#5561](https://github.com/OpenSID/OpenSID/issues/5561) Perbaikan variabel [jabatan] tidak berfungsi untuk penandatangan sekdes & kades.
4. [#5562](https://github.com/OpenSID/OpenSID/issues/5562) Perbaikan nama pendidikan pada menu edit aparatur desa yang tidak muncul.
5. [#5532](https://github.com/OpenSID/OpenSID/issues/5532) Perbaikan tombol simpan menjadi lanjut tab berikutnya pada pembuatan surat TinyMCE.
6. [#5575](https://github.com/OpenSID/OpenSID/issues/5575) Perbaikan daftar surat yang tampil tidak berdasarkan pengaturan surat.
7. [#5559](https://github.com/OpenSID/OpenSID/issues/5559) Perbaikan akses halaman data suplemen yang tidak tampil.
8. [#5576](https://github.com/OpenSID/OpenSID/issues/5576) Perbaikan halaman lembaga & kelompok pada halaman webiste.
9. [#5574](https://github.com/OpenSID/OpenSID/issues/5574) Perbaikan kolom penandatangan pada layanan surat yang tidak muncul.
10. [#5568](https://github.com/OpenSID/OpenSID/issues/5568) Perbaikan variabel header pada my_controller.
11. [#5602](https://github.com/OpenSID/OpenSID/issues/5602) Perbaikan penulisan kata antrian/antiran menjadi antrean.
12. [#5559](https://github.com/OpenSID/OpenSID/issues/5559) Perbaikan tanggal periksa ibu hamil sesuai inputan.
13. [#5599](https://github.com/OpenSID/OpenSID/issues/5599) Perbaikan tombol upload dan camera tertutup agar responsive.
14. [#5591](https://github.com/OpenSID/OpenSID/issues/5591) Perbaikan tampilan data pemohon surat untuk rtf dan tinymce.
15. [#5609](https://github.com/OpenSID/OpenSID/issues/5609) Perbaikan migrasi log surat draft untuk dikembalikan kepermohonan surat.
16. [#5605](https://github.com/OpenSID/OpenSID/issues/5605) Perbaikan saring data arsip pada layanan surat.
17. [#5608](https://github.com/OpenSID/OpenSID/issues/5608) Perbaikan pengaturan footer agar bisa diperbarui.
18. [#5598](https://github.com/OpenSID/OpenSID/issues/5598) Perbaikan kode isian [form_pamong_nip] surat rtf lama.
19. [#5601](https://github.com/OpenSID/OpenSID/issues/5601) Perbaikan migrasi ref jabatan.
20. [#5600](https://github.com/OpenSID/OpenSID/issues/5600) Menggabungkan tabel favorit ke tabel semua surat.
21. [#5617](https://github.com/OpenSID/OpenSID/issues/5617) Perbaikan validasi pada inputan RW hanya nomor saja.
22. [#5618](https://github.com/OpenSID/OpenSID/issues/5618) Perbaikan validasi di tambah / edit data dusun wilayah administratif.
23. [#5621](https://github.com/OpenSID/OpenSID/issues/5621) Perbaikan ttd mengetahui kosong pada lampiran unduh RTF surat keterangan lahir.
24. [#5614](https://github.com/OpenSID/OpenSID/issues/5614) Menambahkan paramater pengenal lain pada penamaan file foto.
25. [#5619](https://github.com/OpenSID/OpenSID/issues/5619) Perbaikan impor sikuedes.
26. [#5613](https://github.com/OpenSID/OpenSID/issues/5613) Perbaikan pemetaan penduduk pada peta.
27. [#5606](https://github.com/OpenSID/OpenSID/issues/5606) Perbaikan input data kia ibu selain istri (menantu, dll).
28. [#5634](https://github.com/OpenSID/OpenSID/issues/5634) Perbaikan validasi nik pada surat keterangan kelahiran.
29. [#5616](https://github.com/OpenSID/OpenSID/issues/5616) Perbaikan scrollIntoView pada navigasi menu.
30. [#5624](https://github.com/OpenSID/OpenSID/issues/5624) Perbaikan pengaturan font bawaan pada surat TinyMCE.
31. [#5467](https://github.com/OpenSID/OpenSID/issues/5467) Perbaikan validasi bukti bayar untuk mitra.
33. [#5639](https://github.com/OpenSID/OpenSID/issues/5639) Perbaikan pemeriksaan kebutuhan sistem untuk php dan database.
34. [#5638](https://github.com/OpenSID/OpenSID/issues/5638) Perbaikan pemberitahuan pengaturan kehadiran.
35. [#5640](https://github.com/OpenSID/OpenSID/issues/5640) Perbaikan simpan perubahan data buku tanah kas desa.
36. [#5641](https://github.com/OpenSID/OpenSID/issues/5641) Perbaikan cetak dan unduh buku mutasi penduduk desa.
37. [#5642](https://github.com/OpenSID/OpenSID/issues/5642) Perbaikan template TinyMCE.
38. [#5644](https://github.com/OpenSID/OpenSID/issues/5644) Perbaikan penandatanganan halaman kerja sama tidak sesuai.
39. [#5645](https://github.com/OpenSID/OpenSID/issues/5645) Perbaikan tampilan lebar datatables menjadi konsisten.
40. [#5646](https://github.com/OpenSID/OpenSID/issues/5646) Perbaikan kolom isian yang diwajibkan pada saat mendaftarkan anjungan.
41. [#5643](https://github.com/OpenSID/OpenSID/issues/5643) Perbaikan periksa database dengan tabel ref_penduduk_hamil yang tidak tersedia.
42. [#5648](https://github.com/OpenSID/OpenSID/issues/5648) Perbaikan urutan jabatan tidak sesuai.
43. [#5647](https://github.com/OpenSID/OpenSID/issues/5647) Perbaikan validasi pengaturan gawai pada saat sesudah login.
44. [#5650](https://github.com/OpenSID/OpenSID/issues/5650) Perbaikan surat non warga yang tidak tampil di arsip surat.
45. [#5652](https://github.com/OpenSID/OpenSID/issues/5652) Perbaikan tabel sys_traffic untuk menerima data lebih besar.
46. [#5653](https://github.com/OpenSID/OpenSID/issues/5653) Perbaikan notifikasi kesalahan saat ambil Foto dengan Kamera jika tidak mendukung https/ssl.
47. [#5665](https://github.com/OpenSID/OpenSID/issues/5665) Perbaikan icon kunci yang diubah menjadi lonceng pada navbar.
48. [#5660](https://github.com/OpenSID/OpenSID/issues/5660) Perbaikan wajib isi pada kode lembaga & merubah url menjadi konsisten.
49. [#5670](https://github.com/OpenSID/OpenSID/issues/5670) Perbaikan gembok anjungan berfungsi terbalik.
50. [#5649](https://github.com/OpenSID/OpenSID/issues/5649) Perbaikan cara deteksi anjungan OpenSID.
51. [#5633](https://github.com/OpenSID/OpenSID/issues/5633) Perbaikan no KK sementara tidak berfungsi jika pecah KK apabila no KK sementara.
52. [#5671](https://github.com/OpenSID/OpenSID/issues/5671) Perbaikan hapus id pengunjung ketika tambah perangkat anjungan.
53. [#5682](https://github.com/OpenSID/OpenSID/issues/5682) Perbaikan sebutan kepala desa yang diambil dari jabatan tidak dari pengaturan.
54. [#5692](https://github.com/OpenSID/OpenSID/issues/5692) Perbaikan nama file unduh jalan, irigasi dan jaringan tidak sama.
55. [#5672](https://github.com/OpenSID/OpenSID/issues/5672) Perbaikan halaman kerjasama.
56. [#5518](https://github.com/OpenSID/OpenSID/issues/5518) Perbaikan alur surat jika tidak ada verifikasi sekdes/kades.
57. [#5676](https://github.com/OpenSID/OpenSID/issues/5676) Perbaikan load modal di menu tambah anggota keluarga.
58. [#5674](https://github.com/OpenSID/OpenSID/issues/5674) Perbaikan load modal di menu anggot Rumah tangga.
59. [#5696](https://github.com/OpenSID/OpenSID/issues/5696) Perbaikan auto logout halaman admin setelah  buka link kehadiran.
60. [#5694](https://github.com/OpenSID/OpenSID/issues/5694) Perbaikan pada nomor RT/RW dan alamat pada stunting tidak muncul.
61. [#5702](https://github.com/OpenSID/OpenSID/issues/5702) Perbaikan ketika cetak buku pembangunan sesuai tahun yang dipilih.
62. [#5699](https://github.com/OpenSID/OpenSID/issues/5699) Perbaikan penanda tangan terbalik saat cetak laporan.
63. [#5701](https://github.com/OpenSID/OpenSID/issues/5701) Perbaikan penyesuaian daftar widget dari tema yang terapkan.
64. [#5684](https://github.com/OpenSID/OpenSID/issues/5684) Perbaikan menambah validasi data import pada program bantuan.
65. [#5510](https://github.com/OpenSID/OpenSID/issues/5510) Perbaikan status penduduk hanya ada pilihan tetap.
66. [#5704](https://github.com/OpenSID/OpenSID/issues/5704) Perbaikan penandatangan cetak pada semua laporan munculkan hanya pamong aktif saja.
67. [#5720](https://github.com/OpenSID/OpenSID/issues/5720) Perbaikan pada saat tambah disposisi surat masuk.
68. [#5690](https://github.com/OpenSID/OpenSID/issues/5690) Perbaikan layanan mandiri siap di ambil tanpa di buatkan surat.
69. [#5727](https://github.com/OpenSID/OpenSID/issues/5727) Perbaikan status staf & bukan staf pada menu pengguna.
70. [#5723](https://github.com/OpenSID/OpenSID/issues/5723) Perbaikan migrasi umum ke premium.
71. [#5730](https://github.com/OpenSID/OpenSID/issues/5730) Perbaikan paramater permalink artikel menjadi 404 jika tidak tersedia.
72. [#5724](https://github.com/OpenSID/OpenSID/issues/5724) Perbaikan upload gambar pada TinyMCE.

#### Perubahan Teknis
1. Perbaikan teks pemberitahuan kerja sama.
2. Jalankan bersihkan cache setiap kali lakukan migrasi.
3. Hapus var_dump pada menu lihat profil.
4. Ganti package box/spout menjadi openspout/openspout.
5. Sesuaikan asset pada halaman admin.

### Rilis Umum v23.06 = 22.11-premium
#### [22.11-premium]

#### Penambahan Fitur

1. [#5484](https://github.com/OpenSID/OpenSID/issues/5484) Penambahan fitur modul DTKS.

#### Perbaikan BUG

1. [#5919](https://github.com/OpenSID/OpenSID/issues/5919) Perbaikan token kosong padahal cache sudah dan token sudah di input.
2. [#5915](https://github.com/OpenSID/OpenSID/issues/5915) Perbaikan modal pada laporan log bulanan.
3. [#5908](https://github.com/OpenSID/OpenSID/issues/5908) Perbaikan migrasi berulang.
4. [#5925](https://github.com/OpenSID/OpenSID/issues/5925) Perbaikan define LOKASI_CACHE RFM.
5. [#5905](https://github.com/OpenSID/OpenSID/issues/5905) Hapus pilihan desa pengguna opensid pada peta.
6. [#5913](https://github.com/OpenSID/OpenSID/issues/5913) Perbaikan sasaran program bantuan tidak muncul di rincian program.
7. [#5911](https://github.com/OpenSID/OpenSID/issues/5911) Perbaikan modul TTE tidak bisa melakukan TTD digital.
8. [#5937](https://github.com/OpenSID/OpenSID/issues/5937) Perbaikan migrasi hapus kk_sex pd tabel log_keluarga tidak jalan.
9. [#5906](https://github.com/OpenSID/OpenSID/issues/5906) Perbaikan edit pada artikel/halaman statis/simpan tidak ada perubahan.
10. [#5929](https://github.com/OpenSID/OpenSID/issues/5929) Penyesuaian 2 digit di belakang koma untuk APBDes yang tampilan di halaman website.
11. [#5933](https://github.com/OpenSID/OpenSID/issues/5933) Perbaikan produk hukum yg sudah dikunci namun masih bisa terlihat dibagian halaman produk hukum.
12. [#189](https://github.com/OpenSID/wiki-layanan-opendesa/issues/189) Penyesuaian keterangan premium pada info tanggal berlangganan di halaman status langganan.
13. [#5942](https://github.com/OpenSID/OpenSID/issues/5942) Perbaikan satuan waktu pembangunan.
14. [#5952](https://github.com/OpenSID/OpenSID/issues/5952) Perbaikan pemberitahuan penambahan user sudah ada dihalaman pengguna.
15. [#201](https://github.com/OpenSID/wiki-layanan-opendesa/issues/201) Perbaikan info pemesanan hilang pada rincian pemesanan lainnya.
16. [#5934](https://github.com/OpenSID/OpenSID/issues/5934) Hilangkan info history autocomplete pada beberapa form.
17. [#188](https://github.com/OpenSID/wiki-layanan-opendesa/issues/188) Penyesuaian info perpanjangan ditampilkan di home opensid seperti info ada update baru.
18. [#5950](https://github.com/OpenSID/OpenSID/issues/5950) Perbaikan ubah tanggal hari libur kehadiran.
19. [#5947](https://github.com/OpenSID/OpenSID/issues/5947) Perbaikan mode web non-aktif sama sekali.
20. [#5955](https://github.com/OpenSID/OpenSID/issues/5955) Perbaikan kode isian orang tua pada surat TinyMCE.
21. [#5927](https://github.com/OpenSID/OpenSID/issues/5927) Perbaikan hapus required pada form api OpenDK.
22. [#5961](https://github.com/OpenSID/OpenSID/issues/5961) Perbaikan tampilan anjungan yang berantakan.
23. [#5970](https://github.com/OpenSID/OpenSID/issues/5970) Perbaikan periksa jabatan ketika tidak tersedia jabatan sekdes atau kades.
24. [#5958](https://github.com/OpenSID/OpenSID/issues/5958) Perbaikan batasin tambah data pengaduan.
25. [#5963](https://github.com/OpenSID/OpenSID/issues/5963) Perbaikan form master analisis pengisian bobot wajib terisi.
26. [#5931](https://github.com/OpenSID/OpenSID/issues/5931) Perbaikan datatable pada pencarian data kehadiran.
27. [#5959](https://github.com/OpenSID/OpenSID/issues/5959) Perbaikan pengecekan kondisi user kades dengan pengaturan nomor surat.
28. [#5930](https://github.com/OpenSID/OpenSID/issues/5930) Perbaikan kehadiran perangkat pada layanan mandiri.
29. [#5979](https://github.com/OpenSID/OpenSID/issues/5979) Perbaikan footer surat TinyMCE.
30. [#5964](https://github.com/OpenSID/OpenSID/issues/5964) Perbaikan jumlah surat di dashboard dengan yang ada di arsip surat.
31. [#208](https://github.com/OpenSID/wiki-layanan-opendesa/issues/208) Perbaikan cetak nota ketika status sudah verifikasi.
32. [#5996](https://github.com/OpenSID/OpenSID/issues/5996) Perbaikan update pengaturan TTE.
33. [#1616](https://github.com/OpenSID/premium/issues/1616) Perbaikan cek kepala desa baru ketika aktifkan kembali kepala desa lama.
34. [#1615](https://github.com/OpenSID/premium/issues/1615) Perbaikan urutan utama untuk perangkat desa kades & sekdes.
35. [#5992](https://github.com/OpenSID/OpenSID/issues/5992) Perbaikan ganti penggunaan JSON_VALUE pada layanan mandiri.
36. [#5991](https://github.com/OpenSID/OpenSID/issues/5991) Perbaikan pada fungsi konsep pada surat TinyMCE.
37. [#5982](https://github.com/OpenSID/OpenSID/issues/5982) Perbaikan pencarian pada fitur stunting yang tidak berfungsi.
38. [#5981](https://github.com/OpenSID/OpenSID/issues/5981) Perbaikan penanda tangan yang tidak tampil di lampiran surat.
39. [#5932](https://github.com/OpenSID/OpenSID/issues/5932) Perbaikan jumlah program bantuan yang tidak sama dengan isi bantuan.
40. [#5990](https://github.com/OpenSID/OpenSID/issues/5990) Perbaikan review konsep surat TinyMCE.
41. [#6000](https://github.com/OpenSID/OpenSID/issues/6000) Perbaikan ubah nama buku peraturan desa menjadi buku peraturan di desa beserta output cetaknya.
42. [#5966](https://github.com/OpenSID/OpenSID/issues/5966) Perbaikan data rumah tangga yang hilang karena.

#### Perubahan Teknis

1. Hapus coding tidak digunakan.
2. BaseModel dan Observer.
3. Penyesuaian Pengaturan aplikasi.
4. Penambahan BaseEnum.
5. Pindahkan pengaturan font surat ke pengaturan aplikasi.

### Rilis Umum v23.07 = 22.12-premium
#### [22.12-premium]

#### Perbaikan BUG

1. [#1698](https://github.com/OpenSID/premium/issues/1698) Perbaikan validasi form unggah gambar pada modul pengaturan.
2. [#6074](https://github.com/OpenSID/OpenSID/issues/6074) Perbaikan terkait refaktor api tracksid yang tidak respon.
3. [#1682](https://github.com/OpenSID/premium/issues/1682) Perbaikan validasi form unggah gambar pada modul RFM TinyMCE.
4. [#6073](https://github.com/OpenSID/OpenSID/issues/6073) Perbaikan validasi form unggah gambar pada dokumen penduduk.
5. [#1724](https://github.com/OpenSID/premium/issues/1724) Perbaikan cek extension gambar & error pada saat restore database.
6. [#1692](https://github.com/OpenSID/premium/issues/1692) Perbaikan validasi form unggah file gambar di produk lapak.
7. [#6080](https://github.com/OpenSID/OpenSID/issues/6080) Perbaikan tulisan yang tidak rapi.
8. [#6082](https://github.com/OpenSID/OpenSID/issues/6082) Sesuaikan opsi dan tombol pada buku peraturan di desa.
9. [#6106](https://github.com/OpenSID/OpenSID/issues/6106) Sesuaikan hasil cetak buku aparat pemerintah desa.
10. [#6087](https://github.com/OpenSID/OpenSID/issues/6087) Perbaikan disable menu yang tidak berfungsi.
11. [#6093](https://github.com/OpenSID/OpenSID/issues/6093) Perbaikan tidak dapat mengembalikan status dasar pada log penduduk.
12. [#6104](https://github.com/OpenSID/OpenSID/issues/6104) Sesuaikan jumlah karakter maksimal 200 karakter pada judul artikel.
13. [#1613](https://github.com/OpenSID/premium/issues/1613) Sesuaikan button batal pada tambah/ubah data dusun/rt/rw.
14. [#6094](https://github.com/OpenSID/OpenSID/issues/6094) Perbaikan halaman berlangganan selalu reload.
15. [#6078](https://github.com/OpenSID/OpenSID/issues/6078) Perbaikan penjumlahan pada kolom JLH ART dan kolom jumlah keluarga.
16. [#1693](https://github.com/OpenSID/premium/issues/1693) Perbaikan validasi unggah file gambar di pembangunan.
17. [#6118](https://github.com/OpenSID/OpenSID/issues/6118) Perbaikan tombol kembalikan status terpilih pada form log penduduk tidak berfungsi.
18. [#6119](https://github.com/OpenSID/OpenSID/issues/6119) Perbaikan pilihan cetak buku administrasi desa.
19. [#6111](https://github.com/OpenSID/OpenSID/issues/6111) Perbaikan halaman layanan mandiri selalu reload di browser firefox.
20. [#6115](https://github.com/OpenSID/OpenSID/issues/6115) Perbaikan gawai anjungan terkunci otomatis dalam rentang waktu yg tidak menentu.
21. [#6120](https://github.com/OpenSID/OpenSID/issues/6120) Perbaikan update profile ketika id telegram kosong.
22. [#6102](https://github.com/OpenSID/OpenSID/issues/6102) Perbaikan jarak samping bagian artikel pada tema natra.
23. [#1756](https://github.com/OpenSID/premium/issues/1756) Perbaikan perbarui dan hapus data area tidak menghapus file unggahan.
24. [#6103](https://github.com/OpenSID/OpenSID/issues/6103) Perbaikan tema esensi artikel home posisi tidak pada tempatnya.
25. [#1816](https://github.com/OpenSID/premium/issues/1816) Perbaikan perbarui dan hapus data garis tidak menghapus file unggahan.
26. [#1834](https://github.com/OpenSID/premium/issues/1834) Perbaikan mengilangkan file yang telah di hapus dari folder desa untuk inputan lokasi.
27. [#1849](https://github.com/OpenSID/premium/issues/1849) Perbaikan gagal migrasi pada rev04.
28. [#1850](https://github.com/OpenSID/premium/issues/1850) Perbaikan jalankan migrasi Loading terus karena gagal komunikasi dengan api layanan.

#### Perubahan Teknis

1. Menambahkan accept file pada inputan file sesuai kebutuhan.
2. Hapus file yang tidak di gunakan.
3. RFM url_upload false.
4. [#1731](https://github.com/OpenSID/premium/issues/1731) Menambahkan timestamp unggah file di form pengaturan garis.
5. [#1732](https://github.com/OpenSID/premium/issues/1732) Menambahkan timestamp unggah file di form pengaturan area.
6. [#1754](https://github.com/OpenSID/premium/issues/1754) Menambahkan timestamp pada upload photo di menu lapak.
7. [#6108](https://github.com/OpenSID/OpenSID/issues/6108) Tampilkan keterangan singkat fungsi tombol perbaiki.
8. [#1737](https://github.com/OpenSID/premium/issues/1737) Penyesuaian proses restore folder desa .zip terkait keamaan.
9. [#1741](https://github.com/OpenSID/premium/issues/1741) Penyesuaian proses import pada menu suplemen.
10. [#1757](https://github.com/OpenSID/premium/issues/1757) Defined file folder app dan tambahkan index.php
11. [#1761](https://github.com/OpenSID/premium/issues/1761) Jangan sertakan file dan folder pada rilis.
12. [#1763](https://github.com/OpenSID/premium/issues/1763) Penyesuaian htaccess untuk batasi akses file.
13. [#1779](https://github.com/OpenSID/premium/issues/1779) Audit Keamanan - Modul Identitas Desa.
14. [#1786](https://github.com/OpenSID/premium/issues/1786) Audit Keamaan - merubah url untuk melihat atau mengunduh pada gambar pengaduan.
15. [#1781](https://github.com/OpenSID/premium/issues/1781) Audit Keamanan - modul pengurus.
16. [#1782](https://github.com/OpenSID/premium/issues/1783) Audit Keamanan - form tambah penduduk.
17. [#1788](https://github.com/OpenSID/premium/issues/1788) Audit Keamanan - enkrip link storage admin layanan mandiri.
18. [#1738](https://github.com/OpenSID/premium/issues/1738) Audit Keamanan - penyesuaian proses_sinkronkan() upload file zip dengan penyimpanan sementara.
19. [#1740](https://github.com/OpenSID/premium/issues/1740) Audit Keamanan - proses import program bantuan.
20. [#1770](https://github.com/OpenSID/premium/issues/1770) Audit Keamanan - form produk lapak.
21. [#1819](https://github.com/OpenSID/premium/issues/1819) Audit Keamanan - sembunyikan javascript.
22. [#1733](https://github.com/OpenSID/premium/issues/1733) Audit keamanan - form pengaturan latar belakang.
23. [#1771](https://github.com/OpenSID/premium/issues/1771) Audit keamanan - form pembangunan.
24. [#1765](https://github.com/OpenSID/premium/issues/1765) Audit keamanan - form galeri.
25. [#1808](https://github.com/OpenSID/premium/issues/1808) Audit keamanan - form artikel.
