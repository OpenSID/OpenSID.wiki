`<p style="text-align: justify;">Pernahkah Anda disibukkan dengan proses <em>install</em> maupun <em>update</em> OpenSID dengan cara hapus dan <em>paste</em> dengan folder yang baru untuk melakukan hal tersebut? kali ini saya akan mencoba membantu melakukan instalasi maupun <em>update</em> OpenSID di <em>windows</em> menggunakan Git.</p>
<p style="text-align: justify;">Langkah ini diperuntukkan bagi Anda yang sudah memiliki <em>webserver</em>, baik itu xampp, wamp, dsb dan sudah melakukan import contoh data awal ke database phpmysql.</p>
<p style="text-align: justify;">Jika di komputer anda belum pernah <em>install</em> Git, silakan <em>download</em> melalui <em>website</em> resminya di <a href="https://git-scm.com/" target="_blank" rel="noopener">git-scm.com</a> kemudian lakukan <em>install</em> dengan klik next&gt;next&gt;finish ke komputer anda (ini hanya dilakukan sekali bagi yang belum pernah <em>install</em> git di komputer).</p>
<p style="text-align: justify;">Untuk memastikan Git sudah terinstall, silahkan buka CMD atau PowerShell, kemudian ketik perintah:</p>
<ul>
    <li style="text-align: justify;"><code>git --version</code></li>
</ul>
<p>sehingga muncul keterangan seperti gambar di bawah ini.</p>
<p><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.natairaya.desa.id/assets/../desa/upload/media/git2.png" alt="" width="426" height="168" /></p>
<p style="text-align: justify;">Baiklah, kita dapat langsung lakukan <em>install</em> dan <em>update</em> OpenSID dengan sangat mudah. Di bawah ini ada 2 cara yang akan saya lakukan, yaitu:</p>
<ol style="text-align: justify;">
    <li><em>Install</em> OpenSID menggunakan Git.</li>
    <li><em>Update</em> OpenSID menggunakan Git.</li>
</ol>
<h3 id="download-git" style="text-align: justify;">Install OpenSID</h3>
<p style="text-align: justify;">Masih di halaman CMD atau PowerShell tadi, masuk ke folder "htdocs" sesuai dengan lokasi localhost yang ada di komputer anda. Misal di C:\xampp\htdocs dengan cara "cd" untuk masuk folder dan "cd.." untuk keluar folder (mundur).</p>
<p style="text-align: justify;">Namun dalam contoh kali ini, lokasi localhost saya berada di C:\OpenSID\htdocs</p>
<p style="text-align: justify;">Untuk konfigurasi awal, silakan ketik:</p>
<ul>
    <li style="text-align: justify;"><code>git config --global user.name "username_anda"</code> lalu tekan enter</li>
    <li style="text-align: justify;"><code>git config --global user.email "email_anda"</code> lalu tekan enter lagi.</li>
</ul>
<p style="text-align: justify;">dan berikut adalah perintah utama untuk proses <em>install</em> OpenSID nya.<code></code></p>
<ul>
    <li style="text-align: justify;"><code>git clone https://github.com/OpenSID/OpenSID.git "buat_folder"</code> lalu tekan enter.</li>
</ul>
<p style="text-align: justify;">Tunggu sampai proses selesai, seperti gambar di bawah ini.<code></code></p>
<p style="text-align: justify;">Untuk yang pernah menggunakan <em>installer</em> yang mana OpenSID nya langsung di htdocs, langkah untuk memulainya adalah dengan menghapus folder htdocs beserta isinya (jangan lupa backup folder desa), dan saat proses <em>install</em> menggunakan perintah git clone seperti di atas dengan folder "htdocs"</p>
<p><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.natairaya.desa.id/assets/../desa/upload/media/git3.png" width="600" height="427" /></p>
<p style="text-align: justify;">Proses <em>install</em> Tema juga sama dengan cara di atas. Misal kita ingin <em>install</em> Tema Natra, ketik perintah berikut:</p>
<ul>
    <li style="text-align: justify;"><code>git clone https://github.com/OpenSID/tema-natra.git "buat_folder_tema"</code> lalu tekan enter.</li>
</ul>
<p>berikut gambar hasilnya.</p>
<p><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.natairaya.desa.id/assets/../desa/upload/media/git5.png" width="600" height="249" /></p>
<p style="text-align: justify;">Proses <em>install</em> selesai. Berikut hasil yang telah kita lakukan perintah di atas.</p>
<p><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.natairaya.desa.id/assets/../desa/upload/media/git7_1.png" width="600" height="338" /></p>
<h3 id="download-git">Update OpenSID</h3>
<p style="text-align: justify;">Untuk proses <em>update</em>, baik itu <em>update</em> OpenSID maupun Tema Natra, lakukan perintah berikut:</p>
<ul>
    <li style="text-align: justify;"><code>git pull</code></li>
</ul>
<p style="text-align: justify;">Pastikan perintah di atas berada pada folder yang akan kita update. Misal kita ingin update OpenSID maka ketik perintah tersebut di folder C:\OpenSID\htdocs\opensid</p>
<p style="text-align: justify;">Berikut contoh <em>update</em> Tema Natra. Tunggu sampai proses update selesai seperti gambar di bawah ini.</p>
<p><img style="display: block; margin-left: auto; margin-right: auto;" src="https://www.natairaya.desa.id/assets/../desa/upload/media/git8.png" width="600" height="254" /></p>
<p style="text-align: justify;">Demikian cara <em>install</em> maupun <em>update</em> OpenSID di komputer windows, hal tersebut juga dapat dilakukan di hosting melalui menu "terminal" yang ada di cpanel.</p>
<p style="text-align: justify;">Semoga bermanfaat.</p>`