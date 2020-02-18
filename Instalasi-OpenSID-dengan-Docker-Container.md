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

```bash
sudo apt update
sudo apt install docker.io git
```
paket `git` diperlukan pada langkah berikutnya. Aktifkan _service_ docker dengan perintah ini

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verifikasi hasil instalasi docker dengan mengetikan perintah berikut

```bash
sudo docker info
```

agar docker dapat dieksekusi oleh user biasa, tambahkan user ke group `docker`

```bash
sudo usermod -aG docker `whoami`
```
> perintah di atas dijalankan dengan asumsi bahwa saat ini Anda sedang menggunakn user biasa. Namun jika Anda sedang menggunakan user `root`, silakan ganti *\`whoami\`* dengan nama user yang dimaksud.

Logout/exit, lalu login lagi agar perubahan yang baru saja kita lakukan dapat berfungsi.

```bash
exit
```

## 3. Instalasi Docker Compose
Docker Compose adalah alat untuk menjalankan dan mendefinisikan aplikasi berbasis docker dengan metode multi-container. Dengan Compose, kita dapat menggunakan file `docker-compose.yml` untuk mengonfigurasi service aplikasi kita. Lalu dengan satu perintah, kita membuat dan menjalankan semua _service_ dari file konfigurasi tadi.

Oke, langsung saja ke instalasinya ya...

Eksekusi perintah berikut untuk mendownload `docker-compose`

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.3/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
Beri hak akses eksekusi

```bash
sudo chmod +x /usr/local/bin/docker-compose
```
verifikasi hasil instalasinya dengan mengetikkan 

```bash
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
Default konfigurasi dari repo tersebut file `docker-compose.yml`-nya adalah sebagai berikut

```yaml
version: "3.1"
services:

  webserver:
    image: nginx:alpine
    restart: always
    depends_on:
      - php
    networks:
      - frontend
    ports:
      - 80:80
    volumes:
      - ./:/public_html
      - ./.docker/nginx.conf:/etc/nginx/nginx.conf

  php:
    networks:
      - backend
      - frontend
    build:
      context: ./
      dockerfile: .docker/Dockerfile.php
    ports:
      - 9000:9000
    depends_on:
      - db
    volumes:
      - ./:/public_html
      - ./.docker/php-fpm.conf:/usr/local/etc/php-fpm.d/www.conf

  db:
    restart: always
    build:
      context: ./
      dockerfile: .docker/Dockerfile.db
    networks:
      - backend
    environment:
      # MYSQL_ROOT_PASSWORD: rahasia
      MYSQL_RANDOM_ROOT_PASSWORD: 1
      MYSQL_DATABASE: opensid
      MYSQL_USER: opensid
      MYSQL_PASSWORD: rahasia
    volumes:
      - db_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    restart: always
    networks:
      - frontend
      - backend
    environment:
      PMA_HOST: db
      PMA_PORTS: 3306
      UPLOAD_LIMIT: 100M
      HIDE_PHP_VERSION: 1
    ports:
      - 8081:80
    volumes:
      - /sessions

volumes:
  db_data:

networks:
  frontend:
  backend:
```

lakukan perubahan jika diperlukan, misal Anda ingin mengubah password MySQL-nya, ganti `rahasia` dengan password yang lebih aman.

Selanjutnya, buat/salin folder `desa` dari `desa-contoh`

```bash
cp -a desa-contoh desa
```

pada file `desa/config/database.php`, sesuaikan konfigurasi database-nya dengan file yml tadi. Misalnya sebagai berikut

```php
$db['default']['hostname'] = 'db';
$db['default']['username'] = 'opensid';
$db['default']['password'] = 'rahasia';
$db['default']['database'] = 'opensid';
```

> *CATATAN*: db hostname harus ditulis sebagai `db`, jika tidak, aplikasi akan error karena tidak dapat terhubung dengan database. Kecuali Anda mengubah file `docker-compose.yml` pada bagian nama service db.

## 6. Jalankan Instalasi
Jika proses di atas sudah dilakukan, sekarang saatnya kita jalankan proses deployment-nya.

```bash
docker-compose up --build
```

Tunggu hingga sekitar 10-30 menit. Kecepatannya tentunya tergantung dari spesifikasi server Anda dan koneksi internet yang digunakan. Setelah selesai, silakan akses melalui browser di url http://localhost atau http://ip-server

Sekian!

## 
- Jika ada pertanyaan, silakan ajukan melalui issue berikut https://github.com/OpenSID/OpenSID/issues/431 
- Saya [Samsul Ma'arif](https://github.com/samsulmarif) akan bantu jawab di masa senggang.