Langkah-langkah sebagai berikut : 
1. Buat remote berputar pada clone premium. `git remote ada [nama_remote] https://github.com/OpenSID/berputar.git`

2. `git fetch [nama_remote]`

3. Ambil tag yang akan dibuat public. `git checkout [nama_tag]

4. Buat branch baru daru tag tsb. `git checkout -b [nama_branch]`

5. Reset history commit. `git reset --soft [commit/code_sha]

6. Commit semua peraubahan yang ada. 
`git add .`
`git commit -m "Rilis v[nn].[nn]-premium"`

7. Push ke repo public.
`git push -uf [nama_remote] [nama_branch]`