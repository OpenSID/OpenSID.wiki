### Panduan Teknis Membuat Credentials Google
Topik ini menunjukkan cara cepat mengautentikasi ke [Google Cloud API](https://cloud.google.com/apis) untuk tujuan pengujian. Ini tidak menunjukkan cara mengautentikasi ke non-Google Cloud API, seperti Google Maps Platform API. Untuk informasi tentang kunci API untuk Google Maps Platform API dan SDK.

Sebelum /, sebaiknya semua developer Google Cloud membaca topik [ringkasan Autentikasi](https://cloud.google.com/docs/authentication) terlebih dahulu untuk memahami cara kerja autentikasi di Google Cloud, termasuk [skenario dan strategi](https://cloud.google.com/docs/authentication#strategies) umum. Selain itu, sebelum menerapkan aplikasi ke lingkungan produksi, pastikan Anda telah membaca [Mengautentikasi sebagai akun layanan](https://cloud.google.com/docs/authentication/production).

Pranala luar: https://cloud.google.com/docs/authentication/getting-started

#### Membuat Akun Layanan
1. Di Cloud Console, buka halaman [Buat akun layanan](https://console.cloud.google.com/projectselector/iam-admin/serviceaccounts/create?supportedpurview=project&_ga=2.195113132.1099661839.1618978197-225386009.1576098262&_gac=1.60153567.1618885602.Cj0KCQjw1PSDBhDbARIsAPeTqre7UmOfExSg64W4U6pMDAdhxebknRc8NA0eGYBmqb5rj_XpOxHLFesaAgshEALw_wcB)
2. Pilih sebuah proyek
3. Di **Nama akun layanan**, masukkan nama. Cloud cConsole mengisi bidang **ID akun Layanan** berdasarkan nama ini.
4. Klik buat.
5. Klik bidang **Pilih peran** 
 Di bawah **Akses cepat**, klik **Dasar**, lalu klik **Pemilik**.
 > Catatan: Kolom **Peran** mempengaruhi resource mana yang dapat diakses akun layanan di project Anda. Anda dapat mencabut peran ini atau memberikan peran tambahan nanti. Dalam lingkungan produksi, jangan berikan peran Pemilik, Editor, atau Penampil. Untuk informasi lebih lanjut, lihat [Memberikan, mengubah, dan mencabut akses ke sumber daya.](https://cloud.google.com/iam/docs/granting-changing-revoking-access)
6. Kilk **Lanjutkan**
7. Klik **Selesai** untuk menyelesaikan pembuatan service account. Jangan tutup jendela browser Anda. Anda akan menggunakannya di langkah berikutnya.

#### Membuat Kunci Akun Layanan
1. Di Cloud Console, klik alamat email untuk akun layanan yang Anda buat.
2. Klik **Tombol**.
3. Klik **Tambahkan kunci**, lalu klik **Buat kunci baru**.
4. Klik **Buat**. File kunci JSON diunduh ke komputer Anda.
5. Klik **Tutup**.

