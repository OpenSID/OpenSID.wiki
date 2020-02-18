**WIP**

Panduan ini khusus untuk teman-teman yang tertarik untuk melakukan instalasi OpenSID dengan Docker. **Docker** merupakan sebuah aplikasi yang bersifat open source yang berfungsi sebagai wadah/container untuk membungkus/memasukkan sebuah perangkat lunak secara lengkap beserta semua hal yang dibutuhkan oleh perangkat lunak tersebut agar dapat berfungsi. Dengan Docker, seorang developer maupun sysadmin dapat membangun, mengemas, dan menjalankan aplikasi di mana pun dengan cepat dan efisien. 

1. Kebutuhan Sistem
2. Instalasi Docker
3. Instalasi Docker Compose
4. Clone repository
5. Siapkan konfigurasi
6. Jalankan Instalasi

## 1. Kebutuhan Sistem
Docker sendiri dapat berjalan lancar di server VPS dengan RAM 1GB dan 1 vCPU, namun sangat direkomendasikan menggunakan spesifikasi yang lebih besar.

Pada panduan ini dibuat menggunakan spesifikasi sebagai berikut:

| Komponen  | Spesifikasi  |
|---|---|
| OS  | Ubuntu 18.04  |
| RAM  | 1GB  |
| CPU  | 1 core  |
| HDD  | 20GB  |

Namun dapat pula diterapkan di server dengan OS apapun.

## 2. Instalasi Docker
Langkah instalasi Docker dapat dibaca di https://docs.docker.com/install/

khususnya untuk Ubuntu dapat dilakukan dengan mengetikkan perintah-perintah berikut di terminal

```
sudo apt update
sudo apt install docker.io git
```
paket `git` diperlukan pada langkah berikutnya. Verifikasi hasil instalasi docker dengan mengetikan perintah berikut

```
docker info
```


## 3. Instalasi Docker Compose
Docker Compose adalah alat untuk menjalankan dan mendefinisikan aplikasi berbasis docker dengan metode multi-container. Dengan Compose, kita dapat menggunakan file `docker-compose.yml` untuk mengonfigurasi service aplikasi kita. Lalu dengan satu perintah, kita membuat dan menjalankan semua _service_ dari file konfigurasi tadi.

Oke, langsung saja ke instalasinya ya...

Eksekusi perintah berikut untuk mendownload `docker-compose`

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.3/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
Beri hak akses eksekusi

```
sudo chmod +x /usr/local/bin/docker-compose
```
verifikasi hasil instalasinya dengan mengetikkan 

```
docker-compose
```

Selengkapnya untuk instalasi docker compose dapat merujuk ke https://docs.docker.com/compose/install/

## 4. Clone repository
Sembari menanti PR [#2677](https://github.com/OpenSID/OpenSID/pull/2677) di-merge, kita unduh/clone dari repository berikut yang telah tersedia konfigurasi docker-nya

```
git clone -b docker-deployment https://github.com/samsulmaarif/OpenSID.git
cd OpenSID
```

## 5. Siapkan konfigurasi

## 6. Jalankan Instalasi