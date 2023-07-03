##  Rilis Umum = (Rilis Premium - 6 Bulan)

Rilis Premium akan digabung ke Rilis Umum dengan jeda enam bulan setelah lunas. Yaitu Rilis Umum persis sama dengan Rilis Premium, hanya versi 6 bulan sebelumnya. 

Jadi kalau ingin memanfaatkan fitur baru lebih dulu, sebaiknya berlangganan Premium. Kalau sabar menunggu enam bulan, cukup gunakan Rilis Umum.

Tapi kalau ingin ikut membantu mengembangkan OpenSID, sebagai desa yg komit pada pemanfaatan SID, maka perlu berlangganan Premium. Dengan berlangganan Premium, desa anda akan membantu menjamin OpenSID terus dikembangkan. Informasi berlangganan Fitur Premium ada di https://opendesa.id/mengonlinekan-opensid/.

Sebagai informasi bagi pengguna, berikut ini didaftarkan fitur Rilis Premium yang akan digabung ke Rilis Umum yang akan datang. Perhatikan penomoran versi menggunakan format `dua-digit-tahun-dua-digit-bulan.0.0`. Jadi v2305.0.0 adalah versi yg dirilis pada tanggal 1 Mei 2023.

## Rilis Selanjutnya

### Rilis Umum v2308.0.0 = 23.01-premium
#### [23.01-premium]

Di rilis ini, versi 23.01-premium ditambahkan fitur buku tamu dan melengkapi lampiran F-2.01, F-1.06 pada surat. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @Irvan1609 yang terus berkontribusi.

#### Penambahan Fitur

