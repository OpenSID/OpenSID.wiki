![qrcode1](https://user-images.githubusercontent.com/10391199/109502668-e0005500-7acb-11eb-9185-7266b11a5235.PNG)

QRcode akan berisi Link ke server OpenSID desa untuk memastikan validitas/keabsahan surat.
![Screen Shot 03-03-21 at 08 36 PM](https://user-images.githubusercontent.com/10391199/109813657-3c947900-7c60-11eb-8d3d-e3e1f72724b0.PNG)

Semua link QRcode akan diencrypt dan diperpendek alamatnya dengan engine url-shortener yg sudah terintegrasi di fitur ini sehingga tidak perlu berlangganan external url-shortner lagi (seperti: bit.ly, goo.gl, tinyurl, s.id).
![qrcode3](https://user-images.githubusercontent.com/10391199/109503314-b136ae80-7acc-11eb-9ecb-34903c608fa4.jpg)

QRcode dapat dibaca oleh berbagai piranti QR Scanner dan yg paling mudah adalah dengan aplikasi QR scanner di HP (Android/IOS).
Ketika discan di aplikasi maka tampil link atau text, jika berupa link maka akan ada tombol untuk "visit website" (klik akan otomatis menuju link sesuai pilihan apakah untuk validasi atau unduh).

### Menambahkan QRCode di template surat .rtf
Tidak semua template surat bawaan OpenSID disediakan QRCode sehingga harus ditambahkan manual di surat ubahan dengan langkah sbb:
1. Buka Layanan Surat > Pengaturan Surat
2. Unduh template surat .rtf yg akan disipkan QRCode.
3. Buka template surat .rtf yg diunduh dan sisipkan qrcode sample (bisa di salin dari surat yang sudah ada sebelumnya atau salin dari folder assets/files/sisipan/qrcode_tpl.png)
![sisipan](https://user-images.githubusercontent.com/57283157/139646988-cc4ed327-e0aa-482d-9501-91c435043560.png)
4. Simpan dan upload ulang teplate .rtf tsb.

Catatan : 
`assets/files/sisipan/qrcode_tpl.png` hanya digunakan sebagai qrcode sementara yang nantinya akan direplace dengan qrcode yang asli.

### Menambahkan QRCode pada surat yg akan dicetak
Proses ini dilakukan hanya sekali untuk setiap surat yg akan disisipkan QRCode. Adapun langkahnya sbb:

1. Buka Layanan Surat > Pengaturan Surat
2. Pilih surat yang akan diubah.
3. Pilih Ya pada pilihan tampilkan qrcode.
![qrcode](https://user-images.githubusercontent.com/57283157/139646702-e6c3f20c-bc51-466f-b4b7-01992bb90e91.png)
4. Simpan.