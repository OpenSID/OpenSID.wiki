##  Rilis Umum = (Rilis Premium - 6 Bulan)

Rilis Premium akan digabung ke Rilis Umum dengan jeda enam bulan setelah lunas. Yaitu Rilis Umum persis sama dengan Rilis Premium, hanya versi 6 bulan sebelumnya. 

Jadi kalau ingin memanfaatkan fitur baru lebih dulu, sebaiknya berlangganan Premium. Kalau sabar menunggu enam bulan, cukup gunakan Rilis Umum.

Tapi kalau ingin ikut membantu mengembangkan OpenSID, sebagai desa yg komit pada pemanfaatan SID, maka perlu berlangganan Premium. Dengan berlangganan Premium, desa anda akan membantu menjamin OpenSID terus dikembangkan. Informasi berlangganan Fitur Premium ada di https://opendesa.id/mengonlinekan-opensid/.

Sebagai informasi bagi pengguna, berikut ini didaftarkan fitur Rilis Premium yang akan digabung ke Rilis Umum yang akan datang. Perhatikan penomoran versi menggunakan format `dua-digit-tahun-dua-digit-bulan.0.0`. Jadi v2305.0.0 adalah versi yg dirilis pada tanggal 1 Mei 2023.

## Rilis Selanjutnya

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


***

### Rilis Umum v2403.0.0 = v2308.0.0-premium
#### [2308.0.0-premium]

Terima kasih pada @ruririzal dan @syahransaputra yang terus berkontribusi.

#### Penambahan Fitur

