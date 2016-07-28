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

			//DATA DARI TABEL PENDUDUK
			//jika data kurang lengkap bisa di tambahkan dari fungsi "get_data_surat" pada file ini baris 151
			$buffer=str_replace("[alamat]","RT $individu[rt] / RW $individu[rw] $individu[dusun]",$buffer);
			$buffer=str_replace("[nama_ayah]","$individu[nama_ibu]",$buffer);
			$buffer=str_replace("[nama_ibu]","$individu[nama_ibu]",$buffer);
			$buffer=str_replace("[nama]","$individu[nama]",$buffer);
			$buffer=str_replace("[sex]","$individu[sex]",$buffer);
			$buffer=str_replace("[agama]","$individu[agama]",$buffer);
			$buffer=str_replace("[gol_darah]","$individu[gol_darah]",$buffer);
			$buffer=str_replace("[pekerjaan]","$individu[pekerjaan]",$buffer);
			$buffer=str_replace("[warga_negara]","$individu[warganegara]",$buffer);
			$buffer=str_replace("[no_ktp]","$individu[nik]",$buffer);
			$buffer=str_replace("*usia","$individu[umur] Tahun",$buffer);
			$buffer=str_replace("[usia]","$individu[umur] Tahun",$buffer);
			$buffer=str_replace("[no_kk]","$individu[no_kk]",$buffer);
			$buffer=str_replace("[ttl]","$individu[tempatlahir]/$tgllhr",$buffer);

			//DATA DARI FORM INPUT SURAT
			$buffer=str_replace("[nomor_surat]","$input[nomor]",$buffer);
			$buffer=str_replace("[nomor_sorat]","$input[nomor]",$buffer);
			$buffer=str_replace("[mulai_berlaku]",tgl_indo(date('Y m d',strtotime($input[berlaku_dari]))),$buffer);
			$buffer=str_replace("[tgl_akhir]",tgl_indo(date('Y m d',strtotime($input[berlaku_sampai]))),$buffer);
			$buffer=str_replace("[jabatan]","$input[jabatan]",$buffer);
			$buffer=str_replace("[nama_pamong]","$input[pamong]",$buffer);
			$buffer=str_replace("[keterangan]","$input[keterangan]",$buffer);
			$buffer=str_replace("[keperluan]","$input[keperluan]",$buffer);

