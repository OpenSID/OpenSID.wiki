## TANYA : Saat update dari 21.08-premium ke 21.09-premium, terjadi error sehinggan modul baru yakni modul lembaga desa tidak masuk.

## SOLUSI :<br>
Penyebab error migrasi :<br/>
**1. Karena adanya NIK ganda, krn di versi 21.09-premium terjadi penyesuaian mengenai NIK sementara yg sekarang di ubah dari 0 menjadi 0[kode-desa][digit-terakhir+1] dan dibuat uniq. Sehingga desa perlu mengecek database pada tabel `tweb_penduduk` pada kolom NIK untuk NIK yg ganda kemudian dihapus. Untuk mempermudah menemukan NIK yg ganda, silahkan dijalakan query berikut pada phpmyadmin atau tools lainnya:

```php
SELECT nik 
FROM tweb_penduduk 
GROUP BY nik 
HAVING(COUNT(nik) > 1)
```
atau yg lebih lengkap
```php
SELECT *
FROM tweb_penduduk
WHERE nik IN (SELECT nik FROM tweb_penduduk GROUP BY nik HAVING COUNT(nik) > 1)
```

**2. Karena migrasi menghapus file view verifikasi surat tdk berjalan sempurna. Untuk mnegatasinya bisa dengan menyesuaikan baris kode berikut:
```php
$hasil = $hasil && $this->migrasi_2021081851($hasil);
``` 
ubah menjadi <br/>
```php
// $hasil = $hasil && $this->migrasi_2021081851($hasil);
```

atau <br/>
```php
$file = LOKASI_ARSIP . '/' . str_replace('.rtf', '.php', $data->nama_surat);
if (file_exists($file))
``` 
ubah menjadi <br/>
```php
$file = LOKASI_ARSIP . '/' . str_replace('.rtf', '.php', $data->nama_surat);
if ($data->nama_surat && file_exists($file))
```

Tapi cara ini perlu dilakukan setiap ada update (jika belum ada perbaikan) krn tertimpa dengan yg baru sehingga tidak disarankan (hanya untuk pengguna yg menggunakan rilis v21.09-premium atau v21.09-premium-rev01). Agar tidak terjadi error tsb berulang2 setiap migrasi, silahkan update menggunakan v21.09-premium-rev02 atau di atasnya krn sudah diperbaiki di rilis tsb.

## TANYA : Saat update dari 21.08 atau dibawahnya ke 21.09-premium, terjadi error Seperti berikut:
![error](https://user-images.githubusercontent.com/57283157/133391774-0fe6c397-36e3-4cf6-bddc-f75eeb46928f.jpg)

## SOLUSI :<br>
Penyebab error:<br/>
Karena struktur table belum menyesuaikan dengan opensid premium, sedangkan di versi 21.09-premium migrasi tidak dijalankan otomatis jika pengguna tidak valid.
Untuk menyelesaikan kasus ini, silahkan update terlebih dahulu ke versi 21.08-premium, setelah struktur database sudah sesuai baru kemudian di update ke versi 21.09-premium (jangan lupa masukkan token pelanggan)

## TANYA : Saat update dari 21.11 atau dibawahnya ke 21.12-premium, error sbb : 
1. duplikat no_kk.
2. migrasi berhenti di premium_21.10 dgn erro sbb:
![error](https://user-images.githubusercontent.com/57283157/144234054-6119952d-7a15-4fc5-bdc7-d8650b337430.jpg)

3. migrasi berhenti di premium_21.10 dgn erro sbb:
![log](https://user-images.githubusercontent.com/57283157/144435555-9e304666-f3e5-4ad5-adcc-06293dc4d647.jpg)

## SOLUSI :<br>
Penyebab error:<br/>
1. Karena adanya no kk ganda pada tabel tweb_keluarga yang perlu di cek atau disesuaikan terlebih dahulu oleh pengguna sebelum melakukan migrasi.
Untuk mempermudah menemukan No_KK yg ganda, silahkan dijalakan query berikut pada phpmyadmin atau tools lainnya:

```php
SELECT *
FROM tweb_keluarga
WHERE no_kk IN (SELECT no_kk FROM tweb_keluarga GROUP BY no_kk HAVING COUNT(no_kk) > 1)
```

2. migrasi perlu disesuaikan
Silahkan extract dan ganti file berikut yang ada di folder donjo-app/models/migration. (jika belum ada versi rilis bug-fix/rev):
Perbaikan migrasi : https://github.com/OpenSID/OpenSID/files/7633738/migrations.zip

3. Karena ada no_kk yang panjangnya > 16 digit. Untuk mempermudah menemukan No_KK yg ganda, silahkan dijalakan query berikut pada phpmyadmin atau tools lainnya:

```php
 SELECT * FROM tweb_keluarga WHERE LENGTH(no_kk) > 16
```

## TANYA : Saat update dari 21.12-premium ke 22.01-premium, terjadi error saat ubah data penduduk.
```php
ERROR - 2022-01-02 13:12:24 --> Severity: error --> Exception: Call to undefined method Referensi_model::list_wajib_ktp() D:\OpenDesa\OpenSID\donjo-app\controllers\Penduduk.php 184
```

## SOLUSI :<br>
Jika pelaksana belum menyediakan rilis perbaikan (rev) bisa gunakan cara berikut ini : 
1. BUka folder `donjo-app/models/`
2. Ganti file Referensi_model.php dengan https://github.com/OpenSID/OpenSID/files/7798655/Referensi_model.zip