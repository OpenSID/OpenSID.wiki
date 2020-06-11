### **Penggunaan Session**
* Jika 1 atau 2 session
```
$data['per_page'] = $this->session->per_page;
```

* Jika lebih dari 2 session
```
private $_list_session;

$this->_list_session = ['status_dasar', 'sex', 'dusun', 'rw', 'rt', 'cari', 'kelas', 'filter', 'id_bos', 'judul_statistik', 'bantuan_keluarga'];

foreach ($this->_list_session as $list)
{
	$data[$list] = $this->session->$list ?: '';	
}
```

* Unset session
```
$this->session->unset_userdata($this->_list_session);
```