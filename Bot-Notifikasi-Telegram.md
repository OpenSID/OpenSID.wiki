![Pengaturan Telegram](https://user-images.githubusercontent.com/57283157/139571705-f99006b6-5443-48ff-9505-96f69e45e55b.png)

Pengaturan awal membuat bot notifikasi.

1. Buka https://t.me/botfather untuk menyiapkan bot notikasi.
2. ketik /newbot
3. Ketik nama bot yg dinginkan contoh "OpenSID Notifikasi"
4. Ketik username bot yg dinginkan contoh "opensid_notifikasi_bot"
5. Copy token
6. Buka Menu Pengaturan > Aplikasi. Paste token ke bagian *Token Telegram*
7. Simpan

Pengaturan awal membuat telegram user id (satu petugas layanan/ satu user) : 
1. Buka https://t.me/userinfobot
2. Ketik /start
3. Copy *id* telgram user id ini akan digunakan untuk mengirim notifikasi user terserbut.
4. Buka Menu Pengaturan > Aplikasi. Paste id user ke bagian *Telegram User Id*
5. Simpan

Pengaturan awal membuat telegram user id (pada group petugas layanan) :
1. Buat Group Telegram Khusus Petugas Layanan Desa, jadi seluruh petugas layanan yang ada di group akan melihat notifikasi bahwa ada permohonan 
   layanan.
2. Invite/Tambah Anggota group, ketikkan @RawDataBot (untuk melihat ID group).
   Nantik setelah ditambahkan akan muncul chat, contoh sebagai berikut : 
   {
    
    "update_id": 815513263,
    "message": {
        "message_id": 933523,
        "from": {
            "id": 479735583,
            "is_bot": false,
            "first_name": "Herry Wanda",
            "last_name": "(opendesa.id)",
            "username": "Seknas_OpenDesa"
        },
        "chat": {
            "id": -795955033,
            "title": "Layanan Nagari",
            "type": "group",
            "all_members_are_administrators": true
        },
        "date": 1636534963,
        "new_chat_participant": {
            "id": 211246193,
            "is_bot": true,
            "first_name": "Telegram Bot Raw",
            "username": "RawDataBot"
        },
        "new_chat_member": {
            "id": 211246193,
            "is_bot": true,
            "first_name": "Telegram Bot Raw",
            "username": "RawDataBot"
        },
        "new_chat_members": [
            {
                "id": 211246193,
                "is_bot": true,
                "first_name": "Telegram Bot Raw",
                "username": "RawDataBot"
            }
        ]
       }
    }

3. Jadi ambil ID group (dari chat yg panjang diatas, ID group ada di "chat", seperti yang di tebalkan dibawah ini.
   },
        "chat": {
            "id": **-795955033,**
            "title": "Layanan Nagari",
            "type": "group",
            "all_members_are_administrators": true
        },
   Jadi ID group yaitu : -795955033
3. Copy *id* telegram tersebut sebagai user id, ini akan digunakan untuk mengirim notifikasi ke group tersebut.
4. Buka Menu Pengaturan > Aplikasi. Paste id user ke bagian *Telegram User Id*
5. Simpan