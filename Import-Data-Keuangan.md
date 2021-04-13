## Import Data Siskeudes

Adalah fitur untuk meng-_import_ data dari SISKEUDES ke dalam database OpenSID. Sebelum melakukan _import_ pastikan sudah memiliki data hasil _export_ dari SISKEUDES berupa format _.mde_ seperti contoh pada gambar.

<img src="https://user-images.githubusercontent.com/39932698/63232503-347e0f80-c25b-11e9-8c18-f8463049210a.png" width="80%" alt="Contoh data hasil export dari SISKEUDES" />

Setelah database SISKEUDES berupa format _.mde_ sudah ada, selanjutnya kita harus melakukan konversi terlebih dahulu. Berikut beberapa proses untuk konversi database SISKEUDES format.mde ke format CSV :

## 1. Konversi data Siskeudes di Windows

Tautan di bawah program converter MDE ke CSV untuk Windows: 
1. Extract ke drive C,
2. Perlu diperhatikan, untuk menghindari kegagalan proses import, apabila file MDE diletakkan dalam sebuah folder, maka folder dimaksud tidak diperkenankan menggunakan SPASI. Contoh nama folder yang menyebabkan kegagalan : **`c:\siskeudes 2020`**, dikarenakan ada SPASI pada penamaan folder. Yang benar adalah : **`c:\siskeudes2020`**
3. Pastikan juga NAMA FILE .MDE nya tidak mengandung SPASI. Jika ada spasi, copy file .MDE ke drive C tempat converter ini berada lalu rename dan hapus spasinya atau diganti dengan _underscore_ ( **_** ). **( dicopy ke drive C agar tidak mengganggu koneksi database siskuedes karena perubahan nama tadi )**
4. Jalankan **`opensid_mdb2csv.exe`**, pilih file MDE,
5. Hasil konversi tersimpan di folder **`C:\mdb2csv\zip\opensid_data.zip`**

