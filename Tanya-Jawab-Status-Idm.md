## TANYA : Data status IDM tidak tampil baik halaman admin maupun webnya seperti gambar berikut:
![IDM](https://user-images.githubusercontent.com/57283157/132947472-c4268128-4741-4952-9813-15ac0da21374.png)


## SOLUSI :<br>
**1. Solusi manual untuk pengguna versi 21.09 rilis umum maupun premium ke atas (atau versi aplikasi yg sudah memiliki modul status desa/IDM)**
Langka-langkah penyelesaian sbb: <br/>
1. Masuk ke folder `cache`.
2. Cari file dengan nama identik `idm` (nama file biasanya tertulis `cacahe_idm`) dan silahkan di hapus.
3. Akses kembali halaman IDM tersebut, maka data IDM akan di ambil ulang dari api kemendesa.

**2. Solusi otomatis untuk pengguna versi 21.09 ke atas (atau versi aplikasi yg sudah memiliki modul status desa/IDM)**

![IDM](https://user-images.githubusercontent.com/57283157/132947286-aee189af-14c9-4268-9db4-c12516e52946.png)
Langka-langkah penyelesaian sbb:<br/>
1. Masuk ke halaman admin.
2. Pilih Info Desa > Status Desa.
3. Pilih tahun yang bermasalah / Mau di perbaharui.
4. Tekan tombol perbaharui.

Untuk lengkapnya bisa cek panduan mengenai modul [status-desa](https://github.com/OpenSID/OpenSID/wiki/Status-Desa)


**Catatan **: Solusi di atas tidak berlaku jika website dari kemendesa lg down.