1. [#5994](https://github.com/OpenSID/OpenSID/issues/5994) Penambahan pengaturan jenis surat yang dapat dikirim ke opendk pada pengaturan surat.
2. [#6125](https://github.com/OpenSID/OpenSID/issues/6125) Sediakan informasi tag qrcode ketika pengaturan TTE camat diaktifkan.
3. [#5340](https://github.com/OpenSID/OpenSID/issues/5340) Penambahan buku tamu.
4. [#5259](https://github.com/OpenSID/OpenSID/issues/5259) Tambahkan lampiran F-2.01 pada format suket kelahiran.
5. [#4515](https://github.com/OpenSID/OpenSID/issues/4515) Tambahkan lampiran F-1.06 pada format surat keterangan beda identitas.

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
26. [#1834](https://github.com/OpenSID/premium/issues/1834) Perbaikan mengilangkan file yang telah di hapus dari folder desa untuk input lokasi.
27. [#1849](https://github.com/OpenSID/premium/issues/1849) Perbaikan gagal migrasi pada rev04.
28. [#1850](https://github.com/OpenSID/premium/issues/1850) Perbaikan jalankan migrasi Loading terus karena gagal komunikasi dengan api layanan.
29. [#6133](https://github.com/OpenSID/OpenSID/issues/6133) Penyesuaian tampilan redaksi keputusan kades menjadi keputusan kepala desa pada tampilan web produk hukum.
30. [#6134](https://github.com/OpenSID/OpenSID/issues/6134) Penyesuaian asal tanah kas desa di buku tanah kas desa.
31. [#6135](https://github.com/OpenSID/OpenSID/issues/6135) Perbaikan hapus judul buku tanah desa pada saat cetak.
32. [#6148](https://github.com/OpenSID/OpenSID/issues/6148) Perbaikan data pendidikan pada konfirmasi penduduk cetak surat tinymce.
33. [#6137](https://github.com/OpenSID/OpenSID/issues/6137) Perbaikan photo profi hilang di bagan aparatur desa.
34. [#6136](https://github.com/OpenSID/OpenSID/issues/6136) Penyesuaian informasi gagal hapus karena kondisi tertentu pada hapus dusun/rw/rt.
35. [#6152](https://github.com/OpenSID/OpenSID/issues/6152) Perbaikan muncul pesan error kode isian tidak temukan pada log.
36. [#6153](https://github.com/OpenSID/OpenSID/issues/6153) Perbaikan kode isian dan sederhanakan.
37. [#6143](https://github.com/OpenSID/OpenSID/issues/6143) Perbaikan add more pada kode isian surat tinymce berada di tengah.
38. [#6156](https://github.com/OpenSID/OpenSID/issues/6156) Penyesuaian inspect element pada pengaturan aplikasi.
39. [#6158](https://github.com/OpenSID/OpenSID/issues/6158) Penyesuaian favicon halaman kehadiran tidak sesuai.
40. [#5951](https://github.com/OpenSID/OpenSID/issues/5951) Perbaikan pada rekam kehadiran merubah status keluar di jam kerja.
41. [#6142](https://github.com/OpenSID/OpenSID/issues/6142) Perbaikan undefined data penduduk berstatus meninggal.
42. [#6157](https://github.com/OpenSID/OpenSID/issues/6157) Perbaikan arsip surat jabatan penandatanganan berubah sesuai jabatan saat ini.

#### Perubahan Teknis

1. Menambahkan accept file pada inputan file sesuai kebutuhan.
2. Hapus file yang tidak di gunakan.
3. RFM url_upload false.
4. [#1731](https://github.com/OpenSID/premium/issues/1731) Audit Keamanan - timestamp unggah file di form pengaturan garis.
5. [#1732](https://github.com/OpenSID/premium/issues/1732) Audit Keamanan - timestamp unggah file di form pengaturan area.
6. [#1754](https://github.com/OpenSID/premium/issues/1754) Audit Keamanan - timestamp pada upload photo di menu lapak.
7. [#6108](https://github.com/OpenSID/OpenSID/issues/6108) Audit Keamanan - tampilkan keterangan singkat fungsi tombol perbaiki.
8. [#1737](https://github.com/OpenSID/premium/issues/1737) Audit Keamanan - proses restore folder desa .zip terkait keamaan.
9. [#1741](https://github.com/OpenSID/premium/issues/1741) Audit Keamanan - proses impor pada menu suplemen.
10. [#1757](https://github.com/OpenSID/premium/issues/1757) Audit Keamanan - defined file folder app dan tambahkan index.php
11. [#1761](https://github.com/OpenSID/premium/issues/1761) Audit Keamanan - jangan sertakan file dan folder pada rilis.
12. [#1763](https://github.com/OpenSID/premium/issues/1763) Audit Keamanan - htaccess untuk batasi akses file.
13. [#1779](https://github.com/OpenSID/premium/issues/1779) Audit Keamanan - modul Identitas Desa.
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
26. [#1811](https://github.com/OpenSID/premium/issues/1811) Audit keamanan - to_base64 gambar barcode pada peta.
27. [#1774](https://github.com/OpenSID/premium/issues/1774) Audit keamanan - keamanan form pengaduan.
28. [#1766](https://github.com/OpenSID/premium/issues/1766) Audit keamanan - form manajemen pengguna.
29. [#1791](https://github.com/OpenSID/premium/issues/1791) Audit keamanan - to_base64 semua gambar form login & reset password.
30. [#1768](https://github.com/OpenSID/premium/issues/1768) Audit keamanan - to_base64 pada modul pengaturan simbol lokasi.
31. [#1767](https://github.com/OpenSID/premium/issues/1767) Audit keamanan - to_base64 pada modul pengaturan peta > Area.
32. [#1793](https://github.com/OpenSID/premium/issues/1793) Audit keamanan - to_base64 pada stempel dan logo layanan.
33. [#1803](https://github.com/OpenSID/premium/issues/1803) Audit keamanan - form bantuan.

#### Bug yang tidak masuk rilis

1. [#6130](https://github.com/OpenSID/OpenSID/issues/6130) Fitur yang tidak tampil pada arsip layanan surat untuk akses tertentu.
2. [#6139](https://github.com/OpenSID/OpenSID/issues/6139) Salinan template surat rtf error saat cetak setelah melakukan update.
3. [#6141](https://github.com/OpenSID/OpenSID/issues/6141) Gagal upload foto profil jika kosongkan DB openSID umum.
4. [#6159](https://github.com/OpenSID/OpenSID/issues/6159) Pada tampilan mobile beberapa menu tidak dapat di klik karena tertindih dengan class yang lain.

### Rilis Umum v2309.0.0 = 23.02-premium
#### [23.02-premium]

Di rilis ini, versi 23.02-premium Menambahkan lampiran F-2.01 pada format suket kematian. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @ruririzal yang terus berkontribusi.

#### Penambahan Fitur

1. [#6151](https://github.com/OpenSID/OpenSID/issues/6151) Menambahkan lampiran F-2.01 pada format suket kematian.
2. [#6200](https://github.com/OpenSID/OpenSID/issues/6200) Menambahkan fitur lihat password pada pengguna & profil.
3. [#6188](https://github.com/OpenSID/OpenSID/issues/6188) Menambahkan tombol tambah penduduk alternatif setiap tambah penduduk baru.
4. [#6197](https://github.com/OpenSID/OpenSID/issues/6197) Menambahkan select otomatis input status perkawinan ketika pilih status hubungan istri / suami.
5. [#6085](https://github.com/OpenSID/OpenSID/issues/6085) Mengubah QRcode tte menjadi link bawaan dari OpenSID.
6. [#6089](https://github.com/OpenSID/OpenSID/issues/6089) Menambahkan filter tanggal untuk rekapan buku tamu.
7. [#6006](https://github.com/OpenSID/OpenSID/issues/6006) Menambahkan format link media sosial youtube. (Misalnya: @KomunitasOpenSID-OpenDesa)
8. [#37](https://github.com/OpenSID/wiki-mobile/issues/37) Menambahkan nomor ponsel pada identitas desa untuk keperluan aplikasi android.

#### Perbaikan BUG

1. [#6164](https://github.com/OpenSID/OpenSID/issues/6164) Perbaikan modul buku-tamu untuk menutup akses ke url langsung tanpa berlangganan lisensi dan belum terdaftar di anjungan.
2. [#6166](https://github.com/OpenSID/OpenSID/issues/6166) Perbaikan hari tidak sesuai tanggal pada data tamu.
3. [#6165](https://github.com/OpenSID/OpenSID/issues/6165) Perbaikan tidak bisa mengubah logo dan latar belakang identitas desa.
4. [#6130](https://github.com/OpenSID/OpenSID/issues/6130) Perbaikan fitur cetak,bersihkan pada arsip layanan surat.
5. [#6176](https://github.com/OpenSID/OpenSID/issues/6176) Perbaikan surat keterangan untuk nikah (N-1) salah penandatangan mengetahui camat.
6. [#6167](https://github.com/OpenSID/OpenSID/issues/6167) Perbaikan buku tamu jika pertanyaan di perbarui maka pertanyaan yang tersimpan ikut berubah.
7. [#6173](https://github.com/OpenSID/OpenSID/issues/6173) Perbaikan jam simpan data pada fitur buku tamu.
8. [#6171](https://github.com/OpenSID/OpenSID/issues/6171) Perbaikan lampiran f-2.01 data orang tua di surat keterangan lahir tidak muncul.
9. [#6163](https://github.com/OpenSID/OpenSID/issues/6163) Perbaikan menu anjungan otomatis aktif setelah status langganan di perbarui.
10. [#6187](https://github.com/OpenSID/OpenSID/issues/6187) Penyesuaian url api SDGs yang terbaru.
11. [#6174](https://github.com/OpenSID/OpenSID/issues/6174) Perbaikan required surat masuk jika tidak memilih disposisi.
12. [#6186](https://github.com/OpenSID/OpenSID/issues/6186) Perbaikan ubah latar belakang website & login tidak berfungsi, masih muncul gambar bawaan.
13. [#5909](https://github.com/OpenSID/OpenSID/issues/5909) Perbaikan notif untuk kondisi token langganan sudah berakhir.
14. [#6170](https://github.com/OpenSID/OpenSID/issues/6170) Penyesuaian lazy loading pada halaman dengan banyak gambar.
15. [#6202](https://github.com/OpenSID/OpenSID/issues/6202) Penyesuaian notif sedang menyimpan pada saat klik tombol simpan.
16. [#6203](https://github.com/OpenSID/OpenSID/issues/6203) Perbaikan required pada form login admin siteman yang tidak berfungsi.
17. [#6201](https://github.com/OpenSID/OpenSID/issues/6201) Perbaikan urutan inputan terbaru pada data penduduk.
18. [#6190](https://github.com/OpenSID/OpenSID/issues/6190) Perbaikan ukuran font surat tinymce contoh data awal.
19. [#6235](https://github.com/OpenSID/OpenSID/issues/6235) Perbaikan error migrasi kepuasan.
20. [#6198](https://github.com/OpenSID/OpenSID/issues/6198) Perbaikan qr surat nama penandatangan kades surat ikut di perbarui.
21. [#6242](https://github.com/OpenSID/OpenSID/issues/6242) Perbaikan base64 ke base_url khusus latar belakang.
22. [#6234](https://github.com/OpenSID/OpenSID/issues/6234) Perbaikan ejaan OpenDK.
23. [#6204](https://github.com/OpenSID/OpenSID/issues/6204) Perbaikan tampilan perangkat desa dengan nama sama.
24. [#6179](https://github.com/OpenSID/OpenSID/issues/6179) Perbaikan icon image kosong pada lampiran buku agenda surat masuk.
25. [#6009](https://github.com/OpenSID/OpenSID/issues/6009) Perbaikan disable headjs cetak buku tanah kas desa.
26. [#6233](https://github.com/OpenSID/OpenSID/issues/6233) Perbaikan nama pamong sesuai gelar.
27. [#6195](https://github.com/OpenSID/OpenSID/issues/6195) Perbaikan error dengan id sama pada saat impor bantuan.
28. [#6206](https://github.com/OpenSID/OpenSID/issues/6206) Perbaikan alamat tujuan surat keterangan pindah penduduk.
29. [#6274](https://github.com/OpenSID/OpenSID/issues/6274) Perbaikan bekas pencarian tetap muncul di halaman berbeda.
30. [#6127](https://github.com/OpenSID/OpenSID/issues/6127) Perbaikan kata bertemu menjadi berkunjung pada halaman buku tamu.
31. [#6246](https://github.com/OpenSID/OpenSID/issues/6246) Perbaikan tampilan buku tamu agar responsive pada ukuran tertentu.
32. [#6247](https://github.com/OpenSID/OpenSID/issues/6247) Perbaikan batasin setiap inputan agar tidak dapat input script.
33. [#6240](https://github.com/OpenSID/OpenSID/issues/6240) Perbaikan latar belakang layanan mandiri tidak berubah.
34. [#6277](https://github.com/OpenSID/OpenSID/issues/6277) Perbaikan tampilkan info pemesanan yang aktif saja.
35. [#6278](https://github.com/OpenSID/OpenSID/issues/6278) Perbaikan disable edit link web, kontak pada form pendaftaran kerjasama.
36. [#6279](https://github.com/OpenSID/OpenSID/issues/6279) Penyesuaian informasi cara cek email konfirmasi pada pendaftaran kerja sama.
37. [#6159](https://github.com/OpenSID/OpenSID/issues/6159) Perbaikan tampilan mobile beberapa menu tidak dapat di klik karena tertimpah dengan class yang lain (tema natra).
38. [#6180](https://github.com/OpenSID/OpenSID/issues/6180) Perbaikan font bookman old style.
39. [#6193](https://github.com/OpenSID/OpenSID/issues/6193) Perbaikan block user jika sudah lebih dari 3 kali salah password.
40. [#6238](https://github.com/OpenSID/OpenSID/issues/6238) Perbaikan redirect hapus arsip surat sesuai halamannya.
41. [#130](https://github.com/OpenSID/tema-natra/issues/130) Perbaikan lazy load pada tema natra.
42. [#6289](https://github.com/OpenSID/OpenSID/issues/6289) Perbaikan pada simpan pengaturan program bantuan dimenu DTKS.
43. [#6192](https://github.com/OpenSID/OpenSID/issues/6192) Perbaikan duplikat nomor urut surat tinymce dan rtf.
44. [#6284](https://github.com/OpenSID/OpenSID/issues/6284) Perbaikan surat TinyMCE di arsip layanan kolom keterangan yang tidak terisi.
45. [#6323](https://github.com/OpenSID/OpenSID/issues/6323) Penyesuaian tombol pertinjau dan konsep agar tidak tampil setelah cetak surat.
46. [#6328](https://github.com/OpenSID/OpenSID/issues/6328) Perbaikan tidak dapat menambahkan log_penduduk dikarenakan pada referensi ref_pindah tidak sama type datanya.
47. [#6281](https://github.com/OpenSID/OpenSID/issues/6281) Perbaikan migrasi dari versi lama (mis: 1903) ke versi paling baru.
48. [#6168](https://github.com/OpenSID/OpenSID/issues/6168) Menambah fasilitas untuk resize gambar yang sudah ada.
49. [#6337](https://github.com/OpenSID/OpenSID/issues/6337) Penyesuaian cara perbarui IDM saat server MT.
50. [#6338](https://github.com/OpenSID/OpenSID/issues/6338) Perbaikan install awal dengan seeder.

#### Perubahan Teknis

1. [#1880](https://github.com/OpenSID/premium/issues/1880) Perbarui header tahun 2022 menjadi 2023.
2. [#1889](https://github.com/OpenSID/premium/issues/1889) Gunakan create() untuk menganti insert().
3. [#1805](https://github.com/OpenSID/premium/issues/1805) Audit keamanan form perpanjangan layanan.
4. [#6205](https://github.com/OpenSID/OpenSID/issues/6205) Ubah link gambar domain luar ke gambar dari direktori sistem.
5. [#6075](https://github.com/OpenSID/OpenSID/issues/6075) Menambah Autocomplete="off" di Passphrase TTE.
6. [#6243](https://github.com/OpenSID/OpenSID/issues/6243) Improve lazy load foto penduduk.
7. [#6249](https://github.com/OpenSID/OpenSID/issues/6249) Ganti helper setting dan gunakan models.
8. [#6245](https://github.com/OpenSID/OpenSID/issues/6245) Hapus tag yang tidak di gunakan.
9. [#1810](https://github.com/OpenSID/premium/issues/1810) Audit keamanan form widget sinergi program.

### Rilis Umum v2310.0.0 = 23.03-premium
#### [23.03-premium]

Di rilis ini, versi 23.03-premium berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @yonathanrizky yang terus berkontribusi.

#### Penambahan Fitur

1. [#6035](https://github.com/OpenSID/OpenSID/issues/6035) Penambahan pintasan ubah data penduduk pada modul rumah tangga.
2. [#5899](https://github.com/OpenSID/OpenSID/issues/5899) Penambahan fitur hapus lampiran artikel.
3. [#6076](https://github.com/OpenSID/OpenSID/issues/6076) Penyesuaian qrcode saat kondisi TTE aktif.
4. [#6406](https://github.com/OpenSID/OpenSID/issues/6406) Penambahan filter aktif dan tidak aktif di menu pengguna.

#### Perbaikan BUG

1. [#6391](https://github.com/OpenSID/OpenSID/issues/6391) Perbaikan menampilkan dan menyembunyikan password pada saat ganti profil.
2. [#6405](https://github.com/OpenSID/OpenSID/issues/6405) Perbaikan validasi token versi dan tanggal berakhir sama.
3. [#6344](https://github.com/OpenSID/OpenSID/issues/6344) Perbaikan validasi karakter pada surat masuk.
4. [#6407](https://github.com/OpenSID/OpenSID/issues/6407) Perbaikan tampilan berantakan pada saat inputan error menggunakan elemen input-grup.
5. [#6417](https://github.com/OpenSID/OpenSID/issues/6417) Perbaikan modul stunting tidak dapat menginput tinggi badan jika menggunakan tanda koma.
6. [#6422](https://github.com/OpenSID/OpenSID/issues/6422) Perbaikan notifikasi error dengan element input-group-addon.
7. [#6424](https://github.com/OpenSID/OpenSID/issues/6424) Perbaikan gagal migrasi pada jabatan sekdes.
8. [#6435](https://github.com/OpenSID/OpenSID/issues/6435) Perbaikan tampilan pilihan jenis presentasi pembagunan pada dokumentasi pembagunan tidak sesuai.
9. [#6438](https://github.com/OpenSID/OpenSID/issues/6438) Penyesuaian informasi harus aktifkan extensi exif di informasi kebutuhan sistem.
10. [#6432](https://github.com/OpenSID/OpenSID/issues/6432) Perbaikan nomor surat tidak kembali ke nomor 1 ketika pergantian tahun.
11. [#6447](https://github.com/OpenSID/OpenSID/issues/6447) Perbaikan maxlength input dengan maxlength pada table pangkat pamong.
12. [#6433](https://github.com/OpenSID/OpenSID/issues/6433) Perbaikan backup database berisi baris yg menyebabkan restore error.
13. [#6437](https://github.com/OpenSID/OpenSID/issues/6437) Perbaikan tambah data penduduk lahir dari modul keluarga.
14. [#6434](https://github.com/OpenSID/OpenSID/issues/6434) Perbaikan migrasi otomatis yang tidak berjalan sempurna.
15. [#6448](https://github.com/OpenSID/OpenSID/issues/6448) Perbaikan lampiran dokumen kelengkapan tidak muncul pada halaman verifikasi surat.
16. [#6341](https://github.com/OpenSID/OpenSID/issues/6341) Perbaikan font bookman old style yang tidak bisa cetak Tebal.

#### Perubahan Teknis

1. [#1889](https://github.com/OpenSID/premium/issues/1889) Penyesuaian created_at dan updated_at pada modul DTKS.
2. [#6383](https://github.com/OpenSID/OpenSID/issues/6383) Mengatasi HTML Injection pada form pencarian tema natra.
3. [#1976](https://github.com/OpenSID/premium/issues/1976) Sesuaikan modul jabatan agar bisa digunakan di OpenKAB.
4. [#6403](https://github.com/OpenSID/OpenSID/issues/6403) Penyesuaian penandatangan dokumen kerja sama dengan pengurus baru.
5. [#6421](https://github.com/OpenSID/OpenSID/issues/6421) Penambahan keterangan pada informasi cetak faktur.
6. [#5854](https://github.com/OpenSID/OpenSID/issues/5854) Ubah slug modul tanpa menggunakan id.

### Rilis Umum v2311.0.0 = v23.04-premium
#### [23.04-premium]

Di rilis ini, versi 23.04-premium berisi penambahan fitur Menambahkan pengaturan form isian non warga pada surat TinyMCE dan perbaikan lain yang diminta Komunitas SID.

#### Penambahan Fitur

1. [#5821](https://github.com/OpenSID/OpenSID/issues/5821) Menambahkan pengaturan form isian non warga pada surat TinyMCE.
2. [#6394](https://github.com/OpenSID/OpenSID/issues/6394) Menambahkan TTE OpenDK.
3. [#6034](https://github.com/OpenSID/OpenSID/issues/6034) Menambahkan kode isian pilihan dengan data manual.
4. [#2202](https://github.com/OpenSID/premium/issues/2202) Menambahkan infinite scroll untuk select surat.
5. [#6066](https://github.com/OpenSID/OpenSID/issues/6066) Menambahkan kode isian pilihan dengan data otomatis.
6. [#5768](https://github.com/OpenSID/OpenSID/issues/5768) Menambahkan surat TinyMCE permohonan akta lahir.
7. [#6211](https://github.com/OpenSID/OpenSID/issues/6211) Menambahkan surat TinyMCE keterangan bepergian / jalan.

#### Perbaikan BUG

1. [#6459](https://github.com/OpenSID/OpenSID/issues/6459) Perbaikan gagal saat buat artikel baru.
2. [#6453](https://github.com/OpenSID/OpenSID/issues/6453) Perbaikan tidak ada notifikasi gagal tambah pengguna.
3. [#6455](https://github.com/OpenSID/OpenSID/issues/6455) Perbaikan ubah status semua pada halaman pengguna tidak aktif terpilih.
4. [#6456](https://github.com/OpenSID/OpenSID/issues/6456) Perbaikan panjang karekter id_telegram agar dapat menampung data 10 digit.
5. [#6454](https://github.com/OpenSID/OpenSID/issues/6454) Penyesuaian status aktif dan non aktif ketika nambah pengguna.
6. [#6451](https://github.com/OpenSID/OpenSID/issues/6451) Perbaikan warna latar belakang lampiran agar tulisan terlihat.
7. [#6467](https://github.com/OpenSID/OpenSID/issues/6467) Perbaikan tidak bisa menambah anggota grup.
8. [#6452](https://github.com/OpenSID/OpenSID/issues/6452) Perbaikan placeholder password pada saat edit pengguna.
9. [#6468](https://github.com/OpenSID/OpenSID/issues/6468) Perbaikan surat RTF terkait variabel tanggal, jam dan tempat kematian yang tidak muncul.
10. [#6465](https://github.com/OpenSID/OpenSID/issues/6465) Perbaikan halaman kerja sama loading terus saat disimpan.
11. [#6483](https://github.com/OpenSID/OpenSID/issues/6483) Perbaikan tidak bisa akses modul Pertanahan > Daftar Persil.
12. [#6488](https://github.com/OpenSID/OpenSID/issues/6488) Perbaikan validasi desa gagal saat nama desa memiliki angka.
13. [#6480](https://github.com/OpenSID/OpenSID/issues/6480) Perbaikan data pertanyaan di menu kepuasan buku tamu tidak tampil.
14. [#6500](https://github.com/OpenSID/OpenSID/issues/6500) Perbaikan nomor KK menjadi 0 setelah menambahkan anggota keluarga baru.
15. [#6503](https://github.com/OpenSID/OpenSID/issues/6503) Perbaikan logo bsre yang tidak tampil saat cetak surat setelah surat diverifikasi.
16. [#6510](https://github.com/OpenSID/OpenSID/issues/6510) Perbaikan modul keuangan laporan bidang semester 1 tidak sesuai.
17. [#6521](https://github.com/OpenSID/OpenSID/issues/6521) Perbaikan install awal menggunakan config kode_desa memiliki perbedaan dengan manual.
18. [#6486](https://github.com/OpenSID/OpenSID/issues/6486) Perbaikan anjungan tidak dapat digunakan padahal fitur premium sudah aktif.
19. [#6508](https://github.com/OpenSID/OpenSID/issues/6508) Perbaikan migrasi yang hilang pada surat keterangan kematian.
20. [#2180](https://github.com/OpenSID/premium/issues/2180) Perbaikan untuk mengubah token yang ada di config melalui halaman pelanggan.

#### Perubahan Teknis

1. [#6479](https://github.com/OpenSID/OpenSID/issues/6479) Perbaikan log migrasi gagal tapi migrasi tetap jalan.
2. [#6489](https://github.com/OpenSID/OpenSID/issues/6489) Tambahkan peringatan saat hapus penduduk.
3. [#6491](https://github.com/OpenSID/OpenSID/issues/6491) Tambahkan peringatan pada fitur impor penduduk.
4. [#2153](https://github.com/OpenSID/premium/issues/2153) Perbaikan dtks-model withOnly.
5. [#2191](https://github.com/OpenSID/premium/issues/2191) Menghapus data eksternal (sdgs lama) yang tidak digunakan lagi.

### Rilis Umum v2312.0.0 = v2305.0.0-premium
#### [2305.0.0-premium]

#### Penambahan Fitur

1. [#2203](https://github.com/OpenSID/premium/issues/2203) Penambahan select2 pamong infinite scroll.
2. [#2210](https://github.com/OpenSID/premium/issues/2210) Penambahan select2 penduduk cetak surat Infinite scroll.
3. [#6225](https://github.com/OpenSID/OpenSID/issues/6225) Penambahan surat TinyMCE permohonan cerai.
4. [#6540](https://github.com/OpenSID/OpenSID/issues/6540) Penambahan modul pilihan template sistem atau desa saat buat tempate surat TinyMCE.
5. [#6537](https://github.com/OpenSID/OpenSID/issues/6537) Penambahan pilihan otomatis kode isian sesuai dengan format penulisan pada surat TinyMCE.
6. [#6539](https://github.com/OpenSID/OpenSID/issues/6539) Penambahan untuk membedakan template isian dan header/footer pada surat TinyMCE.
7. [#2169](https://github.com/OpenSID/premium/issues/2169) Penambahan tampilan anjungan yang baru.
8. [#2261](https://github.com/OpenSID/premium/issues/2261) Penambahan tampilan buku tamu yang baru.

#### Perbaikan BUG

1. [#6536](https://github.com/OpenSID/OpenSID/issues/6536) Perbaikan buku tamu yang mengakibatkan gagal migrasi rilis v23.04.
2. [#6419](https://github.com/OpenSID/OpenSID/issues/6419) Perbaikan tidak bisa simpan identitas desa jika kolom operator belum tersedia.
3. [#6550](https://github.com/OpenSID/OpenSID/issues/6550) Perbaikan gagal import data penduduk menggunakan contoh data yang sudah tidak valid formatnya.
4. [#6545](https://github.com/OpenSID/OpenSID/issues/6545) Perbaikan karakter yang muncul pada notifikasi persetujuan.
5. [#6553](https://github.com/OpenSID/OpenSID/issues/6553) Perbaikan jika tidak ada versi terbaru dan tidak ada cache ijinkan null.
6. [#6557](https://github.com/OpenSID/OpenSID/issues/6557) Perbaikan gagal update identitas desa karena field kades yang diminta isi terdisable.
7. [#6528](https://github.com/OpenSID/OpenSID/issues/6528) Perbaikan query kependudukan pada mysql versi 8.
8. [#6554](https://github.com/OpenSID/OpenSID/issues/6554) Perbaikan gagal setting telegram maupun upload gambar profil.
9. [#6565](https://github.com/OpenSID/OpenSID/issues/6565) Perbaikan nama daerah kecamatan di surat keterangan nikah N1 sd N7.
10. [#6569](https://github.com/OpenSID/OpenSID/issues/6569) Perbaikan judul pratinjau surat tidak sesuai.
11. [#6570](https://github.com/OpenSID/OpenSID/issues/6570) Perbaikan tombol perbaiki arsip layanan yang membuat duplikasi tombol ubah.
12. [#6574](https://github.com/OpenSID/OpenSID/issues/6574) Perbaikan gagal buat pdf sementara saat tinjau pdf.

#### Perubahan Teknis

1. [#2234](https://github.com/OpenSID/premium/issues/2234) Penamaan versi aplikasi.
2. [#2236](https://github.com/OpenSID/premium/issues/2236) Penyesuian instalasi awal database gabungan pada file general_helper.
3. [#2249](https://github.com/OpenSID/premium/issues/2249) Penyesuaian migrasi agar bisa digunakan pada OpenSID Database Gabungan.
4. [#6571](https://github.com/OpenSID/OpenSID/issues/6571) Load assets sweetalert2 secara global.

***

### Rilis Umum v2401.0.0 = v2306.0.0-premium
#### [2306.0.0-premium]

#### Penambahan Fitur

1. [#6572](https://github.com/OpenSID/OpenSID/issues/6572) Penyediaan filter status, tahun dan wilayah pada statistik bantuan.
2. [#6599](https://github.com/OpenSID/OpenSID/issues/6599) Penambahan infinite scroll pada tambah warga terdata suplemen.
3. [#6608](https://github.com/OpenSID/OpenSID/issues/6608) Penambahan infinite scroll pada menu stunting tambah data kesehatan ibu & anak (KIA).
4. [#6596](https://github.com/OpenSID/OpenSID/issues/6596) Penambahan infinite scroll pada tambah data rtm perpenduduk.
5. [#6597](https://github.com/OpenSID/OpenSID/issues/6597) Penambahan infinite scroll pada tambah anggota rumah tangga.
6. [#6598](https://github.com/OpenSID/OpenSID/issues/6598) Penambahan infinite scroll pada tambah anggota kelompok.
7. [#6611](https://github.com/OpenSID/OpenSID/issues/6611) Penambahan infinite scroll pada tambah peserta bantuan sasaran penduduk.
8. [#6603](https://github.com/OpenSID/OpenSID/issues/6603) Penambahan infinite scroll pada tambah warga pemudik.
9. [#6606](https://github.com/OpenSID/OpenSID/issues/6606) Penambahan infinite scroll pada tambah data pada menu vaksin data penerima.
10. [#6628](https://github.com/OpenSID/OpenSID/issues/6628) Penambahan infinite scroll pada tambah data kelompok.
11. [#6610](https://github.com/OpenSID/OpenSID/issues/6610) Penambahan infinite scroll pada tambah data peserta bantuan sasaran keluarga.
12. [#6519](https://github.com/OpenSID/OpenSID/issues/6519) Penambahan tampilan statistik bantuan pada peta menurut wilayah.
13. [#6649](https://github.com/OpenSID/OpenSID/issues/6649) Penambahan infinite scroll pada tambah data peserta bantuan sasaran RTM.
14. [#6648](https://github.com/OpenSID/OpenSID/issues/6648) Penambahan infinite scroll pada tambah data peserta bantuan sasaran kelompok / organisasi.
15. [#6652](https://github.com/OpenSID/OpenSID/issues/6652) Penambahan infinite scroll pada tambah data klasifikasi surat.
16. [#6251](https://github.com/OpenSID/OpenSID/issues/6251) Penggabungan OpenSID database gabungan.
17. [#6666](https://github.com/OpenSID/OpenSID/issues/6666) Penambahan infinite scroll pada tambah data dusun.
18. [#6667](https://github.com/OpenSID/OpenSID/issues/6667) Penambahan infinite scroll pada tambah data RW.
19. [#6668](https://github.com/OpenSID/OpenSID/issues/6668) Penambahan infinite scroll pada tambah data RT.
20. [#6681](https://github.com/OpenSID/OpenSID/issues/6681) Penyesuaian database untuk performa statistik lebih cepat.
21. [#6644](https://github.com/OpenSID/OpenSID/issues/6644) Penambahan kode asuransi 4 (BPJS Bantuan Daerah).

#### Perbaikan BUG

1. [#6580](https://github.com/OpenSID/OpenSID/issues/6580) Perbaikan Salah menampilkan pilihan tipe persentase saat ubah data dokumnetasi pembangunan.
2. [#6584](https://github.com/OpenSID/OpenSID/issues/6584) Perbaikan data apartur pada tampilan anjungan yang statis.
3. [#6583](https://github.com/OpenSID/OpenSID/issues/6583) Perbaikan error load datatables pada halaman home.
4. [#6582](https://github.com/OpenSID/OpenSID/issues/6582) Perbaikan filter user grup admin yang aktif atau grup lainnya secara bersamaan.
5. [#6579](https://github.com/OpenSID/OpenSID/issues/6579) Perbaikan paginasi tidak sesuai pada modul grup pengguna.
6. [#6607](https://github.com/OpenSID/OpenSID/issues/6607) Perbaikan pagging pada menu vaksin Laporan Penduduk.
7. [#6601](https://github.com/OpenSID/OpenSID/issues/6601) Perbaikan query data calon pemilih agar lebih cepat load halaman.
8. [#6602](https://github.com/OpenSID/OpenSID/issues/6602) Perbaikan tampilan anjungan dan buku tamu pada tampilan baru.
9. [#6636](https://github.com/OpenSID/OpenSID/issues/6636) Perbaikan timeout ketika cetak/unduh jika jumlah data cukup besar pada modul Penduduk.
10. [#6638](https://github.com/OpenSID/OpenSID/issues/6638) Perbaikan timeout ketika cetak/unduh jika jumlah data cukup besar pada modul Calon Pemilih.
11. [#6639](https://github.com/OpenSID/OpenSID/issues/6639) Perbaikan timeout ketika cetak/unduh jika jumlah data cukup besar pada modul Buku Induk Penduduk.
12. [#6640](https://github.com/OpenSID/OpenSID/issues/6640) Perbaikan timeout ketika cetak/unduh jika jumlah data cukup besar pada modul Buku KTP dan KK.
13. [#6637](https://github.com/OpenSID/OpenSID/issues/6637) Perbaikan timeout ketika cetak/unduh jika jumlah data cukup besar pada modul Keluarga.
14. [#6627](https://github.com/OpenSID/OpenSID/issues/6627) Perbaikan penamaan sesuai dengan peraturan.
15. [#6586](https://github.com/OpenSID/OpenSID/issues/6586) Perbaikan form input nama pada aparatur desa.
16. [#6650](https://github.com/OpenSID/OpenSID/issues/6650) Perbaikan muat halaman pengaturan aplikasi sangat lama ketika akses modul yang menggunakan based_64.
17. [#6654](https://github.com/OpenSID/OpenSID/issues/6654) Perbaikan penyeragaman header agar konsisten.
18. [#6658](https://github.com/OpenSID/OpenSID/issues/6658) Perbaikan session nama setelah login dan setelah perubahan profil.
19. [#6593](https://github.com/OpenSID/OpenSID/issues/6593) Perbaikan penanda tangan pada lampiran f2.01 tidak sesuai.
20. [#6665](https://github.com/OpenSID/OpenSID/issues/6665) Perbaikan validasi grup pengguna pada saat buat key opendk agar tidak membingungkan pengguna.
21. [#6635](https://github.com/OpenSID/OpenSID/issues/6635) Perbaikan timeout ketika import data penduduk jika jumlah penduduk cukup besar.
22. [#6655](https://github.com/OpenSID/OpenSID/issues/6655) Perbaikan data pada seeder pemasangan awal.
23. [#6656](https://github.com/OpenSID/OpenSID/issues/6656) Perbaikan validasi simpan nama pengguna pada halaman profil pengguna.
24. [#6585](https://github.com/OpenSID/OpenSID/issues/6585) Perbaikan data keperluan tidak tersimpan saat lakukan registrasi pada buku tamu.
25. [#6672](https://github.com/OpenSID/OpenSID/issues/6672) Perbaikan input tanggal pada form modul pengurus.
26. [#6671](https://github.com/OpenSID/OpenSID/issues/6671) Perbaikan kolom tahun pada lampiran F-2.01.
27. [#6662](https://github.com/OpenSID/OpenSID/issues/6662) Perbaikan ambil data IDM yang tersimpan pada cache.
28. [#6660](https://github.com/OpenSID/OpenSID/issues/6660) Perbaikan tampilan detail kotak masuk dan keluar pada kotak pesan layanan mandiri.
29. [#6641](https://github.com/OpenSID/OpenSID/issues/6641) Perbaikan nama dan tampilan tabel pada modul klasifikasi surat.
30. [#6661](https://github.com/OpenSID/OpenSID/issues/6661) Perbaikan hapus kategori yang memiliki sub kategori.
31. [#6685](https://github.com/OpenSID/OpenSID/issues/6685) Perbaikan cara menampilkan icon baterai langganan sesuai akses modul pelanggan.
32. [#6686](https://github.com/OpenSID/OpenSID/issues/6686) Perbaikan kesalahan penulisan atribut rquired pada surat jenis tinymce.
33. [#6682](https://github.com/OpenSID/OpenSID/issues/6682) Perbaikan navigasi kategori pada artikel [Tidak Berkategori].
34. [#6625](https://github.com/OpenSID/OpenSID/issues/6625) Perbaikan pencarian pada modul buku rekapitulasi jumlah penduduk.
35. [#6587](https://github.com/OpenSID/OpenSID/issues/6587) Perbaikan urutkan data pada modul buku administrasi pembangunan > buku kegiatan pembangunan.
36. [#6588](https://github.com/OpenSID/OpenSID/issues/6588) Perbaikan urutkan data pada modul buku administrasi pembangunan > buku rencana kerja pembangunan.
37. [#6589](https://github.com/OpenSID/OpenSID/issues/6589) Perbaikan urutkan data pada modul buku administrasi pembangunan > buku inventaris hasil-hasil pembangunan.
38. [#6645](https://github.com/OpenSID/OpenSID/issues/6645) Perbaikan performa pada data wilayah dusun.
39. [#6694](https://github.com/OpenSID/OpenSID/issues/6694) Perbaikan performa pada data wilayah rw.
40. [#6695](https://github.com/OpenSID/OpenSID/issues/6695) Perbaikan performa pada data wilayah rt.
41. [#6591](https://github.com/OpenSID/OpenSID/issues/6591) Perbaikan pencarian data pada modul satu data > dtks.
42. [#6689](https://github.com/OpenSID/OpenSID/issues/6689) Perbaikan impor data siskuedes.
43. [#6696](https://github.com/OpenSID/OpenSID/issues/6696) Perbaikan lihat dokumen pada menu informasi publik halaman website.
44. [#6693](https://github.com/OpenSID/OpenSID/issues/6693) Perbaikan tampilan widget arsip layanan.
45. [#6702](https://github.com/OpenSID/OpenSID/issues/6702) Perbaikan latar belakang halaman periksa.
46. [#6705](https://github.com/OpenSID/OpenSID/issues/6705) Perbaikan API hari libur.
47. [#6692](https://github.com/OpenSID/OpenSID/issues/6692) Perbaikan form tambah atau ubah data inventaris gedung dan bangunan.
48. [#6663](https://github.com/OpenSID/OpenSID/issues/6663) Perbaikan penyebutan sebutan desa, kepala desa dan pemerintah desa pada modul bumindes administrasi umum.
49. [#6701](https://github.com/OpenSID/OpenSID/issues/6701) Perbaikan notifikasi dan proses simpan artikel jika unggah gambar gagal.
50. [#6664](https://github.com/OpenSID/OpenSID/issues/6664) Perbaikan gagal rekamm kehadiran saat jam pulang.


#### Perubahan Teknis

1. [#6605](https://github.com/OpenSID/OpenSID/issues/6605) Penyesuaian jumlah data tampailan pagging pada halaman Pendataan penerima vaksin covid-19.
2. [#6609](https://github.com/OpenSID/OpenSID/issues/6609) Penyesuaian jumlah data tampailan pagging pada halaman input data sensus/survei.
3. [#6456](https://github.com/OpenSID/OpenSID/issues/6456) Penyesuaian migrasi berulang pada pengubahan kolom id_telegram pada tabel user.
4. [#6670](https://github.com/OpenSID/OpenSID/issues/6670) Penyesuaian informasi pada notifikasi error.
5. [#6631](https://github.com/OpenSID/OpenSID/issues/6631) Penyesuaian backup dan restore database agar konsisten.
6. [#2350](https://github.com/OpenSID/premium/issues/2350) Penyesuaian notifikasi rilis dan versi yg disarankan jika masa berlangganan sudah berakhir.
7. [#6697](https://github.com/OpenSID/OpenSID/issues/6697) Penyesuaian cara menampilkan modul pada grup pengguna.


***

### Rilis Umum v2402.0.0 = v2307.0.0-premium
#### [2307.0.0-premium]

#### Penambahan Fitur

1. [#6572](https://github.com/OpenSID/OpenSID/issues/6630) Penambahan tombol hapus pada template ubahan desa.
2. [#6010](https://github.com/OpenSID/OpenSID/issues/6010) Penambahan pengaturan agar bisa menyesuaikan/menambahkan ukuran font secara dinamis surat TinyMCE.
3. [#6710](https://github.com/OpenSID/OpenSID/issues/6710) Penambahan pengaturan menampilkan data geospasial pada halaman peta wilayah.
4. [#6643](https://github.com/OpenSID/OpenSID/issues/6643) Penambahan tombol simpan sementara pada pembuatan template surat TinyMCE.
5. [#6730](https://github.com/OpenSID/OpenSID/issues/6730) Penambahan unggah gambar pada data widget.
6. [#6592](https://github.com/OpenSID/OpenSID/issues/6592) Penambahan kode isian data wilayah dusun pada surat TinyMCE.
7. [#6542](https://github.com/OpenSID/OpenSID/issues/6542) Penambahan pengaturan margin global.
8. [#6600](https://github.com/OpenSID/OpenSID/issues/6600) Penambahan pilihan manual menggunakan select2-tag agar memudahkan.
9. [#6212](https://github.com/OpenSID/OpenSID/issues/6212) Penambahan surat TinyMCE keterangan domisili.
10. [#5772](https://github.com/OpenSID/OpenSID/issues/5772) Penambahan surat TinyMCE keterangan lahir mati.
11. [#6214](https://github.com/OpenSID/OpenSID/issues/6214) Penambahan surat TinyMCE keterangan kepemilikan kendaraan.
12. [#6223](https://github.com/OpenSID/OpenSID/issues/6223) Penambahan surat TinyMCE pengantar permohonan penerbitan buku pas lintas.
13. [#6766](https://github.com/OpenSID/OpenSID/issues/6766) Penambahan kode isian orang tua berdasarkan biodata penduduk.
14. [#6219](https://github.com/OpenSID/OpenSID/issues/6219) Penambahan surat TinyMCE keterangan penghasilan orangtua.
15. [#6208](https://github.com/OpenSID/OpenSID/issues/6208) Penambahan surat TinyMCE biodata penduduk.
16. [#6224](https://github.com/OpenSID/OpenSID/issues/6224) Penambahan surat TinyMCE perintah perjalanan dinas.
17. [#6226](https://github.com/OpenSID/OpenSID/issues/6226) Penambahan surat TinyMCE permohonan duplikat surat nikah.
18. [#6217](https://github.com/OpenSID/OpenSID/issues/6217) Penambahan surat TinyMCE keterangan penghasilan ayah.
19. [#6215](https://github.com/OpenSID/OpenSID/issues/6215) Penambahan surat TinyMCE keterangan kepemilikan tanah.
20. [#6762](https://github.com/OpenSID/OpenSID/issues/6762) Penambahan pilih lampiran lebih dari 1 pada pengaturan TinyMCE.
21. [#6541](https://github.com/OpenSID/OpenSID/issues/6541) Penambahan atribut required dengan checkbox pada pengaturan form isian surat.
22. [#6293](https://github.com/OpenSID/OpenSID/issues/6293) Penambahan fungsi batasan memory limit yang memperbolehkan backup database.
23. [#6779](https://github.com/OpenSID/OpenSID/issues/6779) Penambahan unduh surat TTE di layanan mandiri.
24. [#6227](https://github.com/OpenSID/OpenSID/issues/6227) Penambahan surat TinyMCE permohonan kartu keluarga.
25. [#6216](https://github.com/OpenSID/OpenSID/issues/6216) Penambahan surat TinyMCE keterangan pengantar rujuk/cerai.
26. [#6781](https://github.com/OpenSID/OpenSID/issues/6781) Penyesuaian jumlah lampiran sesuai pengaturan pada surat TinyMCE.
27. [#5770](https://github.com/OpenSID/OpenSID/issues/5770) Penambahan surat TinyMCE permohonan duplikat kelahiran.
28. [#6092](https://github.com/OpenSID/OpenSID/issues/6092) Penambahan sumber data dinamis sebagai kode isian untuk TinyMCE.
29. [#6228](https://github.com/OpenSID/OpenSID/issues/6228) Penambahan surat TinyMCE permohonan perubahan kartu keluarga.

#### Perbaikan BUG

1. [#6590](https://github.com/OpenSID/OpenSID/issues/6590) Perbaikan cara menampilkan area desa/dusun/rt/rw pada toolbox peta modul pertanahan.
2. [#6651](https://github.com/OpenSID/OpenSID/issues/6651) Perbaikan cara menampilkan path peta yang tidak valid pada halaman admin.
3. [#6733](https://github.com/OpenSID/OpenSID/issues/6733) Perbaikan cara menampilkan data permohonan surat TinyMCE dari layanan mandiri.
4. [#6720](https://github.com/OpenSID/OpenSID/issues/6720) Perbaikan data sumi gagal tampil pada surat keterangan kelahiran.
5. [#6714](https://github.com/OpenSID/OpenSID/issues/6714) Perbaikan cara menampilkan data pada laporan penduduk dan laporan rekap penerima vaksin covid-19.
6. [#6669](https://github.com/OpenSID/OpenSID/issues/6669) Perbaikan cara hapus penduduk dan log penduduk jika data dianggap sudah lengkap.
7. [#6441](https://github.com/OpenSID/OpenSID/issues/6441) Perbaikan jumlah dan detail arsip layanan.
8. [#6737](https://github.com/OpenSID/OpenSID/issues/6737) Perbaikan notifikasi gagal simpan widget jika extention tidy yang diperlukan tidak aktif.
9. [#6729](https://github.com/OpenSID/OpenSID/issues/6729) Perbaikan ambil data SDGS yang tersimpan pada cache.
10. [#6718](https://github.com/OpenSID/OpenSID/issues/6718) Perbaikan validasi proses permohonan surat melalui layanan mandiri jika memiliki syarat.
11. [#6740](https://github.com/OpenSID/OpenSID/issues/6740) Perjelas notifikasi hapus wilayah jika terdapat penduduk pada wilayah tersebut.
12. [#6741](https://github.com/OpenSID/OpenSID/issues/6741) Perbaikan pengecekan ganti password default kehalaman admin.
13. [#6717](https://github.com/OpenSID/OpenSID/issues/6717) Perbaikan menampilkan data anggota keluarga pada cetak surat TinyMCE.
14. [#6728](https://github.com/OpenSID/OpenSID/issues/6728) Perbaikan unggah dokumen surat masuk.
15. [#6739](https://github.com/OpenSID/OpenSID/issues/6739) Perbaikan gagal migrasi penambahan relasi antar tabel karena menggunakan engine yang berbeda.
16. [#6745](https://github.com/OpenSID/OpenSID/issues/6745) Sediakan tombol perbaikan log bulanan.
17. [#6746](https://github.com/OpenSID/OpenSID/issues/6746) Pebaikan perhitungan dan detail log penduduk dan keluarga pada laporan bulanan.
18. [#6749](https://github.com/OpenSID/OpenSID/issues/6749) Perbaikan nama bidang pada belanja laporan keuangan berdasarkan permendagri nomor 20 tahun 2018.
19. [#6751](https://github.com/OpenSID/OpenSID/issues/6751) Perbaikan hapus data penduduk pada modul suplemen.
20. [#6742](https://github.com/OpenSID/OpenSID/issues/6742) Perbaikan atribut required pada data awal surat TinyMCE.
21. [#6721](https://github.com/OpenSID/OpenSID/issues/6721) Perbaikan data kelompok/lembaga yang tidak valid.
22. [#6759](https://github.com/OpenSID/OpenSID/issues/6759) Perbaikan migrasi dtks.
23. [#6757](https://github.com/OpenSID/OpenSID/issues/6757) Perbaikan standar wajib isi data penduduk berdasarkan yang ada pada kartu kerluaga dengan menghapus isian wajib pada 'cara hubung warga'.
24. [#6760](https://github.com/OpenSID/OpenSID/issues/6760) Perbaikan tombol yang tampil saat cetak surat tinymce.
25. [#6756](https://github.com/OpenSID/OpenSID/issues/6756) Perbaikan menampilkan data keluarga tanpa kepala keluarga dengan no kk sementara.
26. [#6758](https://github.com/OpenSID/OpenSID/issues/6758) Perbaikan unggah/ambil gambar di form penduduk melalui menu penduduk dan keluarga berbeda.
27. [#6763](https://github.com/OpenSID/OpenSID/issues/6763) Perbaikan permission coookie browser.
28. [#6771](https://github.com/OpenSID/OpenSID/issues/6771) Perbaikan pilih headline artikel.
29. [#6784](https://github.com/OpenSID/OpenSID/issues/6784) Perbaikan ikon baca pesan yang tertukar pada kotak masuk layanan mandiri.
30. [#6775](https://github.com/OpenSID/OpenSID/issues/6775) Perbaikan pendaftara pada buku tamu tanpa kamera.
31. [#6792](https://github.com/OpenSID/OpenSID/issues/6792) Perbaikan session cetak kelahiran dan kematian.
32. [#6633](https://github.com/OpenSID/OpenSID/issues/6633) Perbaikan notifikasi jika terdapat gagal buat file pdf saat cetak surat tinymce.
33. [#6594](https://github.com/OpenSID/OpenSID/issues/6594) Perbaikan arsip Layanan tidak tampil jika melakukan cetak surat yang sama yang telah dihapus.
34. [#6785](https://github.com/OpenSID/OpenSID/issues/6785) Perbaikan redirect setelah menulis pesan pada layanan mandiri.
35. [#6788](https://github.com/OpenSID/OpenSID/issues/6788) Perbaikan halaman profil pengguna untuk data email dan telegram.
36. [#6790](https://github.com/OpenSID/OpenSID/issues/6790) Perbaikan sebutan jabatan pada kirim pesan melalui whatsapp ganti pin penggun layanan mandiri.
37. [#6777](https://github.com/OpenSID/OpenSID/issues/6777) Penyesuaian pengecekan hak akses folder desa.
38. [#6773](https://github.com/OpenSID/OpenSID/issues/6773) Penyesuaian dimensi pada saat unggah foto aparatur desa.
39. [#6796](https://github.com/OpenSID/OpenSID/issues/6796) Perbaikan pengecekan koneksi internet.
40. [#6801](https://github.com/OpenSID/OpenSID/issues/6801) Perbaikan mengambil data wilayah pada server pantau.
41. [#6814](https://github.com/OpenSID/OpenSID/issues/6814) Perbaikan tidak bisa simpan saat ubah pengaturan surat rtf.

#### Perubahan Teknis

1. [#6676](https://github.com/OpenSID/OpenSID/issues/6676) Penambahan migrasi pengaturan nonaktifkan tema untuk OpenKab.
2. [#6736](https://github.com/OpenSID/OpenSID/issues/6736) Penyesuaian backup dan restore database mengikuti perubahan OpenSID database gabungan.
3. [#5870](https://github.com/OpenSID/OpenSID/issues/5870) Penambahan pilihan amankan token pengguna yang sedang digunakan sebelum restore database.
4. [#2383](https://github.com/OpenSID/premium/issues/2383) Penyesuaian modul pelanggan dan pendaftaran kerjasama untuk website demo OpenSID tidak ditampilkan.
5. [#6748](https://github.com/OpenSID/OpenSID/issues/6748) Penambahan periksa database untuk kasus tanggal tidak valid pada tabel covid19_vaksin.
6. [#6750](https://github.com/OpenSID/OpenSID/issues/6750) Penyesuaian query statistik dengan penambahan config_id pada tabel referensi yang dituju.
7. [#6738](https://github.com/OpenSID/OpenSID/issues/6738) Penambahan peringatan jika app_key pada folder desa dan database tidak sesuai.
8. [#6716](https://github.com/OpenSID/OpenSID/issues/6716) Penggunaan slug yang unik pada tabel user_grup.
9. [#6622](https://github.com/OpenSID/OpenSID/issues/6622) Pisahkan modul layanan pelanggan ke third_party agar mudah di pindahkan ke rilis umum.
10. [#6754](https://github.com/OpenSID/OpenSID/issues/6754) Penyesuaian semua engine tabel menjadi InnoDB yang membuat migrasi gagal.
11. [#6761](https://github.com/OpenSID/OpenSID/issues/6761) Penghapusan view tambah pengguna dengan untuk pilihan data posyandu yang tidak digunakan.
12. [#6755](https://github.com/OpenSID/OpenSID/issues/6755) Pisahkan modul layanan pendaftaran kerjasama ke third_party agar mudah di pindahkan ke rilis umum.
13. [#2464](https://github.com/OpenSID/premium/issues/2464) Pembatasan akses file .php pada folder assets.
14. [#6780](https://github.com/OpenSID/OpenSID/issues/6780) Penyesuaian URL slug untuk symbol "/" di surat TinyMCE.
15. [#2463](https://github.com/OpenSID/premium/issues/2463) Perbarui layanan tinymce 5.10.5 ke tinymce 6.5.1.
