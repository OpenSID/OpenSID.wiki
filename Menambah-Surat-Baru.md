## Tabel Master Surat

Daftar surat yang disediakan oleh SID dapat dilihat di laman _Master Surat_. Pergi ke laman _Master Surat_, dengan men-klik _Cetak Surat > Master Surat_.

Apabila desa anda memerlukan jenis surat yang belum disediakan SID, anda dapat menambah jenis surat baru dengan menekan tombol _Tambah Surat Baru_.

[screen shot tombol Tambah Surat Baru]

## Form Surat Baru

Form isian untuk surat baru akan ditampilkan.

Isi _Kode Surat_ dengan kode yang unik, yang belum dipergunakan di tabel _Master Surat_.

Isi _Nama Layanan_ dengan nama surat yang juga harus unik, yang belum dipergunakan di tabel _Master Surat_.

Klik _Simpan_ untuk menyimpan surat baru itu.

[screen shot form surat baru]

## Menyesuaikan Surat Baru

Setelah disimpan, surat baru itu akan tampil di laman _Cetak Surat_.

[screen shot surat baru di laman cetak surat]

Penambahan surat baru juga menghasilkan unsur-unsur surat lainnya, mencakup:

1. Form untuk surat baru itu, misalnya <em>donjo-app/views/surat/form/surat_baru.php</em>
1. Template _Cetak_ untuk surat baru itu di folder <em>donjo-app/views/surat/print</em>, misalnya <em>donjo-app/views/print/print_surat_baru.php</em>
1. Template _Export Doc_ untuk surat baru itu di folder <em>surat</em>, misalnya <em>surat/surat_baru/surat_baru.rtf</em>

Setiap unsur surat tersebut di atas berisi contoh saja, dan perlu disesuaikan dengan isi dan penampilan yang diinginkan.

Untuk menyesuaikan template _Cetak_, ikuti [Panduan Mengubah Template Surat Cetak](Mengubah-Template-Surat-Cetak). Template yang disesuaikan akan tersimpan di folder _desa/surat/print_.

Untuk menyesuaikan template _Export Doc_, ikuti [Panduan Mengubah Template Surat Export Doc](Mengubah-Template-Surat-Export). Template yang disesuaikan akan tersimpan di folder _desa/surat/export_.

Pada saat ini (versi OpenSID v0.10), belum disediakan fitur untuk menyimpan penyesuaian form isian surat, misalnya <em>donjo-app/views/surat/form/surat_baru.php</em>, di folder _desa_. Dengan demikian, sementara ini, penyesuaian form isian surat ini tetap perlu disimpan di folder <em>donjo-app/views/surat/form</em>. Pada saat mengupgrade OpenSID ke versi baru, form isian baru ini perlu di-backup dulu supaya tidak tertimpa oleh file inti OpenSID yang baru.

Tugas untuk menyimpan penyesuaian form isian surat di folder _desa_ telah terdaftar di https://github.com/eddieridwan/OpenSID/issues/128 untuk dikerjakan oleh pegiat SID. 



