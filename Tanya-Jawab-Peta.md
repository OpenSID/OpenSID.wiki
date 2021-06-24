## T: Kenapa Map peta jadi kosong(blank) dan tidak bisa diubah sama sekali???

![error-map](https://user-images.githubusercontent.com/57283157/122218506-1a59fa80-cee1-11eb-9064-a1855b4d6f6c.png)

**J:** Ini disebabkan karena saat melakukan input data berupa lokasi wilayah (map area) pada identitas desa atau wilayah administratif terkadang tidak sengaja melakukan kesalahan penginputan atau salah saat melakukan impor data wilayah yg formatnya tidak sesuai ataupun lainnya. Dari kesalahan tsb, akan berakibat ke modul lain yang menggunakan wilayah yang ada di identitas desa dan wilayah administratif ikut bermasalah (blank).

**SOLUSI :**
**CARA MANUAL**
1. Cari terlebih dahulu map yang bermasalah tsb, biasanya ada pada map identitas desa atau wilayah administrasi.
2. Jika sudah ditemukan menemukan map yang bermasalah tsb :  
cara manual yg bisa dilakukan sekarang adalah dengan menghapus data wilayah (field path) yg bermasalah tsb., lakukan:
