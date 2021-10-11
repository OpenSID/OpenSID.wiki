Langkah-langkah sebagai berikut : 
1. Buat remote berputar pada clone premium.  <br>
```
git remote ada [nama_remote] https://github.com/OpenSID/berputar.git
git fetch [nama_remote]`
```

2. Ambil tag yang akan dibuat public. <br>
```
git checkout [nama_tag]
```

3. Buat branch baru dari tag tsb.
```
git checkout -b [nama_branch]
```

4. Reset history commit. <br>
```
git reset --soft [commit/code_sha]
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