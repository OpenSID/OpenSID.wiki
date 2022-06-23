##  Rilis Umum = (Rilis Premium - 6 Bulan)

Rilis Premium akan digabung ke Rilis Umum dengan jeda enam bulan setelah lunas. Yaitu Rilis Umum persis sama dengan Rilis Premium, hanya versi 6 bulan sebelumnya. 

Jadi kalau ingin memanfaatkan fitur baru lebih dulu, sebaiknya berlangganan Premium. Kalau sabar menunggu enam bulan, cukup gunakan Rilis Umum.

Tapi kalau ingin ikut membantu mengembangkan OpenSID, sebagai desa yg komit pada pemanfaatan SID, maka perlu berlangganan Premium. Dengan berlangganan Premium, desa anda akan membantu menjamin OpenSID terus dikembangkan. Informasi berlangganan Fitur Premium ada di https://opendesa.id/mengonlinekan-opensid/.

Sebagai informasi bagi pengguna, berikut ini didaftarkan fitur Rilis Premium yang akan digabung ke Rilis Umum yang akan datang. Perhatikan penomoran versi menggunakan format `dua-digit-tahun.dua-digit-bulan`. Jadi v21.07 adalah versi yg dirilis pada tanggal 1 Juli 2021.

## Rilis Selanjutnya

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


### Rilis Umum v22.09 = 22.02-premium
#### [22.02-premium]

Di rilis ini, versi 22.02-premium menyediakan fitur Pendaftaran pada Layanan Mandiri. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada pegiat yang terus berkontribusi. Terima kasih pula pada @Irvan1609 dan @nurudin-fst yang baru mulai berkontribusi.

#### Penambahan Fitur

