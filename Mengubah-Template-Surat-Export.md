## Surat Export

Pada laman _Cetak Surat_ di modul Administrasi, disediakan tombol untuk mengunduh suatu surat, misalnya Surat Keterangan.

<img src="https://cloud.githubusercontent.com/assets/249563/17357501/77658784-598f-11e6-9e20-d64b8fd8cb61.jpg" width="80%">

Isi dan penampilan surat itu ditentukan oleh template yang disediakan oleh SID untuk surat tersebut. Semua template surat Export dikelola di laman _Master Surat_. Di laman ini, anda dapat mengunduh template suatu surat agar bisa diubah, dan dapat mengunggah suatu template untuk menggantikan template sebelumnya.

<img src="https://cloud.githubusercontent.com/assets/249563/17357502/776783e0-598f-11e6-8904-d436f4db3567.jpg" width="80%">

## Mengubah template

Untuk mengubah template suatu surat, ikuti langkah-langkah berikut:

1. Di laman _Master Surat_, temukan surat yang akan diubah.
1. Unduh template surat itu dengan menekan tombol _Download_. Template akan diunduh dalam format .rtf.
1. Ubah template yang sudah diunduh mempergunakan editor .rtf, seperti _Microsoft Word_. Untuk petunjuk menyunting template, harap lihat di bawah.
1. Setelah diubah, unggah template tersebut melalui laman _Master Surat_ dengan menekan tombol _Upload_ untuk surat yang bersangkutan. Setelah diunggah, template baru itu akan menggantikan template sebelumnya. Pencetakan selanjutnya untuk surat itu akan mempergunakan template baru itu.

Semua file template surat export yang telah diubah disimpan di server di folder _desa/surat/export_. Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

## Menyunting template surat export

Di template surat, data SID bisa dimasukkan melalui kode khusus, seperti '_[nomor_surat]_'. Pada waktu mencetak surat, kode isian yang ada di template akan digantikan dengan data sesuai dengan kodenya. Misalnya '_[nomor_surat]_' akan diganti dengan nomor surat yang diisi pada form input surat.

<img src="https://cloud.githubusercontent.com/assets/249563/17357500/7762f19a-598f-11e6-8193-9a44c6459f32.jpg" width="80%">

Daftar kode isian yang dapat dipergunakan di template surat manapun ada di [[Kode-Isian-Template-Surat]]. Kode isian khusus untuk suatu format surat tertentu dapat ditampilkan dengan menekan tombol seperti terlihat di gambar berikut.

<img width="80%" alt="kode-isian-surat" src="https://user-images.githubusercontent.com/249563/33538376-26c5b446-d915-11e7-8f8c-45b2ed86689c.png">

## Mengubah Logo Pada Template Surat
Di surat desa biasanya kita mencantumkan juga logo desa. Di template surat yang sudah biasanya sudah ada gambar rumah dan untuk mengganti gambar tersebut dengan logo desa masing-masing kita tinggal klik kanan di gambar > _Change Picture_ > Pilih Logo desa > _Insert_.

<img src="https://cloud.githubusercontent.com/assets/20512335/21547540/b4f141e0-ce21-11e6-8117-7eeb73f57ceb.jpg" width="80%">

## Membuat Template Baru

Pada daftar surat di laman _Master Surat_, surat yang tidak menampilkan tombol _Download_ menandakan bahwa surat tersebut belum disediakan template oleh SID. Anda dapat membuat template sendiri untuk surat tersebut, dengan mengikuti langkah-langkah berikut:

1. Unduh contoh template (mana saja), mengikuti langkah yang dijelaskan di atas.
1. Ubah template yang sudah diunduh itu sesuai dengan kebutuhan surat baru yang belum memiliki template itu. Panduan menyunting template surat export bisa dilihat di atas.
1. Unggah template baru itu dengan menekan tombol _Upload_ pada surat yang belum memiliki template itu. Setelah diunggah, pencetakan selanjutnya untuk surat itu akan mempergunakan template baru itu. Tombol _Download_ akan tampil sekarang untuk surat itu, dan dapat dipakai untuk mengunduh template itu lagi, apabila diperlukan.