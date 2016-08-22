
## Koneksi dari komputer lain

Sambungkan komputer yang akan koneksi ke server SID ke jaringan yang sama dengan server SID (misalnya ke router wifi yang sama).

Yakinkan bisa koneksi ke server SID, dengan:

* di Windows, membuka _Command Prompt_
* di Linux, membuka _Terminal_

dan coba mengakses IP server SID, dengan command:

`ping 192.168.1.5`

Apabila tidak bisa menyambung ke server SID, hambatan koneksi perlu diselesaikan dulu. Misalnya, lihat setting firewall dan setting router untuk mengizinkan akses ke komputer lain dalam jaringan.

Kalau yakin ada koneksi, tambahkan alamat server SID di file _hosts_. File ini ada di:

* Windows 10: C:\Windows\System32\Drivers\etc

Ubah file _hosts_ dengan menambahkan baris yang menghubungkan IP server SID dengan nama server, mengikuti contoh sebagai berikut:

```
##
# Host Database
# localhost is used to configure the loopback interface
##
#...
192.168.1.5         opensid.server
```

Setelah file _hosts_ di-save, server SID dapat di akses melalui server, dengan memasukkan alamat server SID di browser sebagai berikut:

`http://opensid.server`
