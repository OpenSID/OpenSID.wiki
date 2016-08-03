## Surat Export

Pada laman _Cetak Surat_ di modul Administrasi, disediakan tombol untuk mengunduh suatu surat, misalnya Surat Keterangan.

[screen shot Cetak Surat]

Isi dan penampilan surat itu ditentukan oleh template yang disediakan oleh SID untuk surat tersebut. Semua template surat Export dikelola di laman _Master Surat_. Di laman ini, anda dapat mengunduh template suatu surat agar bisa diubah, dan dapat mengunggah suatu template untuk menggantikan template sebelumnya.

[screen shot Master Surat]

## Mengubah template

Untuk mengubah template suatu surat, ikuti langkah-langkah berikut:

1. Di laman _Master Surat_, temukan surat yang akan diubah.
1. Unduh template surat itu dengan menekan tombol _Download_. Template akan diunduh dalam format .rtf.
1. Ubah template yang sudah diunduh mempergunakan editor .rtf, seperti _Microsoft Word_. Untuk petunjuk menyunting template, harap lihat di bawah.
1. Setelah diubah, unggah template tersebut melalui laman _Master Surat_ dengan menekan tombol _Upload_ untuk surat yang bersangkutan. Setelah diunggah, template baru itu akan menggantikan template sebelumnya. Pencetakan selanjutnya untuk surat itu akan mempergunakan template baru itu.

Semua file template surat export yang telah diubah disimpan di server di folder _desa/surat/export_. Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

## Menyunting template surat export

Di template surat, data SID bisa dimasukkan melalui kode khusus, seperti '_[nomor_surat]_'. Pada waktu mencetak surat, kode isian yang ada di template akan digantikan dengan data sesuai dengan kodenya. Misalnya '_[nomor_surat]_' akan diganti dengan nomor surat yang diisi pada form input surat.

Daftar kode isian yang dapat dipergunakan ada di [[Kode-Isian-Template-Surat]].

[screen shot contoh menyunting template RTF]

## Membuat Template Baru

Pada daftar surat di laman _Master Surat_, surat yang tidak menampilkan tombol _Download_ menandakan bahwa surat tersebut belum disediakan template oleh SID. Anda dapat membuat template sendiri untuk surat tersebut, dengan mengikuti langkah-langkah berikut:

1. Unduh contoh template (mana saja), mengikuti langkah yang dijelaskan di atas.
1. Ubah template yang sudah diunduh itu sesuai dengan kebutuhan surat baru yang belum memiliki template itu. Panduan menyunting template surat export bisa dilihat di atas.
1. Unggah template baru itu dengan menekan tombol _Upload_ pada surat yang belum memiliki template itu. Setelah diunggah, pencetakan selanjutnya untuk surat itu akan mempergunakan template baru itu. Tombol _Download_ akan tampil sekarang untuk surat itu, dan dapat dipakai untuk mengunduh template itu lagi, apabila diperlukan.