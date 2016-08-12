## T: Pada rilis OpenSID terakhir, script mana yang diubah? Takut kalau upgrade hasil editing saya hilang.

**J**: Untuk mengupgrade OpenSID, harus dilakukan secara keseluruhan, tidak bisa memilih file. Perubahan yang dilakukan biasanya mencakup beberapa file dan tidak akan jalan apabila hanya sebagian file saja yang diambil.

OpenSID dirancang supaya mudah diupgrade, asal perubahan yang dibuat oleh pengguna hanya dilakukan di folder _desa_. Pengguna dianjurkan tidak melakukan perubahan script di file SID inti (semua file selain yang di folder _desa_), karena akan hilang pada waktu mengupgrade, dan perlu diulangi lagi.

Sekiranya pengguna memerlukan perubahan pada script SID inti, sebaiknya membuat akun di http://github.com dan mendaftarkan perubahan yang diinginkan di [[https://github.com/eddieridwan/OpenSID/issues]] untuk ditambahkan oleh pegiat OpenSID pada rilis berikutnya. Kalau pengguna mempunyai script yang ingin ditambahkan, silakan dilampirkan juga.

Panduan mengupgrade OpenSID ada di [[Panduan-Update-OpenSID]].
