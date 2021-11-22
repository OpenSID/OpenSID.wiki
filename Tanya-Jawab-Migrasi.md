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