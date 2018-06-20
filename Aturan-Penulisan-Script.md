Semua penambahan atau perubahan pada script PHP pada OpenSID harus mengikuti aturan yang diuraikan berikut ini.

Ikuti aturan seperti dijelaskan di daftar tautan berikut. Di mana ada perbedaan gunakan aturan sesuai urutan tautan, kecuali ditentukan di bagian _Contoh dan Penjelasan_. Yaitu, aturan di bagian _Contoh dan Penjelasan_ selalu diutamakan.

1. [Codeigniter PHP Style Guide](https://www.codeigniter.com/user_guide/general/styleguide.html)
2. [PSR-1](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md)
3. [PSR-2](https://www.php-fig.org/psr/psr-2/)

Khusus untuk views, ikuti [aturan penulisan script untuk views](http://platesphp.com/v3/templates/syntax/).

## Contoh dan Penjelasan 

### Indentasi

Indentasi gunakan _tab_ (bukan spasi) dengan _tab-width_ = 2.

Pada script editor, selalu gunakan setting untuk menghapus spasi setelah akhir _statement_ (_trailing spaces_), pada waktu menyimpan berkas.

### Penamaan method 

Nama method harus seluruhnya terdiri dari huruf kecil dan menunjukkan fungsinya secara jelas, sebaiknya menggunakan kata kerja. Kalau berisi beberapa kata, hubungkan menggunakan _underscore_ (_). 

Jangan gunakan prefix _underscore_(_), termasuk jangan membubuhi _underscore_ sebelum nama method yang bersifat _private_. Melainkan selalu gunakan deklarasi _private_ atau _public_ pada setiap method untuk menunjukkan status <em>visibility</em>-nya.

Contoh:

`public function get_log_status_dasar()`


### Penamaan variabel

Nama variabel harus seluruhnya terdiri dari huruf kecil dan menunjukkan fungsinya secara jelas. Kalau berisi beberapa kata, hubungkan menggunakan _underscore_ (_). 

Contoh:

`penolong_kelahiran`

### Penggunaan kurung kurawal

Mengikuti Codeigniter PHP Style Guide, kurung kurawal untuk fungsi dan struktur kontrol diletakkan di baris tersendiri, seperti contoh berikut:
```
function foo($bar)
{
        // ...
}

foreach ($arr as $key => $val)
{
        // ...
}

if ($foo == $bar)
{
        // ...
}
else
{
        // ...
}
```
## Aturan UX

### Tautan ke situs eksternal

Tautan ke URL eksternal (di luar aplikasi OpenSID) sebaiknya membuka tab browser baru (gunakan `target='_blank'`) dan tidak menggantikan/menutup halaman berisi tautan tersebut.

### Judul tombol form isian

Gunakan judul tombol di form isian sebagai berikut, dan letakkan semuanya di bagian bawah form:

* "Kembali" untuk tombol keluar dari form isian tanpa menyimpan data
* "Batal" untuk tombol mengembalikan perubahan isian data menjadi seperti semula
* "Simpan" untuk tombol menyimpan perubahan isian data