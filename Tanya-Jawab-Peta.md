## T: Kenapa Map peta jadi kosong(blank) dan tidak bisa diubah sama sekali???

![error-map](https://user-images.githubusercontent.com/57283157/122218506-1a59fa80-cee1-11eb-9064-a1855b4d6f6c.png)

**J:** Ini disebabkan karena saat melakukan input data berupa lokasi wilayah (map area) pada identitas desa atau wilayah administratif terkadang tidak sengaja melakukan kesalahan penginputan atau salah saat melakukan impor data wilayah yg formatnya tidak sesuai ataupun lainnya. Dari kesalahan tsb, akan berakibat ke modul lain yang menggunakan wilayah yang ada di identitas desa dan wilayah administratif ikut bermasalah (blank).

**SOLUSI :**<br>
**1) CARA MANUAL (HAPUS DENGAN BUKA DATABASE)**
1. Cari terlebih dahulu map yang bermasalah tsb, biasanya ada pada map identitas desa atau wilayah administrasi.
2. Jika sudah ditemukan map yang bermasalah tsb.
3. Buka database website anda lewat phpmyadmin, heidisql atau tools lainnya. Dan buka tabel sesuai sumber masalahnya.
4. (a) Jika yang sumber masalah ada pada identitas desa,
> Contoh : 
> ![identitas desa](https://user-images.githubusercontent.com/57283157/123207355-d920a680-d4ef-11eb-8ee2-8d4fb8f95f19.png)
maka perlu dikosongkan adalah kolom `path` yg ada di tabel `config`
![tabel config](https://user-images.githubusercontent.com/57283157/123207570-2f8de500-d4f0-11eb-92d9-e3326c278788.png)

4. (b) Jika yang sumber masalah ada pada wilayah administratif,
> Contoh : 
> ![wilayah administratif](https://user-images.githubusercontent.com/57283157/123208069-01f56b80-d4f1-11eb-995a-b79658379bcd.png)
maka perlu dikosongkan adalah kolom `path` yg ada di tabel `tweb_wil_clusterdesa` berdasarkan wilayah tsb.
![tabel tweb_wil_clusterdesa](https://user-images.githubusercontent.com/57283157/123208050-fb66f400-d4f0-11eb-922a-d9ddae912248.png)

**2) CARA OTOMATIS (GUNAKAN TOMBOL JOSONGKAN PETA)**
Cara ini hanya berlaku pada versi OpenSID 21.06-premium-pasca atau versi di atasnya.
1. Cari terlebih dahulu map yang bermasalah tsb, biasanya ada pada map identitas desa atau wilayah administrasi.
2. Jika sudah ditemukan menemukan map yang bermasalah tsb, tekan tombol kosongkan.
![kosongkan maps](https://user-images.githubusercontent.com/57283157/123208498-c909c680-d4f1-11eb-8ce1-ae6ad4c79606.png)
3. Akan muncul dialog konfirmasi untuk mengosongkan map tsb, tekan ya untuk melanjutkan.
![konfirmasi kosongkan](https://user-images.githubusercontent.com/57283157/123208733-361d5c00-d4f2-11eb-95f6-22789faeae49.png)

**CATATAN:**
Kedua cara di atas digunakan untuk mengosongkan wilyah, sehingga wilayah yang sebelumnya sudah dibuat akan kembali kosong. Jika sudah melakukan pemetaan secara rinci pada identitas desa maupun wilayah administratif sebaiknya tidak dikosongkan, lebih baik diperbaiki scr manual dengan menyesuaikan format yg seharusnya.

Format Peta biasanya:
1. Untuk Peta Wilayah Desa dan Dusun menggunakan multipolygon (berlaku pada versi OpenSID 21.06-premium-pasca atau versi di atasnya):
> Contoh:
> `[[[[-0.xxxxxxxxxxxxxx,117.xxxxxxxxxxxxxx],[-0.xxxxxxxxxxxxxx,117.xxxxxxxxxxxxxx],[-0.xxxxxxxxxxxxxx,117.xxxxxxxxxxxxxx], [x.xxxxxxxxxxxxxx,x.xxxxxxxxxxxxxx]]]]`

2. Untuk Peta Wilayah RT, RW, dll menggunakan polygon:
> Contoh:
> `[[[-0.xxxxxxxxxxxxxx,117.xxxxxxxxxxxxxx],[-0.xxxxxxxxxxxxxx,117.xxxxxxxxxxxxxx],[-0.xxxxxxxxxxxxxx,117.xxxxxxxxxxxxxx], [x.xxxxxxxxxxxxxx,x.xxxxxxxxxxxxxx]]]`
