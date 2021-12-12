# Hal yang perlu diperhatikan saat melakukan PR dan merge : 
### 1. Validasi inputan pengguna.
Contoh : 
```php
$keterangan = $this->input->post('keterangan');
```
ubah menjadi
```php
$keterangan = htmlspecialchars($this->input->post('keterangan'));
```

### 2. Gunakan query builder ci3, kurangi menggunakan query native.
Contoh : 
```php
$sql = "SELECT * FROM users WHERE username = '" . $username . "';
$this->db->query($sql)->result();
```
ubah menjadi
```php
$this->db->get_where('users', ['username' => $username])->result();
```
### 3. Cegah akses langun File2 penting seperti surat, dokumen warga yang ada di folder desa.
Contoh
```
<a href="<?= base_url('desa/arsip/nama_surat.rtf'); ?>">Unduh Surut</a>
```
menjadi
```php
<a href="<?= site_url('unduh_surat/$slug'); ?>">Unduh Surut</a>
```
### 4. Lainnya.


# Artikel terkait
1. https://www.niagahoster.co.id/blog/tips-php-security/
2. https://snyk.io/blog/prevent-php-code-injection/