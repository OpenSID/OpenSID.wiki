Penggunaan RFID Reader untuk memindai E-KTP di OpenSID tidak memerlukan pengaturan khusus. Penerapan saat ini bergantung pada cara bekerja RFID Reader sebagai alat input eksternal yang otomatis dikenal oleh Windows dan sistem operasi lain. Sederhananya, di form isian, hasil pemindaian akan otomatis diisi ke kolom isian yang aktif (status mendapat `focus`).

RFID Reader akan men-decrypt data-data pada kartu rfid (untuk data terenkripsi) dan meng-emulasikan data tersebut ke text ditambah key number dibelakangnya (umumnya key #13 / ENTER). Proses encrypt/decrypt ini sudah tertanam dalam program chip reader sehingga tidak memerlukan script tambahan lagi pada aplikasi penerimanya. Program pada chip kemudian juga akan menyalin output ini dan dikirim ke komputer (Windows/MacOS) sebagai text pada sebuah halaman/kolom/notepad dengan kondisi kursor sedang dalam posisi aktif.

Perhatikan bahwa E-KTP menggunakan chip mifare dengan frekuensi 13.56MHZ, sehingga RFID reader yg bisa digunakan untuk membaca E-KTP hanya dengan spesifikasi freq. 13.56MHZ.

Nilai E-KTP yang terbaca oleh RFID Reader adalah kode tag dari kartu tersebut, yang berupa bilangan 10-15 digit. RFID Reader yang tersedia umum tidak otomatis membaca data lain yang tersimpan di E-KTP. Untuk itu diperlukan pemindai yang lebih spesialis. Saat ini OpenSID menggunakan RFID Reader biasa saja.

Diskusi mengenai penerapan E-KTP Reader OpenSID ada di https://github.com/OpenSID/OpenSID/issues/2016?fbclid=IwAR0mpSpR2kFFcYCJYbPVAnIFYWkDcTWaZn1umkTARVCQdZEs94lmdaRetBQ.

Contoh RFID Reader: https://www.tokopedia.com/fabric-tech/rfid-mifare-rc522-card-reader-modul-13-56mhz-bisa-e-ktp-ektp-e-ktp 

### Video : Kupas Tuntas Fungsi Scan KTP di Layanan Mandiri OpenSID
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/5zLdl7izxqY/0.jpg)](https://www.youtube.com/watch?v=5zLdl7izxqY)
 