Sebagai aplikasi open source di Github, siapapun dapat mengirim perubahan pada script OpenSID. Dan sebagai aplikasi yang dikembangkan oleh komunitas pegiat dan pengguna, kita secara aktif mengajak semua yang berminat untuk kontribusi mengembangkan OpenSID.

Perubahan tersebut dikirim ke OpenSID melalui _pull request_ (PR). Petunjuk ini menjelaskan bagaimana PR direview sebelum digabungkan ke script OpenSID.

## Mengapa PR perlu direview

## Langkah review PR

1. Setiap PR perlu terkait suatu issue
1. Setiap PR perlu terbatas pada satu issue saja
2. Yakinkan issue tersebut masih berlaku dan memang perlu dikerjakan
3. Perubahan file PR hanya terbatas pada file yg diubah saja
4. Perubahan isi file hanya terbatas pada script yg diubah saja
4. Kalau PR memerlukan perubahan struktur database, perlu ada migrasi
4. PR perlu berjalan sukses di lokal
5. PR perlu berjalan sukses untuk berbagai skenario penggunaan terkait issue 
6. Penulisan script perlu sesuai dengan aturan penulisan script OpenSID
7. Pengaturan file dan method script perlu sesuai dengan praktik baik koding
8. Sekalian lakukan perbaikan lain kalau sempat

### Setiap PR perlu terkait suatu issue
Setiap perubahan OpenSID yang berasal dari publik perlu terkait suatu kebutuhan yang jelas. Kebutuhan tersebut terrekam di issue di https://github.com/OpenSID/OpenSID/issues. Kalau ada PR yang tidak terkait issue, pengirim diminta untuk membuat issue dulu sebelum review dapat dilanjutkan.

### Setiap PR perlu terbatas pada satu issue saja
PR yang menerapkan beberapa issue sekaligus sulit direview. Pada prakteknya, ada kemungkinan solusi untuk suatu issue lolos review, sedangkan solusi untuk issue lainnya perlu perbaikan. Keadaannya ini akan membuat proses review dan penggabungan script rumit. Karena itu, kalau ada PR yang berisi solusi untuk beberapa issue sekaligus, pengirim diminta untuk memisahkan menjadi PR tersendiri untuk masing-masing issue. Yaitu, review untuk PR gabungan tidak bisa dilanjutkan.

### Yakinkan issue tersebut masih berlaku dan memang perlu dikerjakan
Yang melakukan review perlu memeriksa issue terkait untuk meyakinkan issue tersebut masih berlaku dan memang perlu dikerjakan. Ada kalanya pengirim mengerjakan issue yang sudah dikerjakan sebelumnya dalam bentuk lain, atau memang issue yang bersangkutan belum sempat direview dan disetujui karena berbagai hal. Dalam hal ini, yang perlu dilakukan adalah:
* beritahu pengirim bahwa issue terkait tidak akan dikerjakan dan PRnya tidak akan digabung dan akan ditutup
* tambahkan comment di issue terkait menjelaskan mengapa issue tersebut tidak disetujui dan kemudian tutup issue tersebut.

### Perubahan file PR hanya terbatas pada file yg diubah saja
Pengirim PR terkadang belum perpengalaman mengirim PR. Situasi yang terkadang ditemukan:
* tidak ada file yang diubah, di mana pengirim melampirkan file kiriman di dalam comment
* banyak file yang diubah, termasuk file yang tidak ada kaitannya dengan issue yang sedang dikerjakan

Apabila keadaan di atas ditemukan, pe-review perlu melakukan:
* meminta pengirim untuk mempelajari lagi cara mengirim PR
* menganjurkan pengirim melihat contoh PR lain yang sudah benar
* mengusulkan agar pengirim konsultasi dengan pegiat lain yang dapat membantu
* meminta pengirim untuk mengirim PR susulan setelah diperbaiki

### Perubahan isi file hanya terbatas pada script yg diubah saja
Ada kalanya semua script berubah dalam file yang dikirim dalam PR. Hal ini bisa terjadi karena pengirim menggunakan editor yang mengubah semua script secara otomatis, atau pengirim mengubah format indentasi atau lainnya. Perubahan seperti ini akan sulit direview, karena kita tidak bisa melihat apa saja yang sebenarnya telah diubah oleh pengirim.

Kalau keadaannya ini ditemukan, minta pengirim untuk mengirim ulang PR-nya supaya review dapat dilanjutkan.

### Kalau PR memerlukan perubahan struktur database, perlu ada migrasi
Sering pengirim belum mengetahui cara untuk melakukan perubahan database melalui proses migrasi yang digunakan OpenSID, sehingga pengirim tidak mengikutsertakan perubahan database atau mengirim contoh data awal yang telah mereka ubah. Untuk kasus seperti ini, beritahu pengirim petunjuk menambahkan migrasi ([[Menambah-Migrasi-Database]]) dan minta mereka menambahkan migrasi DB ke PR susulan supaya review dapat dilanjutkan.

### PR perlu berjalan sukses di lokal

### PR perlu berjalan sukses untuk berbagai skenario penggunaan terkait issue 

### Penulisan script perlu sesuai dengan aturan penulisan script OpenSID

### Pengaturan file dan method script perlu sesuai dengan praktik baik koding

### Sekalian lakukan perbaikan lain kalau sempat

