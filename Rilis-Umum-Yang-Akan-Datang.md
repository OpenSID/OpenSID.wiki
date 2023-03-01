##  Rilis Umum = (Rilis Premium - 6 Bulan)

Rilis Premium akan digabung ke Rilis Umum dengan jeda enam bulan setelah lunas. Yaitu Rilis Umum persis sama dengan Rilis Premium, hanya versi 6 bulan sebelumnya. 

Jadi kalau ingin memanfaatkan fitur baru lebih dulu, sebaiknya berlangganan Premium. Kalau sabar menunggu enam bulan, cukup gunakan Rilis Umum.

Tapi kalau ingin ikut membantu mengembangkan OpenSID, sebagai desa yg komit pada pemanfaatan SID, maka perlu berlangganan Premium. Dengan berlangganan Premium, desa anda akan membantu menjamin OpenSID terus dikembangkan. Informasi berlangganan Fitur Premium ada di https://opendesa.id/mengonlinekan-opensid/.

Sebagai informasi bagi pengguna, berikut ini didaftarkan fitur Rilis Premium yang akan digabung ke Rilis Umum yang akan datang. Perhatikan penomoran versi menggunakan format `dua-digit-tahun.dua-digit-bulan`. Jadi v21.07 adalah versi yg dirilis pada tanggal 1 Juli 2021.

## Rilis Selanjutnya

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

***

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

***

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

***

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

***

### Rilis Umum v23.07 = 22.12-premium
#### [22.12-premium]

Di rilis ini, versi 22.12-premium ditambahkan fitur untuk modul DTKS dan penambahan fitur kode isian anggota keluarga sesuai ID kepala keluarga. Rilis ini juga berisi penambahan fitur dan perbaikan lain yang diminta Komunitas SID.

Terima kasih pada @ruririzal yang terus berkontribusi.

#### Penambahan Fitur

1. [#5484](https://github.com/OpenSID/OpenSID/issues/5484) Penambahan fitur modul DTKS.
2. [#5823](https://github.com/OpenSID/OpenSID/issues/5823) Penambahan fitur pengaturan sebutan aparatur desa.
3. [#5524](https://github.com/OpenSID/OpenSID/issues/5524) Penambahan fitur kode isian anggota keluarga sesuai ID kepala keluarga.
4. [#5761](https://github.com/OpenSID/OpenSID/issues/5761) Penambahan surat TinyMCE - keterangan kurang mampu.
5. [#5760](https://github.com/OpenSID/OpenSID/issues/5760) Penambahan surat TinyMCE - keterangan beda identitas.
6. [#5939](https://github.com/OpenSID/OpenSID/issues/5939) Penambahan fitur pencarian menu.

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
42. [#5966](https://github.com/OpenSID/OpenSID/issues/5966) Perbaikan data rumah tangga yang hilang.
43. [#6008](https://github.com/OpenSID/OpenSID/issues/6008) Perbaikan kesalahan penulisan tempat tanggal lahir.
44. [#5983](https://github.com/OpenSID/OpenSID/issues/5983) Perbaikan input data ibu hamil form tanggal tidak harus required.
45. [#6019](https://github.com/OpenSID/OpenSID/issues/6019) Perbaikan tambah anggota rumah tangga & kepala rumah tangga.
46. [#6023](https://github.com/OpenSID/OpenSID/issues/6023) Perbaikan browse data import pada menu kependudukan.
47. [#1612](https://github.com/OpenSID/premium/issues/1612) Perbaikan penyebutan nama desa pada menu pengaturan modul & modul grup pengguna.
48. [#5988](https://github.com/OpenSID/OpenSID/issues/5988) Perbaikan tombol hapus pada surat perorangan.
49. [#6018](https://github.com/OpenSID/OpenSID/issues/6018) Perbaikan fitur kembalikan status log penduduk yang tidak berfungsi.
50. [#6017](https://github.com/OpenSID/OpenSID/issues/6017) Perbaikan buat cookies ID pengunjung pada menu anjungan dan kehadiran.
51. [#6027](https://github.com/OpenSID/OpenSID/issues/6027) Perbaikan text dan coding yang tidak di gunakan.
52. [#6028](https://github.com/OpenSID/OpenSID/issues/6028) Perbaikan bukti pembayaran yang tidak tampil.
53. [#6004](https://github.com/OpenSID/OpenSID/issues/6004) Perbaikan pendaftaran kerja yang sama tidak ada respon.
54. [#6001](https://github.com/OpenSID/OpenSID/issues/6001) Penyesuaian kata - kata SK menjadi Keputusan di buku administrasi desa.
55. [#1609](https://github.com/OpenSID/premium/issues/1609) Perbaikan paginasi yang tidak terpilih.
56. [#6030](https://github.com/OpenSID/OpenSID/issues/6030) Perbaikan pilih file hanya jenis .sql pada restore database.
57. [#5912](https://github.com/OpenSID/OpenSID/issues/5912) Perbaikan area hitam  pada gambar yang diupload.
58. [#6036](https://github.com/OpenSID/OpenSID/issues/6036) Perbaikan gagal impor bantuan.
59. [#6033](https://github.com/OpenSID/OpenSID/issues/6033) Perbaikan arsip pada akun sekdes & kades.
60. [#6041](https://github.com/OpenSID/OpenSID/issues/6041) Perbaikan judul program bantuan yang terlalu panjang agar tidak tumpang tindih.
61. [#5874](https://github.com/OpenSID/OpenSID/issues/5874) Penyesuaian tombol kembalikan data pada aksi ubah status dasar penduduk.
62. [#6040](https://github.com/OpenSID/OpenSID/issues/6040) Perbaikan pamong nama yang menggunakan gelar di layanan mandiri.
63. [#6045](https://github.com/OpenSID/OpenSID/issues/6045) Perbaikan tulisan wwww menjadi www.
64. [#6039](https://github.com/OpenSID/OpenSID/issues/6039) Perbaikan informasi publik peraturan desa.
65. [#6047](https://github.com/OpenSID/OpenSID/issues/6047) Perbaikan popup pada icon gear yang tidak dapat muncul sat di klik.
66. [#5984](https://github.com/OpenSID/OpenSID/issues/5984) Perbaikan input ganda data anak pada menu stunting kia & perbaikan pada pencarian data kia.
67. [#6044](https://github.com/OpenSID/OpenSID/issues/6044) Perbaikan backup sql dengan collaction nya ke "utf8mb4_unicode_ci" sehingga data backup tidak lengkap.

#### Perubahan Teknis

1. Hapus coding tidak digunakan.
2. BaseModel dan Observer.
3. Penyesuaian Pengaturan aplikasi.
4. Penambahan BaseEnum.
5. Pindahkan pengaturan font surat ke pengaturan aplikasi.
6. Run vendor/bin/php-cs-fixer fix --allow-risky=yes.
7. Refaktor pengiriman TrackSID menggunakan Guzzle.
8. Penambahan config nama aplikasi dan lemabaga.
9. Web Demo.
10. Validasi input get pada halaman publik.
11. Penyesuaian Token pada halaman versi demo.

### Rilis Umum v23.08 = 23.01-premium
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

### Rilis Umum v23.09 = 23.02-premium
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

### Rilis Umum v23.10 = 23.03-premium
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

