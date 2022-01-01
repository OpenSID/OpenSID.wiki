##  Rilis Umum = (Rilis Premium - 6 Bulan)

Rilis Premium akan digabung ke Rilis Umum dengan jeda enam bulan setelah lunas. Yaitu Rilis Umum persis sama dengan Rilis Premium, hanya versi 6 bulan sebelumnya. 

Jadi kalau ingin memanfaatkan fitur baru lebih dulu, sebaiknya berlangganan Premium. Kalau sabar menunggu enam bulan, cukup gunakan Rilis Umum.

Tapi kalau ingin ikut membantu mengembangkan OpenSID, sebagai desa yg komit pada pemanfaatan SID, maka perlu berlangganan Premium. Dengan berlangganan Premium, desa anda akan membantu menjamin OpenSID terus dikembangkan. Informasi berlangganan Fitur Premium ada di https://opendesa.id/mengonlinekan-opensid/.

Sebagai informasi bagi pengguna, berikut ini didaftarkan fitur Rilis Premium yang akan digabung ke Rilis Umum yang akan datang. Perhatikan penomoran versi menggunakan format `dua-digit-tahun.dua-digit-bulan`. Jadi v21.07 adalah versi yg dirilis pada tanggal 1 Juli 2021.

## Rilis Selanjutnya


### Rilis Umum v22.02 = v21.07-premium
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

### Rilis Umum v22.03 = 21.08-premium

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

### Rilis Umum v22.04 = 21.09-premium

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


### Rilis Umum v22.05 = 21.10-premium
Di rilis ini, versi 21.10-premium, menyediakan **Buku Kegiatan Pembangunan di Buku Administrasi Pembangunan**. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada Agung Sugiarto, afa28 dan Cahyo Wicaksono yang terus berkontribusi. Terima kasih pula pada Cahyo Wicaksono yang baru mulai berkontribusi.

