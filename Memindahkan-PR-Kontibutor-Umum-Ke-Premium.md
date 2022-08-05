Langkah-langkah untuk memindahkan PR kontributor yang ada di repo OpenSID Umum (https://github.com/OpenSID/OpenSID/pulls) : 
1. Pastikan di local anda sudah melakukan clone repo OpenSID Premium (https://github.com/OpenSID/premium)
1. Pindah ke branch kerja : 
Untuk PR yang sifanya fitur : 
```
git checkout [remote-premium] rilis-dev
```

Untuk PR yang sifatnya bug : 
```
git checkout [remote-premium] bug-fix
```

1. Menyiapkan branch PR untuk memindahkan PR
```
git checkout [remote-premium] -b [nama-branch-baru]
```

1. Lakukan pull dari PR kontributor, (Tentukan terlebih dahulu PR yang mana yang akan dipindahkan)
```
git pull https://github.com/[kontributor]/OpenSID.git [nama-branch-pr]
```
Bisa dilihat dibagian : 
![pr 1](https://user-images.githubusercontent.com/57283157/182997911-b179ca38-c812-43f4-8a87-793a71598eea.png)

1. Lakukan cherry-pick pada commit kontributor tsb dan targetkan ke branch yang sudah dibuat tadi.

