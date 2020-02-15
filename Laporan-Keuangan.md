[isi di sini penjelasan fitur di halaman _Keuangan > Laporan_]

## Perbedaan antara laporan OpenSID dengan Siskeudes

Beberapa faktor yang perlu diperhatikan supaya proses unggah data ke OpenSID berjalan baik dan meminimalisir perbedaan antara Laporan OpenSID dan Siskeudes :

[1](https://github.com/OpenSID/OpenSID/wiki/Laporan-Keuangan/). Ketika melakukan pengisian data di siskeudes pada kolom Keterangan khususnya pada transaksi SPP, SPJ dan Mutasi, harap diisi tanpa Whitespace di akhir kalimat. Whitespace ini akan membuat baris kosong di CSV dan datanya tidak akan ikut dalam data yg diunggah ke OpenSID.
Proses cek dan perbaikan :
    * Extract file zip berisi csv / opensid_data.zip
    * Buka file Ta_SPP dengan Notepad++
    * Cek apakah ada baris kosong, pada contoh Gambar 1 ini ada di baris no.4-6, 8-10, 17-19. ![keuangan-1](https://user-images.githubusercontent.com/249563/74583051-33197e00-5017-11ea-8dd7-1c7036efdb07.png)
    * Jika ada baris kosong maka perlu diperbaiki dengan menghapus baris kosong ini, disini memakai notepad++ -> Search -> Replace dan isi parameter sesuai Gambar 2. ![keuangan-2](https://user-images.githubusercontent.com/249563/74583054-36146e80-5017-11ea-83bc-836d2eb65183.png)
    * Jika sudah selesai memperbaiki diatas maka file2 csv ini di zip kembali, proses zip dilakukan di DALAM folder yg berisi file csv. Apabila dilakukan diluar folder ini maka proses unggah akan gagal dan keluar error warning seperti Gambar 3. ![keuangan-3](https://user-images.githubusercontent.com/249563/74583055-36ad0500-5017-11ea-9168-6561f9d2ca09.png)

2. File2 csv yang berisi lebih dari 1 data desa akan mengakibatkan nilai pada laporan lebih besar dari yang seharusnya. Tapi hal ini sudah diatasi dengan fitur untuk memilih data desa yang diperlukan sekaligus menghapus data desa lainnya yg tidak diperlukan (Gambar 4). Silahkan unduh kembali versi OpenSID terbaru dgn fitur "Bersihkan Desa Ganda" yg sudah diupdate. ![keuangan-4](https://user-images.githubusercontent.com/249563/74583057-37459b80-5017-11ea-91fd-5ae1f06590ff.png)

3. Nilai realisasi pembiayaan akan 0 jika belum melakukan proses pra-penatausahaan yaitu diharuskan membuat jurnal umum supaya SILPA tahun sebelumnya bisa digunakan/tercatat di realisasi. Jumlah Realisasi pada Akun : 6.1.Penerimaan Pembiayaan, Sub Akun : 6.1.1. SILPA Tahun Sebelumnya, diperoleh jika ada transaksi pada Jurnal Umum yg biasanya dicatat di awal tahun atau kemudian pada jurnal penyesuaian.

[4](https://github.com/OpenSID/OpenSID/wiki/Laporan-Keuangan/). Jika ingin menampilkan atau merubah pos-pos pendapatan pada grafik dengan alasan misalnya supaya daftarnya tidak terlalu panjang atau disesuaikan dengan pos-pos pendapatan yg hanya berkaitan dengan desanya, bisa melakukannya di file /donjo-app/models/Keuangan_grafik_model.php dengan menambah/merubah baris 88 - 93. Jenis dan Nama_Jenis bisa dilihat pada tabel keuangan_ref_rek3 di database atau file ref_rek3.csv di opensid_data.zip. (Harap diingat script perubahan ini hanya berlaku lokal dan akan terhapus/tergantikan dengan script default ketika install/update aplikasi OpenSID)

