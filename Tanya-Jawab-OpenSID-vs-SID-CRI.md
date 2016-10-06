### Apa tujuan OpenSID?

Misi OpenSID adalah untuk membantu meningkatkan penyebaran SID ke sebanyak mungkin desa, melalui pendekatan teknis, di mana aplikasi SID dapat dikembangkan dengan gesit untuk memenuhi kebutuhan pengguna dan menyeleraskan dengan perkembangan teknologi.

OpenSID membayangkan skenario di mana aplikasi SID dapat membuat rilis baru secara cepat dan tanggap (yaitu lebih sering mengeluarkan rilis) untuk:

* Memperbaiki masalah yang ditemukan (bug)
* Mengubah sistem supaya lebih mudah dipakai
* Menyampaikan contoh template surat atau laporan yang mungkin diperoleh dari kontribusi komunitas SID
* Menambah fitur berdasarkan permintaan dari komunitas SID
* Menyelaraskan dengan perkembangan teknologi yang dipergunakan, seperti perkembangan PHP, CodeIgniter dan sebagainya

Beranjak dari misi ini, tujuan utama OpenSID adalah untuk:

1. Memudahkan pengguna menyerap rilis baru SID, dan
1. Membuka peluang bagi anggota komunitas SID yang memiliki ketrampilan pemrograman, untuk secara aktif membuat kontribusi langsung pada pengembangan perangkat lunak SID, sehingga mempercepat pengembangan aplikasi SID.

### Kenapa perlu ada OpenSID?

Strategi yang terpenting dalam menyebar luaskan SID bukan teknis, melainkan upaya memasyarakatkan SID, senantiasa melakukan penyuluhan, bimbingan dan pendampingan SID, dan mengembangkan komunitas SID yang bersemangat dan setia.

Namun, kemampuan aplikasi SID sendiri, dan kualitas dukungan teknis yang tersedia, juga turut menentukan penyebaran dan kesinambungan instalasi SID. Apabila dukungan teknis SID tidak memadai, atau perkembangan fitur dan kemampuan aplikasi SID tidak mampu mengikuti kebutuhan pengguna, maka penyebaran SID tidak akan setinggi potensi yang ada.

Dengan komunitas yang begitu besar, dan yang ingin ditingkatkan lagi, pengembangan dan pelayanan teknis perangkat lunak SID perlu lebih gesit dan tangkas untuk terus mempertahankan momentum yang ada. Untuk mencapai ini, dua strategi utama adalah:

1. Memudahkan pengguna menyerap rilis baru SID, dan
1. Membuka peluang bagi anggota komunitas SID yang memiliki ketrampilan pemrograman, untuk secara aktif membuat kontribusi langsung pada pengembangan perangkat lunak SID, sehingga mempercepat pengembangan aplikasi SID.

OpenSID diperlukan karena SID-CRI saat ini belum menerapkan ke dua strategi teknis ini. 

### Apa perbedaan OpenSID dengan SID-CRI?

Secara konsep dan fitur dasar, tidak ada perbedaan. Tujuan utama OpenSID hanya melakukan perubahan teknis struktural aplikasi SID untuk:

1. memudahkan pengguna menyerap rilis baru SID, dan
1. mendukung pengelolaan _source code_ (script) aplikasi SID di Github

Namun, karena OpenSID dikembangkan terus oleh pegiat SID, OpenSID sudah menerapkan banyak hal yang belum dirilis oleh SID-CRI, seperti:

1. perbaikan masalah yang ditemukan 
1. perubahan sederhana untuk memudahkan pengoperasian SID
1. penambahan fitur yang belum sempat dirilis oleh SID-CRI

Sampai dengan rilis v0.8, OpenSID telah menambahkan, antara lain, fitur berikut yang belum ada di rilis resmi SID-CRI:

* Menambahkan pilihan pada import excel untuk menghapus atau tidak data penduduk yang sudah ada, sehingga data yang diimport dapat ditambahkan ke data yang sudah ada
* Menyediakan kode isian untuk setiap template surat Export Doc, untuk digantikan oleh data dari form isian surat.
* Menyediakan validasi NIK pada waktu menambah atau mengubah data keluarga dan data penduduk
* Menambahkan file untuk import excel yang menyediakan daftar drop-down untuk memudahkan pengisian kode kolom data
* Menambahkan captcha pada form komentar untuk menghindari serangan pengisian form oleh robot
* Menyediakan cara mudah bagi pengguna untuk menambahkan Google API Key untuk menampilkan peta
* Tombol share ke Google Plus di tampilan artikel
* Validasi data pada form pengaturan pengguna

