### Langkah-langkah sebagai berikut : 
1. Buat remote dari repo public berputar dengan asumsi sudah melakukan clone pd repo private premium.
```
git remote add [nama_remote] https://github.com/OpenSID/berputar.git
git fetch [nama_remote]`
```

2. Ambil tag yang akan dibuat public (tag yg digunakan ada versi rilis yg sudah diobfocuscate). 
```
git checkout [nama_tag]
```

3. Buat branch baru dari tag tsb.
```
git checkout -b [nama_branch]
```

4. Reset history commit.
```
git reset --soft eda027d8cc849b0758271ffc9f4dee650fcddcd1
```

5. Commit semua peraubahan yang ada. 
```
git add .
git commit -m "Rilis v[nn].[nn]-premium"
```

7. Push ke repo public.
```
git push -uf [nama_remote] [nama_branch]
```

8. Tahap selanjutnya, bisa dibuatkan tag sebagai rilis resmi.