Tautan untuk Unduh (Download) ==> [mdb2csv.zip](https://github.com/OpenSID/OpenSID/files/4086054/mdb2csv.zip)

Tautan Tutorial dalam bentuk video ==> [Video Tutorial](https://youtu.be/vlkHBsKJRg4)


## 2. Konversi data Siskeudes di server sendiri

Website konversi online di https://www.rebasedata.com/convert-mde-to-csv-online dilaporkan tidak berhasil melakukan konversi data Siskeudes 2019. 

Cara lain adalah dengan menggunakan `mdbtools` di Ubuntu sbb:

1. Install mdbtools di Ubuntu,
    * buka `terminal`, dengan cara klik kanan desktop Ubuntu dan pilih (klik) `open terminal`
![image](https://user-images.githubusercontent.com/45786885/73125225-01446700-3fd7-11ea-9506-7d91e2f99842.png)
    * setelah jendela `terminal` terbuka, ketik : `sudo apt-get install mdbtools`
    * enter saja dan pastikan terkoneksi internet, jika sudah terinstall lanjut ke langkah berikutnya
![image](https://user-images.githubusercontent.com/45786885/73125071-5b442d00-3fd5-11ea-9920-5353a15b5d1f.png)
2. Proses convert `mdb` ke `csv`
    * untuk memudahkan, letakkan semua file yang dibutuhkan dalam satu folder `siskeudes`
    * buat subfolder `csv` dalam folder `siskeudes` untuk tempat menyimpan hasil konversi
    * salin file `mdb` ke dalam folder `siskeudes`
    * buka terminal dan masuk ke direktori tempat `mdbconvert.sh`
    * pastikan file `mdbconvert.sh` statusnya executable 
        `sudo chmod +x mdbconvert.sh`
    * lakukan konversi dengan instruksi terminal seperti contoh berikut:
        `$ ./mdbconvert.sh siskeudes/DataAPBDES.mdb csv`
    * jika sudah berhasil compress file dalam folder `csv` menjadi satu file zip    

File `mdbconvert.sh` ada di [mdbconvert.sh.zip](https://github.com/OpenSID/OpenSID/files/3895236/mdbconvert.sh.zip).

Contoh file hasil konversi data Siskeudes 2019 ada di [siskeudes_2019.zip](https://github.com/OpenSID/OpenSID/files/3896145/siskeudes_2019.zip).

# Konversi data Siskeudes .mdb dan impor
   https://www.youtube.com/watch?v=q8_vlfYEH3g&feature=share

## 3. Konversi data Siskeudes Secara Online di www.rebasedata.com
Selanjutnya, klik _**[Link](https://www.rebasedata.com/convert-mde-to-csv-online)**_ berikut untuk mengkonversi file _.mde_ menjadi _.zip_ agar bisa digunakan untuk melakukan _import_. 

<img src="https://user-images.githubusercontent.com/39932698/63232505-3516a600-c25b-11e9-94b5-2175b2029f4a.png" width="80%" alt="Website untuk konversi mde to zip" />


Hasil konversi biasanya bernama _result.zip_, pastikan isi filenya seperti berikut :

<img src="https://user-images.githubusercontent.com/51182125/66665817-877fac00-ec79-11e9-83b5-e3fc92760c6c.png" width="80%" alt="Contoh data hasil konversi mde ke zip" />

###
<img src="https://user-images.githubusercontent.com/51182125/66665820-88184280-ec79-11e9-8985-565452cd35c2.png" width="80%" alt="Contoh data hasil konversi mde ke zip" />

###
<img src="https://user-images.githubusercontent.com/39932698/63232506-3516a600-c25b-11e9-8019-5a4a48d7c689.png" width="80%" alt="Contoh data hasil konversi mde ke zip" />


## IMPORT HASIL KONVERSI KE OPENSID

Setelah selesai melakukan konversi dengan cara diatas, selanjutnya klik menu _Keuangan > Import Data_ kemudian klik tombol _Browse_ untuk memilih file _.zip_ hasil konversi tadi, kemudian klik tombol _Simpan_ untuk memproses _import_ data ke dalam database OpenSID. Maka hasil _import_ data akan tampil dalam tabel.

<img src="https://user-images.githubusercontent.com/39932698/63232502-347e0f80-c25b-11e9-9fd5-763b6eaa980b.png" width="80%" alt="Import Data Zip ke dalam OpenSID" />


**_## Adapun untuk tingkat lanjut, untuk pengisian data progres realisasi perlu memperhatikan beberapa hal sebagai berikut : _**

* ## **Tabel-tabel yang harus terisi : **
1. **keuangan_ta_anggaran_rinci **: merupakan isi rincian dari tabel anggaran desa, berikut daftar field yang harus terisi

<img src="https://user-images.githubusercontent.com/39932698/64233081-e25d0f80-cf25-11e9-910f-d137ba0c747d.png" width="80%" alt="Tabel Anggaran Rinci" />

berikut adalah contoh anggaran yang sudah terisi, biasanya terisi langsung melalui fitur import di atas

<img src="https://user-images.githubusercontent.com/39932698/64233082-e25d0f80-cf25-11e9-88e0-d2b63577d6ea.png" width="80%" alt="Tabel Terisi" />

2. **keuangan_ta_anggaran **: merupakan rekapitulasi dari tabel _keuangan_ta_anggaran_rinci_ berdasarkan field _KD_Rincian_ , berikut contoh nya 

<img src="https://user-images.githubusercontent.com/39932698/64233083-e25d0f80-cf25-11e9-9e42-149f2f840ce8.png" width="80%" alt="Tabel Rekap Anggaran" />

berikut contoh tabel yang sudah terisi, biasanya terisi langsung melalui fitur import di atas
<img src="https://user-images.githubusercontent.com/39932698/64233084-e2f5a600-cf25-11e9-83a6-c9a7da80c537.png" width="80%" alt="Tabel Terisi" />

3. **keuangan_ta_spj_rinci **: tabel ini berisi data-data penyerapan anggaran secara rinci (bukti, tanggal SPJ, dll)

<img src="https://user-images.githubusercontent.com/39932698/64233086-e2f5a600-cf25-11e9-9dab-51c5a33d1f17.png" width="80%" alt="Tabel SPJ Rinci" />

berikut contoh data yang sudah terisi, pada kasus ini kedepannya sistem yang akan dibuat adalah input data-data SPJ langsung menggunakan aplikasi _**OpenSID**_ secara langsung sehingga akan disediakan fitur SPJ kedepannya

<img src="https://user-images.githubusercontent.com/39932698/64233087-e38e3c80-cf25-11e9-95db-69cdb39ef935.png" width="80%" alt="Tabel Terisi" />

4. **keuangan_ta_spj **: sama seperti tabel _**keuangan_ta_anggaran**_ , merupakan rekapan dari tabel _**keuangan_ta_spj_rinci**_ berdasarkan field _**No_SPJ**_

<img src="https://user-images.githubusercontent.com/39932698/64233088-e38e3c80-cf25-11e9-9cc4-d065d5bfd46e.png" width="80%" alt="Tabel SPJ Rekap" />

berikut contoh tabel yang sudah terisi, nantinya ini akan terisi otomatis berdasarkan rincian yang telah terisi

<img src="https://user-images.githubusercontent.com/39932698/64233079-e1c47900-cf25-11e9-9627-d0e85beea105.png" width="80%" alt="Tabel Terisi" />

