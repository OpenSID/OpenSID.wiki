# Geolocation pada Lokasi/Wilayah Administratif, Rumah Penduduk, Lokasi,Garis,Area

Geolocation adalah identifikasi lokasi geografis suatu perangkat, seperti ponsel, gadget, laptop, server dll, dengan menggunakan GPS atau NETWORK provider (BTS triangulate/IP address/Wifi).

1. Aktifkan mode Geolocation di perangkat :
* Di Laptop browser, mis. Chrome : Klik "allow" jika ada notifikasi "Know your location"
* Di Android/iPhone, mis. Android : Settings -> Personal -> Location -> ON

2. Di OpenSID, mis. untuk mengisi koordinat lokasi penduduk : 
1.Kependudukan -> 2.Penduduk -> 3.Klik Pilih Aksi -> 4.Lihat Lokasi Tempat Tinggal -> 5. Klik Ubah -> 6.Lakukan Marking posisi -> 6.Simpan -> 7.Ulangi Step 3-6

Jika ingin mengembalikan data kordinat yg sudah berisi data, klik "Reset" sebelum klik 'Simpan'
Sebaiknya menjalankan fitur ini di titik lokasinya langsung (mis. di rumah penduduk) sehingga kordinat berisi data yg sebenarnya (mis. jika melakukan pengisian lokasi rumah penduduk di kantor desa, maka geolocation akan mendeteksi kordinat kantor desa sebagai kordinat lokasi rumah penduduk).
Keakurasian kordinat lokasi bervariasi tergantung dari jenis perangkat dan kondisi geografis, dari 4-12 meter (GPS chipset - level standar) atau 100-? meter (NETWORK).