1. [#1759](https://github.com/OpenSID/OpenSID/issues/1759) Laporan statistik kehamilan.
2. [#4635](https://github.com/OpenSID/OpenSID/issues/4635) Permintaan Penyediaan Tombol Hapus Dan Tanda Conteng Pilihan Hapus Data Pada Fitur Suplemen.
3. [#1760](https://github.com/OpenSID/OpenSID/issues/1760) Pendaftaran layanan mandiri.
4. [#4521](https://github.com/OpenSID/OpenSID/issues/4521) Penulisan kalimat NIP/NIPD pada tangan tangan surat secara dinamis.
5. [#4353](https://github.com/OpenSID/OpenSID/issues/4353) Tambah fitur tag ktp di format impor data penduduk excel.
6. [#4350](https://github.com/OpenSID/OpenSID/issues/4350) Pencarian spesifik pada data penduduk.
7. [#4612](https://github.com/OpenSID/OpenSID/issues/4612) Tambah fitur verifikasi akun email.
8. [#4430](https://github.com/OpenSID/OpenSID/issues/4430) Penambahan Fitur Import Asuransi Kesehatan pada file FormatImporExcel.
9. [#4665](https://github.com/OpenSID/OpenSID/issues/4665) Sediakan Filter Bantuan aktif dan tidak aktif Pada Statistik Bantuan Keluarga.
10. [#4606](https://github.com/OpenSID/OpenSID/issues/4606) Tambah saring data rincian suplemen.
11. [#4710](https://github.com/OpenSID/OpenSID/issues/4710) Notifikasi kirim pin baru melalui email.
12. [#4670](https://github.com/OpenSID/OpenSID/issues/4670) Reset password untuk pengguna administrator.
13. [#4669](https://github.com/OpenSID/OpenSID/issues/4669) Verifikasi akun email untuk pengguna administrator.
14. [#4711](https://github.com/OpenSID/OpenSID/issues/4711) Kirim verifikasi melalui email pada pendaftaran layanan mandiri.
15. [#4637](https://github.com/OpenSID/OpenSID/issues/4637) Modul bumindes arsip desa.

#### Perbaikan BUG

1. [#4642](https://github.com/OpenSID/OpenSID/issues/4642) Perbaikan ketika edit data penduduk terjadi error.
2. [#4663](https://github.com/OpenSID/OpenSID/issues/4663) Perbaikan ketika edit data penduduk terjadi error telegram.
3. [#4673](https://github.com/OpenSID/OpenSID/issues/4673) Perbaikan sesi grup hanya beberapa menu yang tampil.
4. [#4645](https://github.com/OpenSID/OpenSID/issues/4645) Menampilkan Pembangunan tahun terbaru pada bagian atas.
5. [#4668](https://github.com/OpenSID/OpenSID/issues/4668) Perbaikan pada saat verifikasi telegram dengan akun yang sama (Duplicate entry).
6. [#4674](https://github.com/OpenSID/OpenSID/issues/4674) Perbaikan jangan tampilkan pesan NIK jika tidak ditemukan.
7. [#4641](https://github.com/OpenSID/OpenSID/issues/4641) Perbaikan modul vaksinasi.
8. [#4636](https://github.com/OpenSID/OpenSID/issues/4636) Perbaikan data tidak muncul di hasil unduhan surat keterangan nikah untuk warga non muslim (PDF & RTF).
9. [#4676](https://github.com/OpenSID/OpenSID/issues/4676) Perbaikan penduduk mati masih muncul pada data rumah tangga.
10. [#4690](https://github.com/OpenSID/OpenSID/issues/4690) Perbaikan izinkan penggunaan huruf dalam klasifikasi surat.
11. [#4700](https://github.com/OpenSID/OpenSID/issues/4700) Perbaikan pencarian dan pengurutan di modul buku kader tidak berjalan.
12. [#4675](https://github.com/OpenSID/OpenSID/issues/4675) Perbaikan list pamong tidak muncul saat cetak laporan hasil klasifikasi analisis.
13. [#4631](https://github.com/OpenSID/OpenSID/issues/4631) Perbaikan impor siskuedes kolom tidak ditemukan.
14. [#4704](https://github.com/OpenSID/OpenSID/issues/4704) Perbaikan error impor struktur database awal.
15. [#4646](https://github.com/OpenSID/OpenSID/issues/4646) Perbaikan duplikat pendataan tidak berfungsi.
16. [#4664](https://github.com/OpenSID/OpenSID/issues/4664) Perbaikan wajib identitas menyesuaikan umur dan status perkawinan.
17. [#4702](https://github.com/OpenSID/OpenSID/issues/4702) Perbaikan dan sediakan pengaturan suara video login mandiri.
18. [#4714](https://github.com/OpenSID/OpenSID/issues/4714) Perbaikan tidak bisa menghapus artikel.
19. [#4731](https://github.com/OpenSID/OpenSID/issues/4731) Perbaikan Latar Website pada tema tidak berganti.
20. [#4745](https://github.com/OpenSID/OpenSID/issues/4745) Perbaikan Salah penyebutan "Dusun" pada laporan rekap vaksin.
21. [#4746](https://github.com/OpenSID/OpenSID/issues/4746) Perbaikan Nomor dan Tanggal Akta Nikah aktif ketika status perkawinan belum kawin.
22. [#4744](https://github.com/OpenSID/OpenSID/issues/4744) Perbaikan Sesuaikan Sebutan Desa pada Notifikasi Layanan Mandiri.
23. [#4764](https://github.com/OpenSID/OpenSID/issues/4764) Perbaikan Paginasi pada menu Buku Rekapitulasi Jumlah Penduduk tidak bekerja normal.
24. [#4760](https://github.com/OpenSID/OpenSID/issues/4760) Perbaikan Link/Url "Home" pada breadcrumb salah.
25. [#4768](https://github.com/OpenSID/OpenSID/issues/4768) Perbaikan Nama desa tidak tampil dalam hasil cetak/unduh di bagian tanda tangan Wilayah Administratif.
26. [#4718](https://github.com/OpenSID/OpenSID/issues/4718) Perbaikan paginasi artikel kategori artikel.
27. [#4769](https://github.com/OpenSID/OpenSID/issues/4769) Perbaikan validasi form dan modal input agar tidak duplikasi.
28. [#4629](https://github.com/OpenSID/OpenSID/issues/4629) Perbaikan link sembarang bisa diinputkan di sosmed.
29. [#4725](https://github.com/OpenSID/OpenSID/issues/4725) Perbaikan form f1.08 (pindah pergi) surat keterangan pindah penduduk.
30. [#4765](https://github.com/OpenSID/OpenSID/issues/4765) Perbaikan pendidikan di buku kader pemberdayaan tidak sesuai dengan pendidikan di data penduduk.
31. [#4748](https://github.com/OpenSID/OpenSID/issues/4748) Perbaikan gagal simpan penduduk baru untuk usia 17+.
32. [#4735](https://github.com/OpenSID/OpenSID/issues/4735) Perbaikan rincian anggaran pembangunan melebihi total anggaran.
33. [#4771](https://github.com/OpenSID/OpenSID/issues/4771) Perbaikan paginasi halaman website pembangunan terjadi error/kosong apabila list view yang ditampilkan lebih dari 10 item.
34. [#4759](https://github.com/OpenSID/OpenSID/issues/4759) Perbaikan kolom "ditandatangani oleh" dalam hasil cetak dan unduh arsip surat kosong.
35. [#4751](https://github.com/OpenSID/OpenSID/issues/4751) Perbaikan lampiran F.2.01 memunculkan camat.
36. [#4723](https://github.com/OpenSID/OpenSID/issues/4723) Perbaikan kode warna bermasalah.
37. [#4754](https://github.com/OpenSID/OpenSID/issues/4754) Perbaikan tidak bisa menggunakan login ektp.
38. [#4772](https://github.com/OpenSID/OpenSID/issues/4772) Perbaikan status kepala rumah tangga jika sudah meninggal.
39. [#4775](https://github.com/OpenSID/OpenSID/issues/4775) Perbaikan pengelompokan rumah tangga tersimpan record data kosong yang ikut dihitung sebagai rekap jumlah data rumah tangga.
40. [#4774](https://github.com/OpenSID/OpenSID/issues/4774) Perbaikan nilai kosong pada saat kosongkan database (impor analisis).
41. [#4783](https://github.com/OpenSID/OpenSID/issues/4783) Perbaikan field nama tidak tampil ketika edit di modul lembaga dan kelompok.
42. [#4786](https://github.com/OpenSID/OpenSID/issues/4786) Perbaikan dapat memasukkan data ganda melalui impor data suplemen.
43. [#4782](https://github.com/OpenSID/OpenSID/issues/4782) Perbaikan hapus duplikasi kabupaten, kecamatan, desa pada cetak wilayah administratif.
44. [#4780](https://github.com/OpenSID/OpenSID/issues/4780) Perbaikan nama desa tidak tampil pada cetak laporan vaksin.
45. [#4796](https://github.com/OpenSID/OpenSID/issues/4796) Perbaikan tambah produk pada modul lapak.
46. [#4794](https://github.com/OpenSID/OpenSID/issues/4794) Perbaikan hak akses modul pembangunan.
47. [#4778](https://github.com/OpenSID/OpenSID/issues/4778) Perbaikan import rumah tangga selalu tertimpa.
48. [#4781](https://github.com/OpenSID/OpenSID/issues/4781) Perbaikan penyesuaian tempat tanda tangan sesuai dengan pilihan pada pengaturan aplikasi print buku inventaris dan kekayaan desa.
49. [#4779](https://github.com/OpenSID/OpenSID/issues/4779) Perbaikan uji coba lapak desa setelah input data produk terjadi error 500.
50. [#4776](https://github.com/OpenSID/OpenSID/issues/4776) Perbaikan layanan mandiri belum dapat mengirim pengajuan permohonan surat.
51. [#4801](https://github.com/OpenSID/OpenSID/issues/4801) Perbaikan salah penyebutan tanggal pada form mutasi inventaris.
52. [#4804](https://github.com/OpenSID/OpenSID/issues/4804) Hapus nama kecamatan yang ikut tampil dalam tempat dan tanggal laporan inventaris.
53. [#4797](https://github.com/OpenSID/OpenSID/issues/4797) Perbaikan validasi lat/lng pada peta lokasi.

#### Perubahan Teknis

1. [#4661](https://github.com/OpenSID/OpenSID/issues/4661) Perbaikan jQuery di panggil 2 kali.
2. [#4639](https://github.com/OpenSID/OpenSID/pull/4639) Penambahan single quote ( ' ) pada opsi order_by.
3. Hapus folder/file logs setiap kali menjalankan job.
4. Perbaikan link assets menggunakan helper asset().
5. Tambahkan browser Edge yang berbasis Chromium.
6. Jangan kirim notifikasi jika token bot telegram kosong.
7. Penulisan hallo menjadi halo.
8. Hapus use statement telegram dan email.
9. Tambahkan unique pada kolom, username dan email tabel user.
10. Perbaikan migrasi berulang dengan kondisi jika kosongkan database.
11. Kosongkan database beserta data folder desa.
12. Tambahkan hak akses group operator setiap kali tambah modul baru.
13. Perbaikan saat menampilkan group pengguna.
14. Catat dan laporkan penggunaan token premium di domain tidak terdaftar.

### Rilis Umum v22.10 = 22.03-premium
Di rilis ini, versi 22.03-premium menyediakan tema esensi sebagai pengganti tema klasik. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @Irvan1609 dan @totoprayogo1916 yang terus berkontribusi.

#### Penambahan Fitur

1. [#4803](https://github.com/OpenSID/OpenSID/issues/4803) Default no telpon pengguna saat buat surat di layanan mandiri.
2. [#4767](https://github.com/OpenSID/OpenSID/issues/4767) Hanya tampilkan daftar Perangkat Desa yang aktif saat pilih Kepala Desa di Identitas Desa.
3. [#4730](https://github.com/OpenSID/OpenSID/issues/4730) Urutan nama dusun belum ter-Urut tampil pada menu cetak/rekap laporan fitur pendataan vaksin.
4. [#4800](https://github.com/OpenSID/OpenSID/issues/4800) Penambahan autocomplete pada pencarian daftar penerima vaksin.
5. [#4589](https://github.com/OpenSID/OpenSID/issues/4589) Pencarian berdasarkan tagIdCard pada suplemen dan program bantuan.
6. [#4814](https://github.com/OpenSID/OpenSID/issues/4814) Informasi halaman home untuk jumlah data kelompok hanya untuk yang ketua nya masih hidup.
7. [#4726](https://github.com/OpenSID/OpenSID/issues/4726) Penambahan jenis file unggah dokumen (jpeg, png dan pdf) pada pendataan vaksin dan perbaiki tampilan lihat dokumen.
8. [#4831](https://github.com/OpenSID/OpenSID/issues/4831) Mengganti tema klasik dengan tema esensi.
9. [#4816](https://github.com/OpenSID/OpenSID/issues/4816) Penambahan penyaringan status pada modul kelompok/lembaga.
10. [#4784](https://github.com/OpenSID/OpenSID/issues/4784) Penambahan halaman pada modul kelompok/lembaga > anggota.
11. [#4608](https://github.com/OpenSID/OpenSID/issues/4608) Unggah dokumen kependudukan menggunakan kamera.
12. [#1032](https://github.com/OpenSID/OpenSID/issues/1032) Penambahan informasi jumlah dan rincian data ganda saat melakukan impor data penduduk.
13. [#4750](https://github.com/OpenSID/OpenSID/issues/4750) Pilihan tahun di statistik bantuan.
14. [#4707](https://github.com/OpenSID/OpenSID/issues/4707) Penambahan captcha untuk form pengaduan.
15. [#4706](https://github.com/OpenSID/OpenSID/issues/4706) Penambahan notifikasi telegram setiap ada pengaduan.
16. [#2859](https://github.com/OpenSID/OpenSID/issues/2859) Penambahan kelengkapan data kematian saat ubah status dasar menjadi mati.
17. [#4644](https://github.com/OpenSID/OpenSID/issues/4644) Penambahan halaman publikasi data warga yang sudah divaksin.
18. [#4924](https://github.com/OpenSID/OpenSID/issues/4924) Pindahkan impor data rumah tangga ke modul Rumah Tangga.
19. [#4806](https://github.com/OpenSID/OpenSID/issues/4806) Penambahan lupa/reset pin kirim melalui email.
20. [#4643](https://github.com/OpenSID/OpenSID/issues/4643) Penambahan import data penerima vaksin.

#### Perbaikan BUG

1. [#4825](https://github.com/OpenSID/OpenSID/issues/4825) Perbaiki info media sosial tidak muncul di halaman utama.
2. [#4793](https://github.com/OpenSID/OpenSID/issues/4793) Perbaiki input data pembangunan alokasi anggaran 10 digit atau ada sebab lain.
3. [#4824](https://github.com/OpenSID/OpenSID/issues/4824) Perbaiki duplikat email ketika migrasi database.
4. [#4826](https://github.com/OpenSID/OpenSID/issues/4826) Perbaiki kolom asuransi dan no asuransi tidak terdowload di unduh export database xlsx dan import database.
5. [#4846](https://github.com/OpenSID/OpenSID/issues/4846) Perbaiki data pengguna dan penduduk.
6. [#4832](https://github.com/OpenSID/OpenSID/issues/4832) Perbaiki tambah grup pengguna baru.
7. [#4817](https://github.com/OpenSID/OpenSID/issues/4817) Perbaiki tidak dapat menyimpan data form master analisis.
8. [#4845](https://github.com/OpenSID/OpenSID/issues/4845) Perbaiki error ketika menambah anggota yang sudah terdaftar pada anggota kelompok.
9. [#4842](https://github.com/OpenSID/OpenSID/issues/4842) Perbaiki sukses input tanggal lahir mendatang.
10. [#4836](https://github.com/OpenSID/OpenSID/issues/4836) Perbaiki status perkawinan kawin tercatat semua.
11. [#4863](https://github.com/OpenSID/OpenSID/issues/4863) Perbaiki migrasi dari v20.12 umum ke v22.02-premium-beta01.
12. [#4799](https://github.com/OpenSID/OpenSID/issues/4799) Perbaiki agar tidak bisa ubah status hubungan dalam keluarga menjadi kepala keluarga jika kepala keluarga sudah meninggal.
13. [#4844](https://github.com/OpenSID/OpenSID/issues/4844) Perbaiki fields keterangan, nilai dan nilai pak pada database siskeudes.
14. [#4821](https://github.com/OpenSID/OpenSID/issues/4821) Perbaiki data penduduk/kepala keluarga yang berubah status dasar masih muncul di program bantuan.
15. [#4841](https://github.com/OpenSID/OpenSID/issues/4841) Perbaiki impor peta area persil dari KML/GPX dan buat area persil error 500.
16. [#4848](https://github.com/OpenSID/OpenSID/issues/4848) Perbaiki penambahan persil pada batasan digit nomor urut bidang.
17. [#4850](https://github.com/OpenSID/OpenSID/issues/4850) Perbaiki nama dan jenis kelamin pada surat keterangan lahir.
18. [#4828](https://github.com/OpenSID/OpenSID/issues/4828) Perbaiki layanan mandiri belum dapat masuk dengan e-ktp dan agak kesulitan pengoperasian di android.
19. [#4837](https://github.com/OpenSID/OpenSID/issues/4837) Perbaiki status kehamilan.
20. [#4869](https://github.com/OpenSID/OpenSID/issues/4869) Perbaiki upload dokumen laporan penduduk error.
21. [#4865](https://github.com/OpenSID/OpenSID/issues/4865) Perbaiki error migrasi (ref_penduduk_hamil).
22. [#4870](https://github.com/OpenSID/OpenSID/issues/4870) Perbaiki error notifikasi login layanan mandiri, ketika pengguna belum aktif melakukan login di layanan mandiri.
23. [#4820](https://github.com/OpenSID/OpenSID/issues/4820) Perbaiki keluarga/kepala keluarga berubah status dasar pindah seluruh keluarga terdapat dalam laporan Perbaiki hasil klasifikasi analisis keluarga.
24. [#4862](https://github.com/OpenSID/OpenSID/issues/4862) Perbaiki mode production, tidak menampilkan pesan errornya.
25. [#4813](https://github.com/OpenSID/OpenSID/issues/4813) Perbaiki tanggal artikel mengikuti pengaturan aplikasi.
26. [#4882](https://github.com/OpenSID/OpenSID/issues/4882) Perbaiki input tanggal lahir menggunakan datetime picker.
27. [#4887](https://github.com/OpenSID/OpenSID/issues/4887) Perbaiki tidak sembunyikan tabel refrensi tidak ada.
28. [#4873](https://github.com/OpenSID/OpenSID/issues/4873) Perbaiki error isi data bantuan secara manual dan impor.
29. [#4893](https://github.com/OpenSID/OpenSID/issues/4893) Perbaiki total inventaris tanah.
30. [#4898](https://github.com/OpenSID/OpenSID/issues/4898) Sekarang pada statistik program bantuan sasaran Rumah Tangga jumlah total hanya menghitung yg aktif.
31. [#4888](https://github.com/OpenSID/OpenSID/issues/4888) Perbaiki gagal impor data penduduk pada kolom asuransi.
32. [#4892](https://github.com/OpenSID/OpenSID/issues/4892) Perbaiki nomor register berubah dari aturan baku saat edit data inventaris.
33. [#4896](https://github.com/OpenSID/OpenSID/issues/4896) Perbaiki filter laporan vaksin belum berfungsi dengan baik.
34. [#4904](https://github.com/OpenSID/OpenSID/issues/4904) Perbaiki export data penduduk pada kolom asuransi menghasilkan nilai yang salah.
35. [#4905](https://github.com/OpenSID/OpenSID/issues/4905) Perbaiki akses url reset kata sandi error 500.
36. [#4876](https://github.com/OpenSID/OpenSID/issues/4876) Perbaiki peta garis setelah dihapus atau di reset semua menu atau tombol ikut hilang di layar.
37. [#4875](https://github.com/OpenSID/OpenSID/issues/4875) Perbaiki tampilan halaman paging pada website atau filter data suplemen hanya menampilkan 10 data.
38. [#4902](https://github.com/OpenSID/OpenSID/issues/4902) Perbaiki filter kategori pada menu pemetaan tidak bekerja semestinya.
39. [#4920](https://github.com/OpenSID/OpenSID/issues/4920) Perbaiki peta area setelah dihapus atau di reset semua menu atau tombol ikut hilang di layar.
40. [#4886](https://github.com/OpenSID/OpenSID/issues/4886) Perbaiki migrasi supaya tidak menyembunyikan masalah fatal.
41. [#4834](https://github.com/OpenSID/OpenSID/issues/4834) Sediakan pemeriksaan keabsahan data pada waktu update (seperti NIK duplikat, No KK > 16, tgl 9, email duplikat, dsbnya).
42. [#4922](https://github.com/OpenSID/OpenSID/issues/4922) Perbaiki fitur edit dan simpan data lapak desa tidak berfungsi.
43. [#4911](https://github.com/OpenSID/OpenSID/issues/4911) Perbaiki virtual keyboard saat verifikasi email layanan mandiri hanya berupa numerik (angka).
44. [#4927](https://github.com/OpenSID/OpenSID/issues/4927) Perbaiki data tahun yang ditampilkan sesuai dengan data yang akan diubah pada modul ubah data pembangunan.
45. [#4907](https://github.com/OpenSID/OpenSID/issues/4907) Perbaiki username menggunakan tanda baca titik (.) tidak tampil di daftar pengguna.
46. [#4908](https://github.com/OpenSID/OpenSID/issues/4908) Perbaiki tanda baca titik, petik satu, dan koma pada nama pengguna tidak tampil di daftar pengguna.
47. [#4931](https://github.com/OpenSID/OpenSID/issues/4931) Perbaiki jumlah data di layanan mandiri tidak sesuai seharusnya.
48. [#4921](https://github.com/OpenSID/OpenSID/issues/4921) Perbaiki tombol tipe pertanyaan masih berfungsi ketika indikator dihubungkan dengan data keluarga / KK pada modul analisis.
49. [#4935](https://github.com/OpenSID/OpenSID/issues/4935) Perbaiki kesalahan ketika hapus kelompok dan lembaga.
50. [#4915](https://github.com/OpenSID/OpenSID/issues/4915) Perbaiki pilihan jawaban hilang jika dilakukan edit data indikator dan pertanyaan di modul analisis.
51. [#4951](https://github.com/OpenSID/OpenSID/issues/4951) Perbaiki cetak laporan lembaga tidak ada spasi antara sebutan kecamatan dan nama kecamatan.
52. [#4952](https://github.com/OpenSID/OpenSID/issues/4952) Perbaiki tampilan tambah anggota kelompok tidak rapi.
53. [#4953](https://github.com/OpenSID/OpenSID/issues/4953) Perbaiki nama anggota kelompok terdata masih tampil di list penambahan anggota.
54. [#4955](https://github.com/OpenSID/OpenSID/issues/4955) Perbaiki pembangunan status aktif.
55. [#4948](https://github.com/OpenSID/OpenSID/issues/4948) Perbaiki tampilan detail pengaduan di admin tidak bekerja semestinya.
56. [#4930](https://github.com/OpenSID/OpenSID/issues/4930) Perbaiki error info covid.
57. [#4959](https://github.com/OpenSID/OpenSID/issues/4959) Perbaiki menyimpan data penduduk dengan tanggal penerbitan KTP dimasa akan datang.
58. [#4941](https://github.com/OpenSID/OpenSID/issues/4941) Perbaiki input data keuangan setelah di input tekan tombol enter data tidak tersimpan.
59. [#4936](https://github.com/OpenSID/OpenSID/issues/4936) Perbaiki ada penduduk yang sudah meninggal/lainnya tidak tampil dan tambahkan keterangan.
60. [#4965](https://github.com/OpenSID/OpenSID/issues/4965) Perbaiki Favicon tidak berubah setelah perbaharui logo desa.
61. [#4968](https://github.com/OpenSID/OpenSID/issues/4968) Perbaiki validasi isian kolom komentar.
62. [#4969](https://github.com/OpenSID/OpenSID/issues/4969) Perbaiki notifikasi tidak sesuai halaman module.
63. [#4966](https://github.com/OpenSID/OpenSID/issues/4966) Perbaiki filter tahun bumindes_inventaris_kekayaan.
64. [#4973](https://github.com/OpenSID/OpenSID/issues/4973) Perbaiki validasi sosmed whatsApp.
65. [#4957](https://github.com/OpenSID/OpenSID/issues/4957) Perbaiki jumlah bukan penerima pada laporan penerima bantuan keluarga tidak sama dengan jumlah pada kartu keluarga.
66. [#4974](https://github.com/OpenSID/OpenSID/issues/4974) Perbaiki kurang satu kolom pada tabel pendapat.
67. [#4975](https://github.com/OpenSID/OpenSID/issues/4975) Perbaiki keterangan vaksin sesuai filter yang terpilih.
68. [#4970](https://github.com/OpenSID/OpenSID/issues/4970) Perbaiki validasi nik pada lupa pin layanan mandiri.

#### Perubahan Teknis

1. Perbaiki return migrasi, tidak sesuai.
2. Perbaiki migrasi supaya tidak diulang-ulang dan laporkan yang gagal.
3. Hapus duplikasi menu_atas.
4. Perbaiki library paging.
5. Perbaiki penulisan pada view keuangan dan penduduk yang tidak sesuai penulisan.
6. Perbaiki duplikasi pemanggilan web_dokumen_model pada controller first.php.
7. Hapus session per_page yang tidak digunakan pada statistik web.
8. Catat versi aplikasi di layanan.
9. Perbaikan validasi siaga covid19 > pendataan, bumindes > pembangunan > kader pemberdayaan masyarakat, pendaftaran kerjasama, keuangan manual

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