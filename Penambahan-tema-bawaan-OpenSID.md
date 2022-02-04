Tema bawaan aplikasi OpenSID yang dikelola oleh OpenDesa sebaiknya diletakkan di repository terpisah. Misalnya : 
1. Tema Klasik (include di OpenSID)
2. Tema Natra (https://github.com/OpenSID/tema-natra)
3. Tema Esensi (https://github.com/OpenSID/tema-esensi)

Adapun langkah untuk menambahkan tema tersebut ke dalam aplikasi OpenSID, sbb : 
1. Jika sama sekali belum pernah menambahkan tema tsb ke OpenSID, jalankan terlebih dahulu perintah berikut : 
```
git subtree add --prefix themes/nama_tema https://github.com/OpenSID/nama_tema.git main --squash
```
2. Untuk melalakukan update tema tsb : 
```
git subtree pull --prefix themes/nama_tema https://github.com/OpenSID/nama_tema.git main --squash
```