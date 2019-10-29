# Transparansi Tema Hakadewa
Pada tema Hakadewa, terdapat widget Transparansi Tema yang akan ditampilkan secara otomatis saat Anda menggunakan tema Hakadewa.

## Cara Pemasangan
Ubah tema dari `default` ke `hakadewa`. Cara melakukan penggantian tema adalah sebagai berikut.
1. Buka menu Konfigurasi Aplikasi di `Admin > Pengaturan > Aplikasi`. Untuk lebih lengkapnya tentang konfigurasi aplikasi bisa dilihat di [sini](https://github.com/OpenSID/OpenSID/wiki/Panduan-Konfigurasi-Aplikasi).
2. Pada bagian `website_title`, ganti `default` ke `hakadewa`.

## Cara Kustomisasi
### Menyembunyikan Tema
1. Buka `desa/css/hakadewa/desa-web.css`
2. Ubah styling pada `#transparansi-footer` menjadi `display: none` untuk menyembunyikannya.

### Menampilkan Kembali Tema
1. Buka `desa/css/hakadewa/desa-web.css`
2. Ubah styling pada `#transparansi-footer` menjadi `display: block` untuk menampilkannya.