# MINI PROJECT 2
> Eko Satrio Wibowo
> (2509116028)
> Sistem Informasi A 2025

Flowchart :
<img width="820" height="1150" alt="IMG_0267 1" src="https://github.com/user-attachments/assets/b9a062a1-d113-4ee0-a429-6976094b3549" />


**SEBAGAI USER =====================================================================**
1. JIka masuk sebagai user, tampilannya akan sepertin ini
<img width="267" height="397" alt="image" src="https://github.com/user-attachments/assets/d8ba6b35-af3b-4086-8615-6fc82ebf2309" />

2. Apabila memilih menu 1, user akan diminta memilih bilik yang ia pakai
<img width="296" height="478" alt="image" src="https://github.com/user-attachments/assets/34fe70c2-e204-4c19-8fab-21324c63ae4b" />

3. Apabila memilih menu 2, user akan diminta memasukkan bilik yang ia pakai dan mengubah status bilik
<img width="263" height="469" alt="image" src="https://github.com/user-attachments/assets/f185dd7c-bb04-4edb-87ac-0088648a6f43" />

4. Apabila memilih menu 3, otomatis harus mengisi ulang username dan password atau program diberhentikan.
<img width="286" height="149" alt="image" src="https://github.com/user-attachments/assets/ee6c1f35-3c61-4a4b-944c-a19a90516359" />



**SEBAGAI ADMIN ====================================================================**

1. Apabila masuk sebagai admin, maka tampilan seperti ini
<img width="239" height="398" alt="image" src="https://github.com/user-attachments/assets/a3019d64-7741-4f2c-a17d-a953317135b4" />

2. Apabila memilih menu 1 lalu memasukkan angka baru, bilik baru akan muncul
<img width="253" height="477" alt="image" src="https://github.com/user-attachments/assets/663fb188-3095-4625-8456-ea0efc7ca8eb" />

3. Apabila memilih menu 2, admin dapat mengubah status bilik sesuai yang diinginkan
<img width="376" height="527" alt="image" src="https://github.com/user-attachments/assets/a3a43f3b-34b5-41d6-8a09-70a016f2df03" />

4. Apabila memilih menu 3, admin dapat menghapus bilik yang diinginkan
<img width="274" height="477" alt="image" src="https://github.com/user-attachments/assets/5e5170ce-72b8-4824-a93f-e86a9df9db57" />

5. Apabila memilih menu 4, otomatis harus mengisi ulang username dan password atau program diberhentikan.
<img width="260" height="160" alt="image" src="https://github.com/user-attachments/assets/f61c3489-eca1-4e6f-8d5c-e75cc722dda8" />


- Apabila memasukkan bilik yang sedang tersedia akan keluar menu tampilan seperti ini.
<img width="258" height="353" alt="image" src="https://github.com/user-attachments/assets/f956f931-73c0-446c-8c39-d6e21bd97d46" />

- Apabila username dan pass tidak sesuai akan seperti ini.
<img width="296" height="90" alt="image" src="https://github.com/user-attachments/assets/79dba5c0-9dcf-4947-aabb-d61cee9414c8" />


coding :

```
# data untuk login
users = {
    "admin": {"password": "admin", "role": "admin"},
    "user": {"password": "user", "role": "Pengguna"}
}

# data bilik
bilik = {i: "Tersedia" for i in range(1, 7)}

# read dan update bilik
def read_bilik():
    print("\n===== STATUS BILIK =====")
    for no, status in sorted(bilik.items()):
        print(f"Bilik {no} : {status}")
    print("========================\n")

def update_bilik(nomor, status):
    if nomor in bilik:
        bilik[nomor] = status
        print(f"Bilik {nomor} → {status}")
    else:
        print("Bilik tidak ditemukan!")

#menu akses admin
def menu_admin():
    while True:
        read_bilik()
        print("\n=== MENU ADMIN ===")
        print("1. Tambah Bilik")
        print("2. Ubah Status Bilik")
        print("3. Hapus Bilik")
        print("4. Logout")
        print("======================")
        pilih = input("Pilih: ")
        if pilih == "1":
            nomor = int(input("Nomor bilik baru: "))
            bilik[nomor] = "Tersedia"
        elif pilih == "2":
            nomor = int(input("Nomor bilik: "))
            status = input("Status (Tersedia/Terpakai): ")
            update_bilik(nomor, status.capitalize())
        elif pilih == "3":
            nomor = int(input("Nomor bilik yang dihapus: "))
            bilik.pop(nomor, None)
        elif pilih == "4":
            break
        else:
            print("Pilihan tidak valid!")

def menu_pengguna():
    while True:
        read_bilik()
        print("\n=== MENU PENGGUNA ===")
        print("1. Masuk Bilik")
        print("2. Keluar Bilik")
        print("3. Logout")
        print("======================")
        pilih = input("Pilih: ")
        if pilih == "1":
            nomor = int(input("Nomor bilik: "))
            if bilik.get(nomor) == "Tersedia":
                update_bilik(nomor, "Terpakai")
            else:
                print("Maaf, bilik tidak tersedia atau sedang digunakan!")
        elif pilih == "2":
            nomor = int(input("Nomor bilik: "))
            if bilik.get(nomor) == "Terpakai":
                update_bilik(nomor, "Tersedia")
            else:
                print("Bilik tidak sedang dipakai!")
        elif pilih == "3":
            break
        else:
            print("Pilihan tidak valid!")

# untuk login
def login():
    username = input("Username: ")
    password = input("Password: ")
    if username in users and users[username]["password"] == password:
        role = users[username]["role"]
        print(f"Login sebagai {role}")
        if role.lower() == "admin":
            menu_admin()
        else:
            menu_pengguna()
    else:
        print("Login gagal!")

# main menu
if __name__ == "__main__":
    while True:
        login()
        if input("Masuk lagi? (lanjut/stop): ").lower() != 'lanjut':
            print("Program selesai.")
        break

```