#### Penambahan Fitur
1. [#4179](https://github.com/OpenSID/OpenSID/issues/4179) Sediakan Buku Kegiatan Pembangunan di Buku Administrasi Pembangunan.
2. [#4410](https://github.com/OpenSID/OpenSID/issues/4410) Sekarang dokumen kelengkapan penduduk bisa diunduh atau ditampilkan (jika setting browser mendukung).
3. [#4371](https://github.com/OpenSID/OpenSID/issues/4371) Sekarang bisa menghapus lebih dari satu log file sekaligus.
4. [#4355](https://github.com/OpenSID/OpenSID/issues/4355) Sediakan subjek tingkat desa, dusun, rukun warga (RW) dan rukun tetangga (RT) untuk master analisis.
5. [#4122](https://github.com/OpenSID/OpenSID/issues/4122) Mengirim Buku Rekap Jumlah Penduduk ke OpenDK melalui API.
6. Sediakan fitur ekspor master analisis yang bisa langsung diimpor.
7. Sekarang impor master analisis membaca file xlsx, tidak lagi xls.

#### Perbaikan BUG
1. [#4408](https://github.com/OpenSID/OpenSID/issues/4408) Perbaiki tambah warga terdata di suplemen keluarga berdasarkan keluarga yang aktif.
2. [#4399](https://github.com/OpenSID/OpenSID/issues/4399) Perbaiki peta wilayah hasil impor file tipe .kml.
3. [#383](https://github.com/OpenSID/premium/issues/383) Perbaiki tidak bisa ubah password default pengguna baru.
4. [#4415](https://github.com/OpenSID/OpenSID/issues/4415) Perbaiki Cetak lembaga dan kelompok tidak tampil.
5. [#4425](https://github.com/OpenSID/OpenSID/issues/4425) Sekarang dokumen lampiran artikel bisa diunduh di tema klasik dan natra bawaan sistem.
6. [#4414](https://github.com/OpenSID/OpenSID/issues/4414) Perbaiki penanganan akses Responsive File Manager menggunakan session bawaan CI3.
7. [#389](https://github.com/OpenSID/premium/issues/389) Tambahkan validasi input nomor kartu keluarga terpisah dari validasi NIK.
8. [#388](https://github.com/OpenSID/OpenSID/issues/388) Sekarang kepala desa tidak wajib diisi pada saat mengubah identitas desa.
9. [#4426](https://github.com/OpenSID/OpenSID/issues/4426) Sesuaikan Nama Menu/Modul pada Admin dan web OpenSID dengan sebutan_desa/sebutan_kepala_desa
10. [$4419](https://github.com/OpenSID/OpenSID/issues/4419) Perbaiki impor data penduduk dengan NIK sementara.
11. [#4421](https://github.com/OpenSID/OpenSID/issues/4421) Perbaiki NIK sementara pada persuratan belum disesuaikan secara menyeluruh.
12. [#4439](https://github.com/OpenSID/OpenSID/issues/4439) Perbaiki error ketika kolom hubungan dalam keluarga tidak di isi saat menambah penduduk masuk.
13. [#4432](https://github.com/OpenSID/OpenSID/issues/4439) Sesuaikan hak akses level operator pada modul Pengguna.

#### Perubahan Teknis
1. Perbaiki migrasi yang gagal.
2. Sesuaikan icon peta wilayah dan widget info pelanggan.
3. Penyesuaian pengaturan basis data untuk pengguna/desa

### Rilis Umum v22.06 = 21.11-premium
Di rilis ini, versi 21.11-premium, menyediakan Kaitkan indikator/pertanyaan analisis dengan data saran penduduk dan keluarga, Tampilkan data Pembangunan di halaman WEB. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @andifahruddinakas dan @agungsugiarto yang terus berkontribusi.

#### Penambahan Fitur
1. [#4366](https://github.com/OpenSID/OpenSID/issues/4366) RSS Feeds artikel sekarang berisi tanggal unggah artikel.
2. [#4440](https://github.com/OpenSID/OpenSID/issues/4440) Perbaiki tampilan hasil analisis di web, supaya indikator ditampilkan per master analisis.
3. [#4446](https://github.com/OpenSID/OpenSID/issues/4446) Perbaiki surat keterangan nikah sesuai dg KEPDIRJEN BIMAS ISLAM NO. 473 TAHUN 2020.
4. [#4322](https://github.com/OpenSID/OpenSID/issues/4322) Sediakan notifikasi telegram ke pengguna admin / operator.
5. [#4376](https://github.com/OpenSID/OpenSID/issues/4376) Pencarian dan kategori produk pada web lapak.
6. [#3844](https://github.com/OpenSID/OpenSID/issues/3844) Perjelas keterangan data kependudukan wilayah pada halaman website desa.
7. [#3404](https://github.com/OpenSID/OpenSID/issues/3404) Penyesuaian Istilah Baru tentng COVID-19.
8. [#4402](https://github.com/OpenSID/OpenSID/issues/4402) Tampilkan data Pembangunan di halaman WEB.
9. [#4404](https://github.com/OpenSID/OpenSID/issues/4404) Kaitkan indikator/pertanyaan analisis dengan data saran penduduk dan keluarga.
10. [#4352](https://github.com/OpenSID/OpenSID/issues/4352) Sediakan kolom input ID BDT di menu Tambah Rumah Tangga Baru.
11. Ubah No. KK Sementara dari 0 menjadi 16 digit diawali 0, dengan format 0[kode-desa-10-digit][nomor-urut-5-digit]
12. Sediakan bisa pecah seluruh anggota keluarga status mati/hilang/pindah dan masukkan ke keluarga baru.

#### Perbaikan BUG
1. [#4450](https://github.com/OpenSID/OpenSID/issues/4450) Perbaiki bisa unduh salinan kartu keluarga.
2. [#4451](https://github.com/OpenSID/OpenSID/issues/4451) Daftar Pembangunan sekarang menampilkan semua pembangunan.
3. Tambahkan penjelasan dan validasi pengisian waktu di form Pembangunan.
4. [#4455](https://github.com/OpenSID/OpenSID/issues/4455) Data keluarga dengan KK yang mati/pindah/hilang sekarang tidak dapat diubah.
5. [#4458](https://github.com/OpenSID/OpenSID/issues/4458) Perbaiki tombol simpan tidak berfungsi pada input menu Buku Tanah di Desa.
6. [#4459](https://github.com/OpenSID/OpenSID/issues/4459) Perbaiki error 500 ketika melakukan pengosongan Basisdata.
7. Sekarang pilihan 'Bawa bukti fisik ke Kantor Desa' untuk syarat dokumen di layanan surat anjungan kembali tersedia.
8. [#4456](https://github.com/OpenSID/OpenSID/issues/4456) Perbaiki menampilkan penerima bantuan dari statistik program bantuan.
9. [#4461](https://github.com/OpenSID/OpenSID/issues/4461) Izinkan data penduduk sama di modul buku tanah di desa.
10. [#4467](https://github.com/OpenSID/OpenSID/issues/4467) Perbaiki tidak bisa simpan data produk dengan tipe potongan persen (%).
11. [#4462](https://github.com/OpenSID/OpenSID/issues/4462) Perbaiki urut permohonan surat.
12. [#4471](https://github.com/OpenSID/OpenSID/issues/4471) Perbaiki buka halaman verifikasi surat.
13. Perbaiki validasi input warna di Identitas Desa Peta Wilayah
14. [#4484](https://github.com/OpenSID/OpenSID/issues/4484) Perbaiki impor data penduduk yg data keluarga tdk tampil.
15. [#4485](https://github.com/OpenSID/OpenSID/issues/4485) Batasi input data Nomor Rumah Tangga maksimal 30 karakter.
16. [#4492](https://github.com/OpenSID/OpenSID/issues/4492) Perbaiki gagal akses modul Inventaris dan Kekayaan Desa jika data masih kosong/tidak ada.
17. [#4483](https://github.com/OpenSID/OpenSID/issues/4483) Perbaiki gagal menampilkan file/gambar dengan nama yang berkarakter kshsus (misalnya persen (%)).
18. [#4494](https://github.com/OpenSID/OpenSID/issues/4494) Perbaiki ubah menu untuk kelompok yang salah.

#### Perubahan Teknis
1. Pindahkan tampilan lapak ke masing-masing tema.
2. Pindahkan Info System ke controller tersendiri.
3. Pindahkan folder cache ke desa > cache.
4. Gunakan devtool debugbar untuk development.
5. Sederhanakan paging pada tema klasik.

### Rilis Umum v22.07 = 21.12-premium
#### [21.12-premium]

Di rilis ini, versi 21.12-premium, menyediakan Buku Kader Pemberdayaan Masyarakat di Buku Administrasi Pembangunan. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @andifahruddinakas dan @agungsugiarto yang terus berkontribusi. Terima kasih pula pada @FaisyalRachman dan @FirlianiF yang baru mulai berkontribusi.

#### Penambahan Fitur
1. [#4435](https://github.com/OpenSID/OpenSID/issues/4181) Tambahkan Buku Kader Pemberdayaan Masyarakat di Buku Administrasi Pembangunan.
2. [#4470](https://github.com/OpenSID/OpenSID/issues/4470) Menambahkan informasi penandatangan di halaman verifikasi surat.
3. [#4527](https://github.com/OpenSID/OpenSID/issues/4527) Gunakan slug untuk detail pembangunan dan tambahkan tombol share.
4. [#4495](https://github.com/OpenSID/OpenSID/issues/4495) Sesuaikan input data pembangunan.
5. [#4486](https://github.com/OpenSID/OpenSID/issues/4486) Penyesuaian impor data penduduk berupa huruf untuk pendidikan_sedang, cacat, dll.
6. [#4405](https://github.com/OpenSID/OpenSID/issues/4405) Kaitkan indikator/pertanyaan analisis dengan perhitungan berdasarkan data kependudukan.
7. [#4541](https://github.com/OpenSID/OpenSID/issues/4541) Perketat penghapusan keluarga. Sekarang hanya keluarga kosong yang dapat dihapus.
8. [#3811](https://github.com/OpenSID/OpenSID/issues/3811) Tampilkan pilihan link galeri pada saat membuat menu statis.
9. [#4351](https://github.com/OpenSID/OpenSID/issues/4351) Buat slug untuk data suplemen.
10. [#4369](https://github.com/OpenSID/OpenSID/issues/4369) Sesuaikan format impor dan ekspor penduduk untuk data suku.
11. [#4544](https://github.com/OpenSID/OpenSID/issues/4544) Buat slug untuk data kelompok.


#### Perbaikan BUG
1. [#4510](https://github.com/OpenSID/OpenSID/issues/4510) Perbaiki cetak dokumen kesepakatan kerjasama desa.
2. [#4466](https://github.com/OpenSID/OpenSID/issues/4466) Perbaiki pencarian produk beserta halaman pada web lapak.
3. [#4435](https://github.com/OpenSID/OpenSID/issues/4435) Perbaiki daftar permohonan surat.
4. [#4531](https://github.com/OpenSID/OpenSID/issues/4531) Perbaiki tampilkan daftar rumah tangga sesuai statistik RTM.
5. Perbaiki statistik kependudukan berbasis rentang umur, yaitu Umur (Rentang), Umur (Kategori) dan Akta Kelahiran.
6. Perbaiki statistik kependudukan hubungan keluarga, untuk menangani kasus data yang belum diisi.
7. [#4530](https://github.com/OpenSID/OpenSID/issues/4530) Ubah data Akseptor KB yang tidak valid supaya statistik Akseptor KB tampil benar.
8. [#4530](https://github.com/OpenSID/OpenSID/issues/4532) Perbaiki link detail pembangunan pada halaman peta.
9. [#4502](https://github.com/OpenSID/OpenSID/issues/4502) Perbaiki status hubungan dalam keluarga untuk famili menjadi famili lain.
10. [#4514](https://github.com/OpenSID/OpenSID/issues/4514) Perbaiki dan sederhanakan tombol kemabli pada modul analisis.
11. [#4513](https://github.com/OpenSID/OpenSID/issues/4513) Jangan tampilkan aksi pecah kk untuk keluarga tidak aktif dengan anggota keluarga 0.
12. [#4498](https://github.com/OpenSID/OpenSID/issues/4498) Hapus data analisis_parameter dengan responden 0 untuk tipe pertanyaan 3 dan 4.
13. [#4499](https://github.com/OpenSID/OpenSID/issues/4499) Perbaiki lampiran surat_ket_kelahiran (F-21.01).
14. Perbaiki format waktu (jam) pesan yang dikirimkan lewat telegram.
15. Perbaiki tampilan kelengkapan dokumen di layanan mandiri.
16. [#4538](https://github.com/OpenSID/OpenSID/issues/4538) Perbaiki error impor program bantuan untuk kasus template menggunakan format date untuk tanggal.
17. [#4535](https://github.com/OpenSID/OpenSID/issues/4535) Perbaiki NIK dan No KK Sementara pada Surat Permohonan Kartu Keluarga Baru.
18. Sekarang pembuatan keluarga baru dari penduduk masuk tercatat secara benar di laporan bulanan.


#### Perubahan Teknis
1. Tambahkan define DESAPATH pada filemanager.
2. Pindahkan config pantau ke sistem.
3. Sembunyikan token_opensid pada pengaturan.
4. Jangan kirim data ke pantau jika versi demo / development.
5. Sediakan pengaturan config untuk mempermudah proses rilis.
6. Perbaiki template dokumen kerjasama.
7. Perbaiki mengurut view yang bergantungan di backup database.
8. Sesuaikan impor data untuk mode demo.
9. Kelompokkan bagian layanan mandiri agar mudah diubah.
10. Sederhanakan kondisi menyisipkan gambar pada surat.
11. Gunakan composer untuk mengelola package library.
12. Implementasi Coding Style Standard (php-cs-fixer) meggunakan syle Codeigniter 4.
13. Hapus laporan bulanan lama yang tidak digunakan.
14. Penyerdahanaan proses migrasi.
15. Pindahkan migrasi opensid-api ke opensid.
16. Load model ketika dibutuhkan saja untuk mempercepat.
17. Hapus duplikasi assets print preview.
18. Seragamkan gambar pengguna, supaya lebih jelas.

### Rilis Umum v22.08 = 22.01-premium
#### [22.01-premium]

Di rilis ini, versi 22.01-premium menyediakan Layanan lapor/keluhan/pengaduan bagi warga/umum. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @andifahruddinakas, @agungsugiarto, @FirlianiF, @scqolbu24, @FaisyalRachman dan @apidong yang terus berkontribusi. Terima kasih pula pada @totoprayogo1916 dan @raamaj yang baru mulai berkontribusi.

#### Penambahan Fitur

1. [#4556](https://github.com/OpenSID/OpenSID/issues/4556) Tambahkan akun telegram ke data penduduk.
2. [#4518](https://github.com/OpenSID/OpenSID/issues/4518) Tambahkan lampiran surat keterangan pindah datang penduduk F-1.27, F-1.31, F-1.39.
3. [#4226](https://github.com/OpenSID/OpenSID/issues/4226) Perbaharui versi terbaru blanko pindah datang F.1.03.
4. [#4553](https://github.com/OpenSID/OpenSID/issues/4553) Tampilkan lapak di layanan mandiri/anjungan.
5. [#4506](https://github.com/OpenSID/OpenSID/issues/4506) Tambah tampilan slide gambar/video di anjungan pada saat tidak digunakan.
6. [#3947](https://github.com/OpenSID/OpenSID/issues/3947) Saat masuk layanan mandiri diarahkan ke halaman buat surat (standar) atau ke halaman daftar pesan masuk jika terdapat pesan masuk yg belum dibaca.
7. [#4507](https://github.com/OpenSID/OpenSID/issues/4507) Bisa atur jenis garis dan ketebalan tipe garis di pengaturan peta.
8. [#4558](https://github.com/OpenSID/OpenSID/issues/4558) Verifikasi akun Telegram di layanan mandiri.
9. [#4561](https://github.com/OpenSID/OpenSID/issues/4561) Notifikasi Sesuaikan pemberitahuan adanya rilis baru.
10. [#3876](https://github.com/OpenSID/OpenSID/issues/3876) Tambahkan "pintasan" pengaturan / informasi untuk surat layanan mandiri dan syarat surat.
11. [#4584](https://github.com/OpenSID/OpenSID/issues/4584) Laporkan jika exec tidak tersedia pada waktu mencetak PDF.
12. [#3663](https://github.com/OpenSID/OpenSID/issues/3663) Penambahan Fitur kirim PIN baru melalui telegram ke warga.
13. [#4411](https://github.com/OpenSID/OpenSID/issues/4411) Tambah aksi lihat dokumen pada Buku Administrasi Umum (Peraturan Desa, Keputusan Kepala Desa, Surat Masuk).
14. [#4622](https://github.com/OpenSID/OpenSID/issues/4622) Tidak boleh hapus data penduduk kalau sudah menggantikan data contoh awal atau data penduduk sudah dinyatakan lengkap.
15. [#512](https://github.com/OpenSID/OpenSID/issues/512) Layanan lapor/keluhan/pengaduan bagi warga/umum.
16. [#4180](https://github.com/OpenSID/OpenSID/issues/4180) Buku inventaris hasil-hasil pembangunan di Buku Administrasi Pembangunan.
17. [#4610](https://github.com/OpenSID/OpenSID/issues/4610) Pendataan warga penerima vaksin.
18. [#4497](https://github.com/OpenSID/OpenSID/issues/4497) Surat keterangan nikah & form F2.12 untuk warga bukan muslim.
19. [#4557](https://github.com/OpenSID/OpenSID/issues/4557) Lupa/reset PIN dengan telegram.

#### Perbaikan BUG

1. [#4560](https://github.com/OpenSID/OpenSID/issues/4560) Perbaiki migrasi untuk nik dan no_kk sementara kadang gagal untuk kasus tertentu.
2. [#463](https://github.com/OpenSID/premium/issues/463) Perbaiki devtoolbar agar tidak menggangu proses compress saat cetak surat.
3. [#4565](https://github.com/OpenSID/OpenSID/issues/4565) Perbaiki foto pembangunan terlihat besar.
4. [#4567](https://github.com/OpenSID/OpenSID/issues/4567) Perbaiki migrasi slug pembangunan tidak berjalan keseluruhan.
5. [#4566](https://github.com/OpenSID/OpenSID/issues/4566) Perbaiki login ektp dan persuratan di layanan mandiri.
6. [#4554](https://github.com/OpenSID/OpenSID/issues/4554) Sesuaikan view verifikasi surat berdasarkan tema yang digunakan.
7. [#4568](https://github.com/OpenSID/OpenSID/issues/4568) Perbaiki gagal saat mengakses modul rekapitulasi jumlah penduduk.
8. [#4549](https://github.com/OpenSID/OpenSID/issues/4549) Perbaiki gagal di penduduk penerima bantuan, tidak kompatibel.
9. [#4570](https://github.com/OpenSID/OpenSID/issues/4570) Perbaiki gagal tambah / ubah kader dengan menggunakan .htaccess.
10. [#4378](https://github.com/OpenSID/OpenSID/issues/4378) Penyesuaian daftar surat ubahan desa secara otomatis.
11. [#4392](https://github.com/OpenSID/OpenSID/issues/4392) Perbaiki status perkwinan modul penduduk dan keluarga.
12. [#4564](https://github.com/OpenSID/OpenSID/issues/4564) Perbaiki pengaturan peta yang tidak dapat menyimpan warna.
13. [#4585](https://github.com/OpenSID/OpenSID/issues/4585) Perbaiki tampilkan notifikasi gagal, jika widget gagal disimpan beserta penyebabnya.
14. [#4598](https://github.com/OpenSID/OpenSID/issues/4598) Perbaiki gagal impor SIAK.
15. [#4542](https://github.com/OpenSID/OpenSID/issues/4542) Perbaiki cetak surat kelahiran.
16. [#4576](https://github.com/OpenSID/OpenSID/issues/4576) Perbaiki grup pengguna.
17. [#2767](https://github.com/OpenSID/OpenSID/issues/2767) Perbaiki menu sidebar,collapse ketika kita pilih menu.
18. [#4596](https://github.com/OpenSID/OpenSID/issues/4596) Perbaiki suplemen tidak dapat impor data suplemen sasaran keluarga
19. [#4595](https://github.com/OpenSID/OpenSID/issues/4595) Perbaiki ubah panjang value pada kolom tag_id_card.
20. [#4593](https://github.com/OpenSID/OpenSID/issues/4593) Perbaiki gagal saat menyimpan peta, dengan data yg tidak lengkap.
21. [#4574](https://github.com/OpenSID/OpenSID/issues/4574) Tampilkan data artikel sesuai dengan pengaturan Grup dan Pengguna.
22. [#4600](https://github.com/OpenSID/OpenSID/issues/4600) Perbaiki import data penduduk berulang.
23. [#4602](https://github.com/OpenSID/OpenSID/issues/4602) Tampilkan status desa terdaftar pada layanan pelanggan.
24. [#4611](https://github.com/OpenSID/OpenSID/issues/4611) Perbaiki nilai satuan laporan hasil analisis.
25. [#4623](https://github.com/OpenSID/OpenSID/issues/4623) Perbaiki jumlah data suplemen yang tampil di halaman web tidak sesuai.

#### Perubahan Teknis

1. [#4583](https://github.com/OpenSID/OpenSID/issues/4583) Perbaiki .htaccess untuk file .zip dan .rar / Backup folder desa lewat hosting.
2. [#4588](https://github.com/OpenSID/OpenSID/issues/4588) Loloskan pemeriksaan token di setting demo.
3. Pindahkan style css kedalam HEAD di login Admin.
4. Pisahkan Konfigurasi DevToolBar.
5. [#4571](https://github.com/OpenSID/OpenSID/issues/4571) Pulihkan website demo menggunakan penjadwalan (mis. Cron Job, Cron Tab, atau lainnya).