## T: Data Statistik 0 (Nol) baik di SID maupun Web, padahal data penduduk sudah sukses impor?

![error-statistik](https://user-images.githubusercontent.com/51182125/74586189-c18dff80-5017-11ea-881c-c501e5d34e0b.jpg)

**J:** Ini disebabkan data statistik tidak terbaca di database, lakukan:

1. Buat database baru
2. impor contoh data awal (untuk copy tabel penduduk_hidup, tweb_keluarga dan tweb_Penduduk)
3. kemudian, hapus tabel tabel penduduk_hidup, tweb_keluarga dan tweb_Penduduk (database yang biasa dipakai)
4. copy tabel penduduk_hidup, tweb_keluarga dan tweb_Penduduk dari database contoh data awal ke database yang anda gunakan.
5. coba impor ulang data penduduk

atau backup database lokal kemudian restore ke OpenSID Online
![error-statistik](https://user-images.githubusercontent.com/51182125/74588500-b6df6480-502f-11ea-91e1-d4cc3daf8032.jpg)