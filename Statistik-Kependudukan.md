## Statistik Kependudukan

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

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

## Laporan Kelompok Rentan

    Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?


