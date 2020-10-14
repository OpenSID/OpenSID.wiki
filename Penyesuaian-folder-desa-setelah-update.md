Dalam beberapa kasus, ada hal yang tidak bisa dilakukan oleh sistem di OpenSID scr otomatis dan harus dilakukan oleh pengguna itu sendiri secara manual. Hal ini biasanya berhubungan dengan folder desa, seperti :
* Perubahan format tempalate tema.
* Perubahan format tempalate surat.
* dll.

Misalnya saja pada rilis terbaru ada ubahan format `template-surat` yang dilakukan oleh OpenSID dan harus juga diikuti oleh desa pengguna jika melakukan update.

### Upgrade Template Surat Desa
## v20.07 ke v20.08
Untuk melakukan upgrade, yang perlu anda lakukan adalah:
 
**Langkah 1**: Bakcup Folder Desa dan Backup Database
Untuk melakukan langkah tersebut, bisa dilakukan dari menu Pengaturan Database

**Langkah 2**: Update File-file Aplikasi OpenSID
Timpa seluruh file yang ada di dalam folder dimana kode-kode aplikasi OPENSID berada

**Langkah 3**: Jalankan Migrasi Database
Dilakukan melalui menu Penagaturan Database - Migrasi DB - Migrasi DB

**Langkah 4**: Update Folder **`template-surat`**
Dikarenakan ada penyesuaian pada kode-kode yang berhubungan dengan surat, maka perlu melakukan update folder `template-surat` dengan cara menimpa folder `template-surat` dari folder dimana aplikasi OPENSID berada ke dalam folder DESA. Untuk yang menggunakan template surat hasil modifikasi sendiri, maka perlu dilakukan perubahan dengan mengganti/menghapus kode/script yang ada pada file **`[nama_surat_hasil_ubahan].php`**, seperti di bawah ini :
```
	<section class="content-header">
		<h1>Surat Domisili Usaha Non Warga</h1>
		<ol class="breadcrumb">
			<li><a href="<?= site_url('hom_sid')?>"><i class="fa fa-home"></i> Home</a></li>
			<li><a href="<?= site_url('surat')?>"> Daftar Cetak Surat</a></li>
			<li class="active">Surat Domisili Usaha Non Warga</li>
		</ol>
	</section>
```
menjadi :

**```<?php $this->load->view("surat/form/breadcrumb.php"); ?>```**
