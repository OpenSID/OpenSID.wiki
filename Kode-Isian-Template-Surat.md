### Data Surat

| Kode isian | Keterangan |
|------------|------------|
| [kode_surat] | Kode surat seperti tertulis di tabel _Master Surat_ |
| [judul_surat] | Judul surat seperti tertulis di tabel _Master Surat_ |
| [tgl_surat] | Tanggal surat, yaitu tanggal surat di-download |
| [tahun] | Tahun surat di-download |

### Data Dari Konfigurasi Desa

Data untuk kode isian berikut diambil dari halaman _Identitas Desa_.

| Kode isian | Keterangan |
|------------|------------|
| [kode_desa] | Kode desa |
| [nama_kabupaten] | Nama kabupaten |
| [nama_kecamatan] | Nama kecamatan |
| [nama_kepala_camat] | Nama Kepala Kecamatan |
| [nip_kepala_camat] | NIP Kepala Kecamatan |
| [nama_desa] | Nama desa |
| [kode_pos] | Kode pos desa |
| [alamat_desa] | Alamat kantor desa beserta kode pos |

### Data Penduduk

Data untuk kode isian berikut diambil dari data penduduk yang meminta surat.

| Kode isian | Keterangan |
|------------|------------|
| [alamat] | Alamat penduduk termasuk RW, RT dan dusunnya |
| [nama_ayah] | Nama ayah penduduk |
| [nama_ibu] | Nama ibu penduduk |
| [nama] | Nama penduduk |
| [sex] | Jenis kelamin penduduk |
| [gol_darah] | Golongan darah penduduk |
| [pekerjaan] | Pekerjaan penduduk |
| [warga_negara | Kewarganegaraan penduduk |
| [no_ktp] | Nomor KTP penduduk |
| [usia] | Usia penduduk sekarang |
| [no_kk] | Nomor Kartu Keluarga penduduk |
| [tempat_tgl_lahir] | Tempat dan tanggal lahir penduduk |

			//DATA DARI FORM INPUT SURAT
			$buffer=str_replace("[nomor_surat]","$input[nomor]",$buffer);
			$buffer=str_replace("[nomor_sorat]","$input[nomor]",$buffer);
			$buffer=str_replace("[mulai_berlaku]",tgl_indo(date('Y m d',strtotime($input[berlaku_dari]))),$buffer);
			$buffer=str_replace("[tgl_akhir]",tgl_indo(date('Y m d',strtotime($input[berlaku_sampai]))),$buffer);
			$buffer=str_replace("[jabatan]","$input[jabatan]",$buffer);
			$buffer=str_replace("[nama_pamong]","$input[pamong]",$buffer);
			$buffer=str_replace("[keterangan]","$input[keterangan]",$buffer);
			$buffer=str_replace("[keperluan]","$input[keperluan]",$buffer);

