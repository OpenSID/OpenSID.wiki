### Panduan Teknis Google Apps Script
Google Apps Script adalah platform pengembangan aplikasi cepat yang mempercepat dan mempermudah pembuatan aplikasi bisnis yang terintegrasi dengan Google Workspace. Anda menulis kode dalam JavaScript modern dan memiliki akses ke perpustakaan bawaan untuk aplikasi Google Workspace favorit seperti Gmail, Kalender, Drive, dan banyak lagi.

Untuk mengimpor Google Form di OpenSID, diperlukan App Script khusus yang mengambil data struktur dan respon Google Form dan menyiapkannya ke dalam format yang siap diimpor. App Script tersebut perlu dipasang di akun Google desa. Ikuti langkah berikut untuk menyiapkan Script untuk mengimpor Google Form.

Setelah dipasang, script ID dari API yg baru di deploy perlu dipasang di Pengaturan > Aplikasi.

Kemudian, pasang Credentials GCP Project di Pengaturan > Aplikasi.


#### Menyiapkan Script Untuk Impor Analisis
1. Masuk ke Akun Google Anda.
2. Kunjungi halaman https://script.google.com/home
3. Di kiri atas, klik **Proyek baru**.
4. Hapus kode apa pun di editor skrip dan tempelkan kode di bawah ini.
   https://github.com/OpenSID/OpenSID-Scripts/blob/main/GFormAnalisis.gs
5. Di bagian atas, klik simpan project.
6. Masukkan nama untuk script Anda dan klik **Ganti Nama**.
7. Langkah selanjutnya adalah mendeploy kode Apps Script. Klik **Deploy** -> **Manage Deployment**.
8. Kemudian tekan Create deployment.
9. Selanjutnya pilih tipe deployment. Pilih API Executable.
10. Pada bagian bawah, kilk **Change Project**.
12. Pada Project Google Cloud Platform (GCP) klik Ubah Project.
13. Masukkan GCP project number (terdapat pada dashboard project GCP).

##### Jika belum ada GJP Project number nya, dapat membuatnya terlebih dahulu pada link https://console.cloud.google.com/home/
- Buat project baru
- Masukan nama project
- klik tombol Create

Nomor yang dimaksud adalah **GCP Project Number** di **Google Cloud Platform**. Letaknya ada di **dashboard project**. Cara menemukannya:
1. Buka **Google Cloud Console**
   [https://console.cloud.google.com/](https://console.cloud.google.com)
2. Pilih **project** yang sedang kamu gunakan (di bagian atas).
3. Masuk ke **Dashboard**.
4. Di bagian **Project info** akan terlihat beberapa informasi:
   * **Project name**
   * **Project ID**
   * **Project number** ← **ini yang dimaksud**
Contohnya tampil seperti ini:
```
Project name   : my-project
Project ID     : my-project-123
Project number : 123456789012
```
Yang dimasukkan ke form **“Masukkan GCP project number”** adalah **angka panjang seperti 123456789012**, **bukan Project ID**.
💡 **Cara cepat:**

* Klik dropdown **Select a project** di atas
* Lihat kolom **Project number** di daftar project.


##### Mengonfigurasi layar izin OAuth. 
Konfigurasikan [detail Izin OAuth](https://console.developers.google.com/apis/credentials?project=378227367445&authuser=0) Anda.
- klik credentials
- pilih OAuth Client ID
- konfigurasi terlebih dahulu consent screen nya
- klik get started
- isi informasi nama aplikasi, email, klik next
- Pilih audience > eksternal, klik next
- Pilih email untuk contact information, klik next
- Klik setujui dan finish
- Klik create

Lanjut mengatur OAuth Client
- klik create OAuth Client
- pada Application type pilih web extension
- isi nama client nya
- klik create
- unduh data-data yang tampil

14. Kemudian tekan Set Project. Deployment telah terhubung dengan Project GCP Baru Anda.
15. Kemudian kembali pada panel script > Deploy -> Manage Deployment.
15. Pilih Create Deployment kembali.
16. Pilih tipe deployment API Executable. Kemudian akan tampil modal berikut.
17. Isikan Description dan pilih hak akses dengan ‘Anyone with Google Account’. kemudian ketik Deploy.

#### Pasang script ID di Pengaturan > Aplikasi

18. Langkah selanjutnya adalah mengubah script ID yang ada pada menu pengaturan aplikasi OpenSID. Untuk mendapatkan script ID dari API yang baru di deploy, tekan Deploy -> Manage Deployment.
19. Pada bagian Deployment ID, tekan Copy.
20. Buka Analisis > klik tombol gear di kanan atas, kemudian tempelkan script ID pada variabel Api Gform id Script, lalu tekan simpan.

#### Pasang Credentials di Pengaturan > Aplikasi

21. Selanjutnya kembali pada halaman GCP Project Anda. Tekan API & Services -> Credentials. Kemudian unduh OAuth 2.0 yang tadi sudah disesuaikan redirect url-nya.
22. Buka file dengan ektensi .json hasil download tersebut dengan text editor, copy seluruh isinya, kemudian paste di menu pengaturan aplikasi pada variable Api Gform Credential, setelah di copy klik simpan.

Untuk menjalankan Script impor google form, diperlukan akses ke aplikasi OpenSID yg berisi script terkait. Di pengaturan Credentials, URL aplikasi OpenSID yg akan digunakan (`redirect URL`) juga perlu tersimpan di setting Credentials. Di contoh berikut terlihat `redirect URL` yg digunakan adalah ["https://beta3.opensid.or.id/index.php/first/get_form_info","https://berputar.opensid.or.id/index.php/first/get_form_info"]. Untuk menjaga website tersebut tidak tersedia, tambahkan URL website OpenSID desa yg terpasang online.

```
{"web":{"client_id":"2624631465442-rn8685tva754t8ub4eqhb4tttkcontoh.apps.googleusercontent.com",
"project_id":"gformimport-analisis","auth_uri":"https://accounts.google.com/o/oauth2/auth",
"token_uri":"https://oauth2.googleapis.com/token","auth_provider_x509_cert_url":"https://www.googleapis.com/oauth2/v1/certs",
"client_secret":"Z6Y7yJ5SDemSM5XGfcontohSAja",
"redirect_uris":["https://beta3.opensid.or.id/index.php/first/get_form_info","https://berputar.opensid.or.id/index.php/first/get_form_info"]}}
```