Untuk melihat semua perubahan yang telah dilakukan, silakan pergi ke https://github.com/eddieridwan/OpenSID/releases.

### Apakah OpenSID mau menduplikasi hasil karya CRI?

OpenSID dibangun di atas SID-CRI untuk:

1. memudahkan pengguna menyerap rilis SID baru, dan
1. mendukung pengelolaan _source code_ (script) aplikasi SID di Github

Jadi OpenSID tidak menduplikasi SID-CRI, tetapi terus mengembangkan SID untuk manfaat semua desa berlandasan SID-CRI.

### Apakah OpenSID ingin menyempurnakan SID secara aplikasi atau ingin mengembangkan SID dalam pengertian utuh?

OpenSID semata-mata inisiatif teknis. OpenSID bukan lembaga, dan tidak terlibat dalam kegiatan non-teknis seperti kegiatan memasyarakatkan SID, atau penyuluhan, bimbingan dan pendampingan SID. 

### Apakah OpenSID menggantikan SID-CRI?

OpenSID dibangun di atas SID-CRI untuk:

1. memudahkan pengguna menyerap rilis SID baru, dan
1. mendukung pengelolaan _source code_ (script) aplikasi SID di Github

Karena OpenSID dikembangkan terus oleh pegiat SID, maka OpenSID memiliki fitur dan perbaikan yang tidak ada di rilis SID-CRI. Walaupun OpenSID tidak bertujuan menggantikan SID-CRI, tetapi sementara SID-CRI belum menerapkan tambahan yang ada di OpenSID, pengguna bisa terus memanfaatkan kelebihan yang ada di OpenSID. Apabila SID-CRI nantinya menerapkan fitur dan perbaikan yang telah dilakukan di OpenSID, maka OpenSID tidak perlu diteruskan dan bisa dihentikan.

### Apakah konsep OpenSID sudah disampaikan pada CRI?

Konsep OpenSID sudah disampaikan kepada Tim SID-CRI dan sudah ditawarkan bantuan secara sukarela untuk menerapkan kedua konsep utama OpenSID:

1. memudahkan pengguna menyerap rilis SID baru, dan
1. mendukung pengelolaan _source code_ (script) aplikasi SID di Github

### Jangka panjang OpenSID bagaimana?

OpenSID dibangun di atas SID-CRI untuk:

1. memudahkan pengguna menyerap rilis SID baru, dan
1. mendukung pengelolaan _source code_ (script) aplikasi SID di Github

Karena OpenSID dikembangkan terus oleh pegiat SID, maka OpenSID memiliki fitur dan perbaikan yang tidak ada di rilis SID-CRI. Apabila SID-CRI nantinya menerapkan fitur dan perbaikan yang telah dilakukan di OpenSID, maka OpenSID tidak perlu diteruskan dan bisa dihentikan.

Sementara itu, OpenSID terus dikembangkan oleh pegiat SID dan selalu terbuka untuk usulan, permintaan dan umpan balik dari semua pengguna. Versi baru OpenSID dirilis secara rutin sesuai dengan kebutuhan pengguna.

Karena itu, aman untuk pengguna terus mempergunakan OpenSID.

### Apakah OpenSID hanya untuk belajar SID?

Tidak. Karena OpenSID adalah SID-CRI plus perbaikan dan penambahan fitur, minimal OpenSID memiliki fitur yang sama dengan SID-CRI. OpenSID juga akan selalu disesuaikan dengan versi SID-CRI baru.

OpenSID terus dikembangkan oleh pegiat SID dan selalu terbuka untuk usulan, permintaan dan umpan balik dari semua pengguna. Versi baru OpenSID dirilis secara rutin sesuai dengan kebutuhan pengguna.

Karena itu, aman untuk pengguna terus mempergunakan OpenSID.

### Siapa yang boleh menggunakan OpenSID?

Karena SID CRI adalah aplikasi _FOSS (Free and Open Source Software)_, maka OpenSID demikian juga. Dengan begitu siapa saja dapat mempergunakan OpenSID secara bebas tanpa bayaran, asal bukan untuk tujuan komersial. Bahkan tujuan OpenSID adalah untuk membantu penyebaran SID ke sebanyak mungkin desa.

### Siapa yang boleh ikut mengembangkan OpenSID?

OpenSID sengaja dikelola di Github untuk memungkinkan siapa saja untuk turut berkontribusi pada pengembangan SID. Jadi, silakan berkontribusi!



