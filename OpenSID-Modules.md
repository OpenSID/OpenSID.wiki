Syarat Penerapan Modules di OpenSID :
* Struktur mengikuti struktur https://github.com/OpenSID/modules-template.
* Modul tidak mempengaruhi tabel database modul lain. Jika ada perubahan data terkait tabel tsb, buat tabel sendiri dan buat relasi ke tabel tsb.
* Modul tidak menghapus data atau file diluar akses modul itu sendiri, misalnya menghapus data penduduk dan fotonya.
* Modul diunggah ke layanan, jika free tidak perlu dienkripsi, jika berbayar yang dienkripsi hanya controllernya saja.
* Tidak menyematkan sesuatu yang berbahaya (malware, backdoor, dll) pada modul tsb, akan ditinjau ulang jika terdapat laporan penyalah gunaan tsb.
* Aktivasi modul berbayar dilakukan 1 pintu, yakni di server layanan.
