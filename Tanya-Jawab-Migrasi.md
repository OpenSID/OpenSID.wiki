## TANYA : Saat update dari 21.08-premium ke 21.09-premium, terjadi error sehinggan modul baru yakni modul lembaga desa tidak masuk.

## SOLUSI :<br>
Penyebab error migrasi :<br/>
**1. Karena adanya NIK ganda, krn di versi 21.09-premium terjadi penyesuaian mengenai NIK sementara yg sekarang di ubah dari 0 menjadi 0[kode-desa][digit-terakhir+1] dan dibuat uniq. Sehingga desa perlu mengecek database pada tabel `tweb_penduduk` pada kolom NIK untuk NIK yg ganda kemudian dihapus. Untuk mempermudah menemukan NIK yg ganda, silahkan dijalakan query berikut pada phpmyadmin atau tools lainnya:

```
SELECT nik 
FROM tweb_penduduk 
GROUP BY nik 
HAVING(COUNT(nik) > 1)
```

**2. Karena migrasi menghapus file view verifikasi surat tdk berjalan sempurna. Untuk mnegatasinya bisa dengan menyesuaikan baris kode berikut:
```
$hasil = $hasil && $this->migrasi_2021081851($hasil);
``` 
ubah menjadi
```
// $hasil = $hasil && $this->migrasi_2021081851($hasil);
```

atau
``
$file = LOKASI_ARSIP . '/' . str_replace('.rtf', '.php', $data->nama_surat);
if (file_exists($file))
``` 
ubah menjadi
```
$file = LOKASI_ARSIP . '/' . str_replace('.rtf', '.php', $data->nama_surat);
if ($data->nama_surat && file_exists($file))
```

Tapi cara ini perlu dilakukan setiap ada update (jika beum ada perbaikan) krn tertimpa dengan yg baru sehingga tidak disarankan (hanya untuk pengguna yg menggunakan rilis v21.09-premium atau v21.09-premium-rev01). Agar tidak terjadi error tsb berulang2 setiap migrasi, silahkan update menggunakan v21.09-premium-rev02 atau di atasnya krn sudah diperbaiki di rilis tsb.