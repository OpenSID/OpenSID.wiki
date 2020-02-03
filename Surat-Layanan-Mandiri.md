## Menyesuaikan surat untuk layanan mandiri

Permohonan surat melalui Layanan Mandiri adalah fitur premium.

Tidak semua surat cocok untuk disediakan melalui Layanan Mandiri. Khususnya, surat yang memerlukan data dari pihak selain warga pemohon (seperti data saksi atau pelapor), sebaiknya tidak disediakan, karena akan membuka celah pelanggaran privasi data. Untuk surat seperti itu, sebaiknya pemohon diharuskan datang langsung ke kantor desa. 

Untuk surat yang cocok disediakan melalui Layanan Mandiri, surat tersebut harus mengikuti format teknis yang memungkinkan digunakan melalui Layanan Mandiri. 

Form surat harus mengikuti template seperti yang digunakan oleh `surat/surat_ket_pengantar/surat_ket_pengantar.php`. Secara khusus, bagian surat seperti terlihat di gambar berikut, harus mengikut sertakan nama class `tdk-permohonan tdk-periksa`.

<img width="1263" alt="surat-layanan-mandiri-1" src="https://user-images.githubusercontent.com/249563/73642685-4008aa00-46c6-11ea-9732-ed4f29642585.png">

Kalau anda ingin mengubah surat bawaan sistem yang belum disesuaikan untuk Layanan Mandiri, ubah form suratnya mengikuti contoh di atas.

Kalau anda membuat surat sendiri, sebaiknya sebagai dasarnya gunakan template form yang dihasilkan setelah anda menambah surat baru melalui menu _Layanan Surat > Pengaturan Surat_ (lihat [[Pengaturan-Surat]]).