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

### Setiap PR perlu terkait suatu issue
Setiap perubahan OpenSID yang berasal dari publik perlu terkait suatu kebutuhan yang jelas. Kebutuhan tersebut terrekam di issue di https://github.com/OpenSID/OpenSID/issues. Kalau ada PR yang tidak terkait issue, pengirim diminta untuk membuat issue dulu sebelum review dapat dilanjutkan.

### Setiap PR perlu terbatas pada satu issue saja
