Pengaturan konfigurasi email diperlukan agar **Sistem OpenSID** dapat melakukan pengiriman dan menerima pesan melalui email.
Adapun caranya dengan membuka file pada folder desa -> folder config -> file config.php dan tambahkan script seperti dibawah ini: 


<img width="100%" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151011603-08f1ee01-4ee4-402c-ac86-f50ff152ccdb.PNG">


Isi masing-masing config tersebut sesuai dengan pengaturan akun email yang akan digunakan oleh sistem.
Contoh pengisian : 

$config["protocol"] = "smtp";

$config["smtp_host"]  = "namadomain.com";

$config["smtp_user"]  = "email@namadomain.com";

$config["smtp_pass"]  = "password";

$config["smtp_port"]  = 'port pada hosting';

## Pengaturan pada Akun Gmail
Gmail merupakan salah satu produk dari Google yang menyediakan layanan surel secara gratis dengan kapasitas penyimpanan hingga 25MB. 
Pada Versi v22.02-premium Sistem OpenSID dapat dikonfigurasi dengan akun Gmail yaitu dengan langkah-langkah sebagai berikut :

1. **Login** di akun gmail yang akan digunakan sebagai pengiriman email layanan desa masing-masing.

<img width="50%" alt="0  Konfigurasi Email" src="https://user-images.githubusercontent.com/68048807/152016613-d611514c-f988-4e6c-a64e-3f605beb100b.PNG">


2. Klik Icon Akun Gmail Anda yang ada pada sebelah kanan atas #1, kemudian klik "**Kelola Akun Google Anda**" #2.

<img width="50%" alt="1  Konfigurasi Email" src="https://user-images.githubusercontent.com/68048807/152015671-d5b14b0d-6965-43b7-ae1c-490154b03d1e.PNG">


3. Pada Tampilan Kelola Akun Google

   #1 Klik "**Keamanan**" => bahasa inggris "**Security**".

   #2 Kemudian gulir kebawah cari "**Aktifkan akses (tidak direkomendasikan)**"  => bahasa inggris "**Turn on access (no recommended)**".

<img width="100%" alt="3  Konfigurasi Email" src="https://user-images.githubusercontent.com/68048807/152015684-5b02f9cd-d0f8-453d-bbe2-128757fe3b66.PNG">

4. Klik Aktifkan 

<img width="100%" alt="4  Konfigurasi Email" src="https://user-images.githubusercontent.com/68048807/152015686-49a77a44-8da2-4156-8bd9-9cfea2220022.PNG">

5. Isi masing-masing config tersebut sesuai dengan pengaturan akun email yang akan digunakan oleh sistem, khusus dengan huruf tebal sesuaikan dengan email serta password Anda.
Contoh pengisian : 

   $config["protocol"] = "smtp";

   $config["smtp_host"]  = "ssl://smtp.gmail.com";

   **$config["smtp_user"]  = "contoh@gmail.com";**

   **$config["smtp_pass"]  = "password";**

   $config["smtp_port"]  = 465;



## Jika Terkendala error Log "Exception: 220 smtp.gmail.com ESMTP......"
   pergi ke : https://accounts.google.com/b/0/DisplayUnlockCaptcha dan tekan ijinkan akses

   * Jangan lupa untuk mengaktifkan IMAP di email anda

   ![Untitled](https://user-images.githubusercontent.com/35319600/158046154-a4f56a1b-bb3f-4b80-bdad-5ffeab258c4e.jpg)

