Pengaturan konfigurasi email diperlukan agar **Sistem OpenSID** dapat melakukan pengiriman dan menerima pesan melalui email.
Adapun caranya dengan membuka file pada folder desa -> folder config -> file config.php dan tambahkan script seperti dibawah ini: 


<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151011603-08f1ee01-4ee4-402c-ac86-f50ff152ccdb.PNG">


Isi masing-masing config tersebut sesuai dengan pengaturan akun email yang akan digunakan oleh sistem.
Contoh pengisian : 

$config["protocol"] = "smtp";

$config["smtp_host"]  = "namadomain.com"; 

$config["smtp_user"]  = "email@namadomain.com"; 

$config["smtp_pass"]  = "password";

$config["smtp_port"]  = 465; 