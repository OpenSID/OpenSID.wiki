Pada menu statis, website desa sering menyediakan pilihan menu untuk menampilkan peragaan statistik. SID menyediakan beberapa peragaan statistik data penduduk yang dijelaskan di bawah.

[screen shot menu berisi pilihan peragaan statistik]

Berikut ini langkah-langkah untuk menampilkan peragaan statistik yang disediakan oleh SID:


### Peragaan Statistik Yang Tersedia

| Link | Keterangan |
|------|------------|
| statistik/0 | Pendidikan dalam KK |
| statistik/1 | Pekerjaan |
| statistik/2 | Status Perkawinan |
| statistik/3 | Agama |
| statistik/4 | Jenis Kelamin |
| statistik/5 | Warga Negara |
| statistik/6 | Status |
| statistik/7 | Golongan Darah |
| statistik/9 | Cacat |
| statistik/10 | Sakit Menahun |

			case 11: $data['stat'] = "Jamkesmas"; break;
			case 13: $data['stat'] = "Umur (Detail)"; break;
			case 15: $data['stat'] = "Umur"; break;
			case 14: $data['stat'] = "Pendidikan Sedang Ditempuh"; break;
			case 21: $data['stat'] = "Klasifikasi Sosial"; break;
			case 22: $data['stat'] = "Penerima Raskin"; break;
			case 23: $data['stat'] = "Penerima BLT"; break;
			case 24: $data['stat'] = "Penerima BOS"; break;
			case 25: $data['stat'] = "Penerima PKH"; break;
			case 26: $data['stat'] = "Penerima Jampersal"; break;
			case 27: $data['stat'] = "Penerima Bedah Rumah"; break;
			default:$data['stat'] = "Pendidikan";