1. [#6783](https://github.com/OpenSID/OpenSID/issues/6783) Penambahan pengaturan dan tampilkan data orang tua.
2. [#5903](https://github.com/OpenSID/OpenSID/issues/5903) Penambahan surat TinyMCE keterangan beda identitas KIS.
3. [#6782](https://github.com/OpenSID/OpenSID/issues/6782) Penambahan kode isian perisitiwa kematian.
4. [#5771](https://github.com/OpenSID/OpenSID/issues/5771) Penambahan surat TinyMCE keterangan kematian.
5. [#6221](https://github.com/OpenSID/OpenSID/issues/6221) Penambahan surat TinyMCE keterangan untuk nikah warga non muslim.
6. [#6218](https://github.com/OpenSID/OpenSID/issues/6218) Penambahan surat TinyMCE keterangan penghasilan ibu.
7. [#6213](https://github.com/OpenSID/OpenSID/issues/6213) Penambahan surat TinyMCE keterangan izin orang tua/suami/istri.
8. [#5922](https://github.com/OpenSID/OpenSID/issues/5922) Penambahan surat TinyMCE keterangan domisili untuk non-warga.
9. [#6222](https://github.com/OpenSID/OpenSID/issues/6222) Penambahan surat TinyMCE kuasa.
10. [#5753](https://github.com/OpenSID/OpenSID/issues/5753) Penambahan surat TinyMCE pernyataan penguasaan fisik bidang tanah (SPORADIK).
11. [#6825](https://github.com/OpenSID/OpenSID/issues/6825) Penambahan detail data penduduk pada surat TinyMCE untuk kasus data dinamis.
12. [#6824](https://github.com/OpenSID/OpenSID/issues/6824) Penambahan kode isian surat TinyMCE untuk status penduduk hilang.
13. [#6823](https://github.com/OpenSID/OpenSID/issues/6823) Penambahan kode isian surat TinyMCE untuk status penduduk pindah.
14. [#6860](https://github.com/OpenSID/OpenSID/issues/6860) Penambahan pengaturan data pasangan TinyMCE.
15. [#6819](https://github.com/OpenSID/OpenSID/issues/6819) Penambahan lampiran f-1.03 surat TinyMCE.
16. [#6820](https://github.com/OpenSID/OpenSID/issues/6820) Penambahan lampiran f-1.08 surat TinyMCE.
17. [#6821](https://github.com/OpenSID/OpenSID/issues/6821) Penambahan lampiran f-1.25 surat TinyMCE.
18. [#6822](https://github.com/OpenSID/OpenSID/issues/6822) Penambahan lampiran f-1.27 surat TinyMCE.
19. [#6896](https://github.com/OpenSID/OpenSID/issues/6896) Sediakan daftar ceklis keluarga pindah untuk surat pindah.
20. [#5756](https://github.com/OpenSID/OpenSID/issues/5756) Penambahan surat TinyMCE keterangan pindah penduduk.
21. [#6845](https://github.com/OpenSID/OpenSID/issues/6845) Penambahan kode isian golongan darah.
22. [#6867](https://github.com/OpenSID/OpenSID/issues/6867) Penambahan kode isian surat TinyMCE untuk status penduduk lahir.
23. [#6879](https://github.com/OpenSID/OpenSID/issues/6879) Sediakan pilihan format lampiran dari input pengguna surat TinyMCE keterangan pindah penduduk.
24. [#5767](https://github.com/OpenSID/OpenSID/issues/5767) Penambahan surat TinyMCE Keterangan Kelahiran.
25. [#6902](https://github.com/OpenSID/OpenSID/issues/6902) Penambahan lampiran f-2.01 surat TinyMCE.
26. [#6857](https://github.com/OpenSID/OpenSID/issues/6857) Penambahan lampiran F-2.12 surat TinyMCE.
27. [#6220](https://github.com/OpenSID/OpenSID/issues/6220) Penambahan surat TinyMCE Keterangan Untuk Nikah.

#### Perbaikan BUG

1. [#6567](https://github.com/OpenSID/OpenSID/issues/6567) Perbaikan font bookman old style tidak bisa rata kiri-kanan.
2. [#6813](https://github.com/OpenSID/OpenSID/issues/6813) Perbaikan daftar pamong yang ditampilkan unik untuk pengaturan pengguna.
3. [#6817](https://github.com/OpenSID/OpenSID/issues/6817) Perbaikan menampilkan data anak pada saat input KIA.
4. [#6807](https://github.com/OpenSID/OpenSID/issues/6807) Perbaikan informasi kehadiran perangkat.
5. [#6850](https://github.com/OpenSID/OpenSID/issues/6850) Tidak bisa cetak lampiran yang menggunakan gambar.
6. [#6827](https://github.com/OpenSID/OpenSID/issues/6827) Perbaikan saat menambahkan kode/klasifikasi surat jika tidak tersedia pada daftar.
7. [#6838](https://github.com/OpenSID/OpenSID/issues/6838) Perbaikan ridirect stelah login dengan akses group home.
8. [#6849](https://github.com/OpenSID/OpenSID/issues/6849) Perbaikan template surat tinymce keterangan penghasilan ayah.
9. [#6815](https://github.com/OpenSID/OpenSID/issues/6815) Perbaikan sebutan pemerintah desa agar konsiten.
10. [#6840](https://github.com/OpenSID/OpenSID/issues/6840) Perbaikan pengaturan program DTKS.
11. [#6834](https://github.com/OpenSID/OpenSID/issues/6834) Perbaikan sebutan desa agar konsiten.
12. [#6835](https://github.com/OpenSID/OpenSID/issues/6835) Perbaikan sebutan dusun agar konsiten.
13. [#6833](https://github.com/OpenSID/OpenSID/issues/6833) Perbaikan sebutan kepala desa agar konsiten.
14. [#6862](https://github.com/OpenSID/OpenSID/issues/6862) Perbaikan pengaturan rentang waktu kehadiran keluar.
15. [#6873](https://github.com/OpenSID/OpenSID/issues/6873) Perbaikan pengecekan nama desa dengan karakter `/`, `(` dan `)`.
16. [#6842](https://github.com/OpenSID/OpenSID/issues/6842) Perbaikan ambil data surat dari aplikasi OpenDK jika token belum ada.
17. [#6863](https://github.com/OpenSID/OpenSID/issues/6863) Perbaikan validasi data keterangan pada data penduduk.
18. [#6839](https://github.com/OpenSID/OpenSID/issues/6839) Perbaikan hak akses grup pada modul.
19. [#6856](https://github.com/OpenSID/OpenSID/issues/6856) Perbaikan tidak bisa cetak surat TinyMCE yang menggunakan lampiran F-2.01.
20. [#6851](https://github.com/OpenSID/OpenSID/issues/6851) Perbaikan duplikasi url_id setiap kali cetak surat yang sama.
21. [#6870](https://github.com/OpenSID/OpenSID/issues/6870) Perbaikan input pada surat permohonan kk tidak muncul di lampiran F-1.15.
22. [#6871](https://github.com/OpenSID/OpenSID/issues/6871) Perbaikan input pada surat permohonan perubahan kk tidak muncul di lampiran F-1.16.
23. [#6876](https://github.com/OpenSID/OpenSID/issues/6876) Perbaikan data umur pada log penduduk.
24. [#6878](https://github.com/OpenSID/OpenSID/issues/6878) Perbaikan validasi ubah data modul.
25. [#6877](https://github.com/OpenSID/OpenSID/issues/6877) Perbaikan validasi proses simpan yang menggunakan tombol enter.
26. [#6889](https://github.com/OpenSID/OpenSID/issues/6889) Perbaikan tampilan datatables untuk jumlah kolom yang kurang.
27. [#6881](https://github.com/OpenSID/OpenSID/issues/6881) Perbaikan login dengan username terlalu panjang.
28. [#6888](https://github.com/OpenSID/OpenSID/issues/6888) Perbaikan detail data anggota keluarga yang tidak sesuai.
29. [#6886](https://github.com/OpenSID/OpenSID/issues/6886) Perbaikan tidak melakukan pembaruan urutan pengurus ketika ubah data.
30. [#6883](https://github.com/OpenSID/OpenSID/issues/6883) Perbaikan response gagal dari proses kirim ke OpenDK.
31. [#6890](https://github.com/OpenSID/OpenSID/issues/6890) Perbaikan notifikasi tabel jika data tidak ada.
32. [#6904](https://github.com/OpenSID/OpenSID/issues/6904) Perbaikan pencarian saat tambah/ubah data anggota peserta bantuan.
33. [#6885](https://github.com/OpenSID/OpenSID/issues/6885) Perbaikan hapus data penduduk ketika data sudah dinyatakan lengkap.
34. [#6900](https://github.com/OpenSID/OpenSID/issues/6900) Perbaikan penanda tangan lampiran F-1.15.
35. [#6887](https://github.com/OpenSID/OpenSID/issues/6887) Perbaikan notifikasi untuk NIK dan No KK yang kurang dari 16 digit.
36. [#6910](https://github.com/OpenSID/OpenSID/issues/6910) Perbaikan ambil rilis terbaru dari github jika terdapat batasan harian.
37. [#6912](https://github.com/OpenSID/OpenSID/issues/6912) Perbaikan menampilkan foto penduduk pada halaman pemetaan.

#### Perubahan Teknis

1. [#6744](https://github.com/OpenSID/OpenSID/issues/6744) Penambahan informasi query yang dihasilkan oleh eloquent pada develbar.
2. [#1918](https://github.com/OpenSID/premium/issues/1918) Refaktor query pada Analisis_kategori_model.php
3. [#1919](https://github.com/OpenSID/premium/issues/1919) Refaktor query pada Analisis_klasifikasi_model.php
4. [#1916](https://github.com/OpenSID/premium/issues/1916) Refaktor query pada Analisis_periode_model.php
5. [#6846](https://github.com/OpenSID/OpenSID/issues/6846) Penyesuian halaman periksa untuk OpenSID database gabungan.
6. [#2572](https://github.com/OpenSID/premium/issues/2572) Penyesuian sebutan kepala desa pada halaman maintenace.
7. [#6848](https://github.com/OpenSID/OpenSID/issues/6848) Penyesuian pasang baru melalui kode_desa melalui config.
8. [#6880](https://github.com/OpenSID/OpenSID/issues/6880) Penyesuaian form inputan email pada ganti email.
9. [#2600](https://github.com/OpenSID/premium/issues/2600) Penyesuaian migrasi perbaikan collation agar jalan terus diakhir migrasi.
10. [#6901](https://github.com/OpenSID/OpenSID/issues/6901) Penyesuaian struktur kolom tgl_agenda pada tabel agenda.
11. [#2639](https://github.com/OpenSID/premium/issues/2639) Penyesuaian struktur kolom yang menggunakan default urrent_timestamp() ON UPDATE current_timestamp() namun tidak sesuai kegunaannya.
12. [#6894](https://github.com/OpenSID/OpenSID/issues/6894) Penyesuaian pengiriman data ke pantau.
13. [#2573](https://github.com/OpenSID/premium/issues/2573) Penyesuaian tombol migrasi agar bisa melakukan migrasi ulang dari halaman admin.
14. [#6704](https://github.com/OpenSID/OpenSID/issues/6704) Penyesuaian grup akses modul bantuan, bagi menjadi 2 bagian yaitu program dan peserta.
15. [#6925](https://github.com/OpenSID/OpenSID/issues/6925) Penyesuaian kolom updated_by pada tabel tweb_keluarga bisa bernilai null.
16. [#2624](https://github.com/OpenSID/premium/issues/2624) Pembatasan akses file metode LFI (Local File Inclusion).
17. [#2625](https://github.com/OpenSID/premium/issues/2625) Pembatasan akses unggah file berbahaya melalui RFM.

***

### Rilis Umum v2304.0.0 = v2309.0.0-premium
#### [2309.0.0-premium]

Terima kasih pada @totoprayogo1916 yang terus berkontribusi.

### Penambahan Fitur
1. [#6618](https://github.com/OpenSID/OpenSID/issues/6618) Pemasangan aplikasi dengan wizard.

#### Perbaikan Bug
1. [#6882](https://github.com/OpenSID/OpenSID/issues/6882) Perbaikan luas peta tidak tampil mengikuti pengaturan pada modul pemetaan.
2. [#6957](https://github.com/OpenSID/OpenSID/issues/6957) Perbaikan daftar penduduk lepas saat menambah keluarga (kepala keluarga) baru dan anggota keluarga.
3. [#6793](https://github.com/OpenSID/OpenSID/issues/6793) Perbaikan gagal buat surat atau update surat.
4. [#6963](https://github.com/OpenSID/OpenSID/issues/6963) Perbaikan tambah data keluarga dari penduduk lepas.
5. [#6956](https://github.com/OpenSID/OpenSID/issues/6956) Perbaikan tanggal tidak valid pada tgl_cetak_ktp modul penduduk.
6. [#6955](https://github.com/OpenSID/OpenSID/issues/6955) Perbaikan form isian tinymce isian required.
7. [#6965](https://github.com/OpenSID/OpenSID/issues/6965) Perbaikan nama dusun pada pilih ketua dan anggota kelompok/lembaga.
8. [#6966](https://github.com/OpenSID/OpenSID/issues/6966) Perbaikan tautan teks berjalan.
9. [#6967](https://github.com/OpenSID/OpenSID/issues/6967) Perbaikan default data penduduk status lahir.
10. [#6962](https://github.com/OpenSID/OpenSID/issues/6962) Perbaikan pengisian lampiran F-1.01 menggunakan sesuai petunjuk pengisian.
11. [#6997](https://github.com/OpenSID/OpenSID/issues/6997) Perbaikan contoh data awal yang duplikasi dengan isian config_id null saat pemasangan baru.
12. [#6969](https://github.com/OpenSID/OpenSID/issues/6969) Perbaikan hubungan dalam keluarga penduduk jika ditambahkan melalui modul keluarga.
13. [#6999](https://github.com/OpenSID/OpenSID/issues/6999) Perbaikan pengecekan tanggal berakir dan versi aplikasi yang digunakan saat pemasangan awal.
14. [#6987](https://github.com/OpenSID/OpenSID/issues/6987) Perbaikan data keluarga yang masih menampilkan penduduk status selain hidup.
15. [#6979](https://github.com/OpenSID/OpenSID/issues/6979) Perbaikan kode isian orang tua pada surat tinymce.
16. [#6974](https://github.com/OpenSID/OpenSID/issues/6974) Perbaikan simpan data path kosong ([]) pada peta identitas desa.
17. [#7015](https://github.com/OpenSID/OpenSID/issues/7015) Perbaikan title dan popover tambah anggota kelompok/lembaga.
18. [#7014](https://github.com/OpenSID/OpenSID/issues/7014) Perbaikan tambah/ubah teks berjalan yang di tautkan ke artikel.
19. [#6995](https://github.com/OpenSID/OpenSID/issues/6995) Perbaikan halaman laporan aset yang dihapus.
20. [#6939](https://github.com/OpenSID/OpenSID/issues/6939) Perbaikan impor surat tinymce non-warga.
21. [#7012](https://github.com/OpenSID/OpenSID/issues/7012) Perbaikan penandatangan dengan nama dan jabatan yang panjang.
22. [#6968](https://github.com/OpenSID/OpenSID/issues/6968) Perbaikan lampiran F.2-01.
23. [#6972](https://github.com/OpenSID/OpenSID/issues/6972) Perbaikan alur restore folder desa.
24. [#6985](https://github.com/OpenSID/OpenSID/issues/6985) Perbaikan hak akses bersihkan data peserta bantuan.
25. [#7010](https://github.com/OpenSID/OpenSID/issues/7010) Perbaikan hapus kategori kelompok jika sudah terdaftar pada kelompok tertentu.
26. [#6911](https://github.com/OpenSID/OpenSID/issues/6911) Perbaikan tombol pada modul keluarga ukuran layar kecil.
27. [#6977](https://github.com/OpenSID/OpenSID/issues/6977) Perbaikan data produk tidak tampil pada lapak.
28. [#6989](https://github.com/OpenSID/OpenSID/issues/6989) Perbaikan detail produk jika gambar tidak tersedia pada admin.
29. [#7013](https://github.com/OpenSID/OpenSID/issues/7013) Perbaikan tombol detail peserta program bantuan.
30. [#7020](https://github.com/OpenSID/OpenSID/issues/7020) Perbaikan tombol kunci tidak bisa digunakan jika tombol tampilkan slider aktif.
31. [#7000](https://github.com/OpenSID/OpenSID/issues/7000) Perbaikan cetak surat layanan yang berstatus konsep.
32. [#7030](https://github.com/OpenSID/OpenSID/issues/7030) Perbaikan tautan statistik kelas sosial.
33. [#6988](https://github.com/OpenSID/OpenSID/issues/6988) Perbaikan urutan kepala desa dan sekretaris desa selalu diurutan pertama dan kedua.
34. [#6975](https://github.com/OpenSID/OpenSID/issues/6975) Perbaikan halaman periksa permohonan surat dari layanan mandiri.
35. [#6982](https://github.com/OpenSID/OpenSID/issues/6982) Perbaikan autocomplete pencarian penduduk tidak sesuai.
36. [#6986](https://github.com/OpenSID/OpenSID/issues/6986) Perbaikan input data manfaat, keterangan dan lokasi pembangunan lebih dari 100 karakter.
37. [#7032](https://github.com/OpenSID/OpenSID/issues/7032) Perbaikan daftar penduduk/keluarga pada tambah warga terdata pada suplemen.
38. [#7019](https://github.com/OpenSID/OpenSID/issues/7019) Perbaikan tombol headline dan slider artikel.
39. [#6983](https://github.com/OpenSID/OpenSID/issues/6983) Perbaikan pengaturan data lengkap untuk laporan.
40. [#7038](https://github.com/OpenSID/OpenSID/issues/7038) Perbaikan wajib isi pada sumber data utama surat TinymCE.
41. [#7028](https://github.com/OpenSID/OpenSID/issues/7028) Perbaikan pengurutan wilayah administratif.
42. [#7017](https://github.com/OpenSID/OpenSID/issues/7017) Perbaikan input buat key OpenDK.
43. [#7018](https://github.com/OpenSID/OpenSID/issues/7018) Perbaikan notifikasi saat melakukan verifikasi email pengguna.
44. [#7049](https://github.com/OpenSID/OpenSID/issues/7049) Perbaikan akses submodul stunting.
45. [#7047](https://github.com/OpenSID/OpenSID/issues/7047) Perbaikan migrasi hak akses modul.
46. [#7062](https://github.com/OpenSID/OpenSID/issues/7062) Perbaikan sitemap.xml sesuai format www.sitemaps.org.
47. [#7056](https://github.com/OpenSID/OpenSID/issues/7056) Perbaikan pengaturan TTE.
48. [#7024](https://github.com/OpenSID/OpenSID/issues/7024) Perbaikan cetak laporan kelompok/lembaga.
49. [#7070](https://github.com/OpenSID/OpenSID/issues/7070) Perbaikan penulisan telegram pada pengaturan aplikasi.
50. [#7011](https://github.com/OpenSID/OpenSID/issues/7011) Perbaikan format cetak statistik pengunjung website.
51. [#6971](https://github.com/OpenSID/OpenSID/issues/6971) Perbaikan hapus syarat surat ketika sudah digunakan pada surat.
52. [#7075](https://github.com/OpenSID/OpenSID/issues/7075) Perbaikan modul TTE desa dan kecamatan.
53. [#7002](https://github.com/OpenSID/OpenSID/issues/7002) Perbaikan validasi pembangunan.
54. [#7057](https://github.com/OpenSID/OpenSID/issues/7057) Perbaikan tampilan dan akses halaman acak data.
55. [#7029](https://github.com/OpenSID/OpenSID/issues/7029) Perbaikan validasi judul artikel.
56. [#7009](https://github.com/OpenSID/OpenSID/issues/7009) Perbaikan validasi unik pada nomor anggota suatu kelompok/lembaga.


#### Perubahan Teknis
1. [#2727](https://github.com/OpenSID/premium/issues/2727) Penyesuaian library layanan pelanggan premium.
2. [#7001](https://github.com/OpenSID/OpenSID/issues/7001) Penyesuaian tombol dan link agar tidak duplikasi pada modul suplemen.
3. [#6976](https://github.com/OpenSID/OpenSID/issues/6976) Perbaikan data rentang waktu yang terisi kosong.
4. [#2752](https://github.com/OpenSID/premium/issues/2752) Penyesuaian kategori openkab untuk pengaturan aplikasi database gabungan.
5. [#2753](https://github.com/OpenSID/premium/issues/2753) Penyesuaian pertijau surat TinyMCE.
6. [#7064](https://github.com/OpenSID/OpenSID/issues/7064) Penyesuaian direktori dari bot (crawl).
7. [#2842](https://github.com/OpenSID/premium/issues/2842) Penyesuaian librari data_publik yang tidak digunakan pada web IDM.


#### Peningkatan Keamanan
1. [#2661](https://github.com/OpenSID/premium/issues/2661) Penyesuaian konfigurasi security headers.
2. [#2677](https://github.com/OpenSID/premium/issues/2677) Pembatasan ubah permission file dan folder melalui RFM.
3. [#2634](https://github.com/OpenSID/premium/issues/2634) Pembatasan karakter pada input get halaman pengaduan dan lapak.
3. [#2681](https://github.com/OpenSID/premium/issues/2681) Pembatasan karakter pada input post halaman admin lapak.
4. [#2684](https://github.com/OpenSID/premium/issues/2684) Pembatasan karakter pada input post halaman admin inventaris tanah.
5. [#2686](https://github.com/OpenSID/premium/issues/2686) Pembatasan karakter pada input post halaman admin pembangunan.
6. [#2685](https://github.com/OpenSID/premium/issues/2685) Pembatasan karakter pada input post halaman admin keuangan manual.
7. [#2682](https://github.com/OpenSID/premium/issues/2682) Pembatasan karakter pada input post halaman kirim permohonan surat layanan mandiri web.
8. [#2687](https://github.com/OpenSID/premium/issues/2687) Pembatasan karakter pada input post halaman informasi publik admin.
9. [#2683](https://github.com/OpenSID/premium/issues/2683) Pembatasan karakter pada input post halaman artikel admin.
10. [#2688](https://github.com/OpenSID/premium/issues/2688) Pembatasan karakter pada input post halaman artikel widget.
11. [#2631](https://github.com/OpenSID/premium/issues/2631) Pembatasan hapus dokumen pada halaman dokumen layanan mandiri web.
12. [#2678](https://github.com/OpenSID/premium/issues/2678) Pembatasan tambah/ubah/hapus berkas/folder pada RFM sesuai hak akses modul yang diberikan.
13. [#2662](https://github.com/OpenSID/premium/issues/2662) Penyesuaian konfigurasi trusted host.
14. [#2663](https://github.com/OpenSID/premium/issues/2663) Pembatasan spesifik php info hanya untuk super admin.
15. [#2746](https://github.com/OpenSID/premium/issues/2746) Perbaikan uggah dokumen pada laporan penduduk.
16. [#2747](https://github.com/OpenSID/premium/issues/2747) Perbaikan uggah dokumen pada laporan apbdes.
17. [#2633](https://github.com/OpenSID/premium/issues/2633) Pembatasan pengiriman pesan pada layanan mandiri web dengan durasi 60 detik.
18. [#2560](https://github.com/OpenSID/premium/issues/2560) Pembaruan librari captcha.

***

### Rilis Umum v2305.0.0 = v2310.0.0-premium
#### [2310.0.0-premium]


Terima kasih pada @ghozysamudra, @guangrei dan @arifpriadi baru mulai berkontribusi.

#### Penambahan Fitur
1. [#6884](https://github.com/OpenSID/OpenSID/issues/6884) Penambahan fitur pengurutan kode isian TinyMCE.
2. [#6285](https://github.com/OpenSID/OpenSID/issues/6285) Penambahan kode isian foto penduduk untuk surat TinyMCE.
3. [#7042](https://github.com/OpenSID/OpenSID/issues/7042) Penambahan pengaturan header surat TinyMCE untuk halaman utama saja.
4. [#7094](https://github.com/OpenSID/OpenSID/issues/7094) Penambahan pengaturan untuk kode isian surat TinyMCE dengan data null (kosong).
5. [#7132](https://github.com/OpenSID/OpenSID/issues/7132) Penambahan notifikasi telegram pada surat TinyMCE yang menggunakan TTE.
6. [#5026](https://github.com/OpenSID/OpenSID/issues/5026) Penambahan tools fullscreen pada wilayah peta.
7. [#7031](https://github.com/OpenSID/OpenSID/issues/7031) Penambahan slug pada halaman web statistik.

#### Perbaikan Bug
1. [#7073](https://github.com/OpenSID/OpenSID/issues/7073) Menampilkan nomor surat ketika memeriksa surat permohonan.
2. [#7078](https://github.com/OpenSID/OpenSID/issues/7078) Perbaikan daftar jabatan yang ditampilkan saat disposisi surat masuk.
3. [#7058](https://github.com/OpenSID/OpenSID/issues/7058) Perbaikan modul yang selalu bisa di akses.
4. [#6984](https://github.com/OpenSID/OpenSID/issues/6984) Perbaikan pencatatan laporan bulanan.
5. [#7083](https://github.com/OpenSID/OpenSID/issues/7083) Perbaikan notifikasi web pengaduan.
6. [#7076](https://github.com/OpenSID/OpenSID/issues/7076) Perbaikan tambah / ubah data teks berjalan.
7. [#7097](https://github.com/OpenSID/OpenSID/issues/7097) Perbaikan pilihan sumber data dinamis saat melakukan cetak surat TinyMCE.
8. [#7093](https://github.com/OpenSID/OpenSID/issues/7093) Perbaikan hak akses modul bantuan.
9. [#7103](https://github.com/OpenSID/OpenSID/issues/7103) Perbaikan headline dan slider website.
10. [#6996](https://github.com/OpenSID/OpenSID/issues/6996) Perbaikan luas wilayah pada halaman peta.
11. [#7127](https://github.com/OpenSID/OpenSID/issues/7127) Perbaikan fungsi tambah kode isian pada data dinamis TinyMCE.
12. [#7106](https://github.com/OpenSID/OpenSID/issues/7106) Perbaikan kode isian ayah dan ibu untuk pengaturan dan cetak surat TinyMCE.
13. [#7123](https://github.com/OpenSID/OpenSID/issues/7123) Perbaikan akses impor data penduduk berdasarkan pengaturan data lengkap.
14. [#7126](https://github.com/OpenSID/OpenSID/issues/7126) Perbaikan hari pada surat keterangan lahir.
15. [#7112](https://github.com/OpenSID/OpenSID/issues/7112) Perbaikan ukuran font surat nikah N1-N5.
16. [#7122](https://github.com/OpenSID/OpenSID/issues/7122) Perbaikan sumber url feed agar bisa disesuaikan.
17. [#7098](https://github.com/OpenSID/OpenSID/issues/7098) Perbaikan pratinjau surat Keterangan Pergi Kawin TinyMCE.
18. [#7125](https://github.com/OpenSID/OpenSID/issues/7125) Perbaikan data anak ke- pada lampiran Surat Keterangan Kelahiran TinyMCE.
19. [#7115](https://github.com/OpenSID/OpenSID/issues/7115) Perbaikan periksa permohonan surat yang memiliki persyaratan.
20. [#7120](https://github.com/OpenSID/OpenSID/issues/7120) Perbaikan urut data pemerintah desa tanpa kades atau sekdes.
21. [#6990](https://github.com/OpenSID/OpenSID/issues/6990) Perbaikan pratinjau surat Keterangan Beda Identitas KIS TinyMCE.
22. [#7131](https://github.com/OpenSID/OpenSID/issues/7131) Perbaikan redaksi berita kepala desa menjadi berita desa atau sesuai dengan pengaturan aplikasi.
23. [#7133](https://github.com/OpenSID/OpenSID/issues/7133) Perbaikan tombol batal pada form pengaturan surat.
24. [#7113](https://github.com/OpenSID/OpenSID/issues/7113) Perbaikan validasi isian artikel.
25. [#7135](https://github.com/OpenSID/OpenSID/issues/7135) Perbaikan fungsi reset form untuk inputan select2 pada form modul pengurus.
26. [#7137](https://github.com/OpenSID/OpenSID/issues/7137) Perbaikan kategori pada pengaturan anjungan mandiri.
27. [#7136](https://github.com/OpenSID/OpenSID/issues/7136) Perbaikan modul buku inventaris dan kekayaan desa.
28. [#7134](https://github.com/OpenSID/OpenSID/issues/7134) Perbaikan validasi pada tampilan untuk element select2.

#### Penyesuaian Teknis
1. [#2870](https://github.com/OpenSID/premium/issues/2870) Penyesuaian load database setelah penambahan wizard installer.
2. [#6935](https://github.com/OpenSID/OpenSID/issues/6935) Penyesuaian informasi jenis surat yang ditampilkan pada pencarian cetak surat.
3. [#7096](https://github.com/OpenSID/OpenSID/issues/7096) Penyesuaian jenis format pengisian pada kode isian surat TinyMCE menggunakan bahasa indonesia.
4. [#2897](https://github.com/OpenSID/premium/issues/2897) Sederhanakan fungsi pada surat master.
5. [#2907](https://github.com/OpenSID/premium/issues/2907) Penyesuaian wizard instalasi tetap bisa menggunakan instalasi otomatis.
6. [#7099](https://github.com/OpenSID/OpenSID/issues/7099) Penyesuaian aktif/nonaktifkan pengaturan telegram.
7. [#7142](https://github.com/OpenSID/OpenSID/issues/7142) Penyesuaian sumber data hari libur nasional.


#### Peningkatan Keamanan
1. [#2917](https://github.com/OpenSID/premium/issues/2917) Pembatasan input terhadap serangan xss pada modul pengaduan admin.