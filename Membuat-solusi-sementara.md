Langkah-langkah membuat solusi sementara (patch) : 
1. Kumpulkan semua perubahan yang akan di buat menjadi solusi sementara dan jangan lakukan commit.
Contoh : 
<img width="600" alt="image" src="https://github.com/OpenSID/OpenSID/assets/57283157/0b9dc465-b17e-455f-950f-d43ccb8cb382">

2. Buka terminal dan jalankan perintah : 
<br>`git archive -o patch-2311.1.1.zip HEAD $(git diff --name-only --diff-filter=ACMRTUXB HEAD)`
<br>Catatan : 
<br>nama file (patch-2311.1.1.zip) bisa disesuaikan sendiri

3. Unggah file tsb ke https://forum.opendesa.id/.