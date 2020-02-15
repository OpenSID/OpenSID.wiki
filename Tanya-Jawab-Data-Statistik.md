## T: Data statistik 0 baik diSID ataupun Web padahal data penduduk sudah berhasil impor?
![error-statistik](https://user-images.githubusercontent.com/51182125/74586189-c18dff80-5017-11ea-881c-c501e5d34e0b.jpg)

**J:** penyebabnya karena data statistik di terbaca, lakukan:
Backup database local lalu restore di Opensid online atau

1. impor contoh data awal (untuk copy tabel penduduk_hidup, tweb_keluarga dan tweb_Penduduk)
2. kemudian, hapus tabel tabel penduduk_hidup, tweb_keluarga dan tweb_Penduduk (database yang biasa dipakai)
3. copy tabel penduduk_hidup, tweb_keluarga dan tweb_Penduduk dari database contoh data awal ke database yang anda gunakan.
4. coba impor ulang data penduduk