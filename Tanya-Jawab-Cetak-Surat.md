### T: Data ayah/ibu/suami/istri salah pada surat

**J:**: Periksa pengisian Nomor Induk Kependudukan (NIK) untuk penduduk yang bersangkutan. SID membolehkan pengisian NIK dengan angka 0 (nol) apabila NIK seseorang tidak diketahui. Namun perlu diperhatikan, NIK 0 (yang jelas tidak unik) bisa menghasilkan data yang salah pada surat yang menampilkan data ayah/ibu/suami/istri. Untuk mencegah masalah ini, bisa menggunakan NIK-sementara berisi 16 angka (harus unik).

### T: Pada waktu mencetak surat, ukuran kertas defaultnya A4. Bagaimana mengubahnya?

**J:** Surat yang dihasilkan oleh fitur Cetak Surat adalah HTML yang tidak mempunyai setting ukuran kertasnya. Yang memberi default A4 itu adalah fitur print pada sistem operasi (Windows, Linux, dsbnya) dan ukuran kertas yang tersedia pada printer anda. Untuk mengubahnya, ganti page size pada waktu print. 

Misalnya, ukuran kertas surat keterangan desa umumnya F4 (216mm x 330mm). Di Windows, ukuran kertas ini biasanya dikenal sebagai _Folio_. Pada _print dialog_, pilih Folio sebelum mencetak surat.

Untuk membuat ukuran Folio itu sebagai default, pada Windows 10 lakukan di Control Panel. Pilih _Devices and Printers_ dan klik printer yang akan dipakai. Pada klik-kanan, pilih _Printing preferences_ dan klik tombol _Advanced_. Di isian _Paper size_ ganti pilihan menjadi Folio dan klik OK. Sesudah itu, ukuran kertas default untuk printer itu akan tampil sebagai Folio.

[screen shot Windows 10 advanced printer settings]

### T: Pada waktu mencetak surat, bagaimana menghilangkan tulisan nama file di footer dan header?

**J:** Ini terjadi saat mencetak memakai fitur Cetak Surat. Tulisan di footer dan header itu adalah setting default pada print dialog untuk sistem operasi (Windows, Linux, dsbnya) dan printer yang anda pakai untuk mencetak halaman web. Untuk menghilangkan tulisan di footer dan header itu, di print dialog di bagian _Options_, pilihan _Headers and footers_ jangan dicentang. 

[screen shot Windows 10 print dialog]