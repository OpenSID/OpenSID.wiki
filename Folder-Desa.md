## Tujuan Folder Desa

Sejak sid304-jms v0.3, secara bertahap, semua file oprekan untuk keperluan desa, disimpan di folder khusus di luar file release SID inti. Folder yang dipakai, folder desa, tidak berisi file SID inti, dan tidak akan ditimpa sewaktu menyerap release baru SID. Dengan demikian, pegiat SID desa akan:

* tahu secara jelas, file apa saja yang telah diubah
* tidak mengubah file asli release SID, sehingga mengurangi kemungkinan merusak script
* mudah melakukan backup file khusus desa
* lebih mudah menyerap release baru SID

## Struktur Folder Desa

Struktur folder _desa_ dapat dilihat pada gamber di bawah:
* folder _desa/arsip_ : dipakai oleh sistem untuk menyimpan, secara otomatis, semua surat yang telah diunduh mempergunakan fitur _Export Doc_ di modul Administrasi > Cetak Surat
* folder _desa/config_ : tempat menyimpan file _database.php_ yang berisi konfigurasi akses database yang dipergunakan SID
* folder _desa/css : tempat menyimpan file berisi script untuk mengubah penampilan situs web desa (lihat [Mengubah penampilan web](Mengubah-Penampilan-Web))

![Folder Desa](https://github.com/eddieridwan/sid304-jms-wiki-images/blob/master/folder%20desa.jpg)

## Contoh Folder Desa

.. dalam penulisan ..