## Statistik Kependudukan

### Menampilkan Statistik Kependudukan

Pada tab Statistik Kependudukan terdiri dari 3 item tampilan statistik, yaitu Statistik Keluarga, Statistik Penduduk, dan Statistik Program Bantuan.

Silakan memilih data statistik yang ingin ditampilkan seperti tampak pada gambar di bawah.

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

<img src="https://cloud.githubusercontent.com/assets/249563/21009119/9bbe2e00-bd77-11e6-9b23-300cb11e93af.jpg" width="80%">

### Tampilkan/Sembunyikan Kelompok Statistik

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

### Tampilkan Laporan Statistik

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

**Cetak Laporan Statistik**

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

**Unduh Laporan Statistik**

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

**Tampilkan Grafik Batang**

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

**Tampilkan Grafik Pie Chart**

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

### Tampilkan Penduduk Pada Laporan Statistik

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

<img src="https://cloud.githubusercontent.com/assets/249563/21139884/a5101e66-c167-11e6-9205-ca87079393a1.jpg" width="80%">

### Tampilkan Daftar Peserta Program Bantuan

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

<img src="https://cloud.githubusercontent.com/assets/249563/21139885/a5153964-c167-11e6-836f-b6f4295d7e25.jpg" width="80%">

## Laporan Kependudukan Bulanan

Jumlah _Keluarga_ yang ditampilkan akan tergantung kapan fitur penampilan jumlah keluarga di-unduh (yaitu upgrade ke v1.1). Karena jumlah _Keluarga Baru_ dan _Keluarga Pindah_ tercatat pada saat keluarga ditambah atau dihapus, maka apabila penambahan/penghapusan keluarga telah dilakukan sebelum upgrade ke v1.1, perubahan keluarga tersebut tidak akan terhitung.

Sedangkan jumlah _awal bulan_ dan _akhir bulan_ dicatat setiap kali menjalankan laporan bulanan berdasarkan data di tabel penduduk.

Jadi untuk bulan pertama setelah upgrade ke OpenSID v1.1, hasilnya mungkin tidak menampilkan semua perubahan keluarga yang terjadi di bulan itu. Untuk bulan-bulan berikutnya, karena tambah/hapus keluarga tercatat, jumlah perubahan keluarga akan ikut tampil.

**Perhatian.**
>>>
Jumlah _awal bulan_ yang ditampilkan juga bisa tidak akurat, apabila _laporan bulanan_ tidak dilakukan pada akhir bulan yang lalu. Misalnya:
- pencetakan laporan bulanan dilakukan pada tanggal 25 Agustus
- pada tgl 26 Agustus, ada penduduk yang pindah/mati/hilang
>>>
Dalam hal ini, pada bulan berikutnya, September, jumlah _awal bulan_ untuk Agustus akan selisih 1 (satu) dari yang sebenarnya, karena pencatatan jumlah penduduk untuk bulan itu tercatat pada tgl 25 Agustus.

Sayangnya ini adalah karena keterbatasan teknik yang diterapkan, yaitu pencatatan jumlah penduduk dilakukan pada waktu pengguna menampilkan laporan bulanan. Untuk mengubah ini, agar dihitung secara otomatis oleh sistem pada tanggal tertentu (misalnya akhir bulan), memerlukan perangkat teknis tambahan.

Sementara itu, pengguna harus rajin untuk menjalankan laporan bulanan pada hari terakhir setiap bulan.

### Catatan jumlah keluarga
| Baris laporan | Keterangan |
|------|-------|
|Awal bulan | Diambil dari jumlah penduduk dan keluarga yang direkam setiap kali pengguna login ke modul Admin dan setiap kali menjalankan laporan kependudukan bulanan |
|Keluarga baru | Dihitung dari entri log_keluarga yang direkam setiap kali menambah kepala keluarga baru (tombol _Tambah Data Baru_) atau membuat keluarga baru dari penduduk lepas (tombol _Tambah Data_) di laman Keluarga. <br><br>**Perhatian**. Keluarga yang diimpor tidak dihitung. Impor penduduk seharusnya hanya dilakukan pada saat pertama kali menyiapkan data penduduk awal.
|Kematian|Dihitung dari log_penduduk yang direkam setiap kali status dasar seorang penduduk diubah menjadi mati. Jumlah dari kepala keluarga yang direkam di log_penduduk. |
|Pendatang|Tidak berlaku bagi keluarga|
|Pindah|Dihitung dari log_penduduk yang direkam setiap kali status dasar seorang penduduk diubah menjadi pindah. Jumlah dari kepala keluarga yang direkam di log_penduduk. |
|Hilang|Dihitung dari log_penduduk yang direkam setiap kali status dasar seorang penduduk diubah menjadi hilang. Jumlah dari kepala keluarga yang direkam di log_penduduk. |
|Akhir bulan| Diambil dari jumlah penduduk dan keluarga yang direkam setiap kali pengguna login ke modul Admin dan setiap kali menjalankan laporan kependudukan bulanan|
## Laporan Kelompok Rentan

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?


