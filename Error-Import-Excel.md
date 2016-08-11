Berikut ini dijelaskan error yang sering ditemukan pada waktu _Import Excel_ dan penanganannya.

## File terlalu besar

Apabila file yang dimport terlalu besar, pengguna akan mendapat error seperti berikut:

> **_Data Gagal Disimpan -> Ukuran file melebihi batas 2 MB_**

Batasan ukuran file yang bisa diupload dan batas waktu melakukan upload ditentukan oleh setting di file _php.ini_. Jalankan _http://localhost/info.php_ untuk menampilkan setting yang ada.

Batas ukuran file default biasanya 2M.

Pada komputer lokal setting in bisa diubah. Setting yang perlu disesuaikan adalah:

* post_max_size
* upload_max_filesize
* max_input_time
* max_execution_time

Setelah setting di atas diubah, Apache perlu direstart pada control panel XAMPP.

Tetapi di server hosting, perubahan setting ini memerlukan bantuan admin, dan belum tentu disetujui, karena akan mempengaruhi pemakai lain. Dalam hal ini, ukuran file yang diupload perlu dikurangi sesuai dengan batas yang diperbolehkan.
