![](https://user-images.githubusercontent.com/78775747/109762384-10a6d280-7c23-11eb-8a0b-6906681a7f49.jpg)

   FTP (File Transfer Protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload). FTP saat ini banyak digunakan untuk melakukan pertukaran data, karena lebih mudah daripada menggunakan perangkat kabel atau fisik.

1.Login terlebih dahulu pada Debian

2.Masukan Repository terlebih dahulu dengan perintah nano /etc/apt/sources.list, jika sudah update dengan perintah apt-get update

3. Install paket _ProFTP_ dengan memasukan perintah apt-get install proftpd

![](https://user-images.githubusercontent.com/78775747/109762651-8a3ec080-7c23-11eb-881c-212aa4f4cb3f.png)

4. Buat user baru agar bisa mengakses FTP tersebut dengan memasukan perintah adduser(namauser), kemudian buat password, setelah itu enter saja pada bagian selanjutnya,kemudian tulis y

![](https://user-images.githubusercontent.com/78775747/109768927-1ce35d80-7c2c-11eb-9b2f-c9fc241a0c14.png)

5.Pindah ke direktori proftpd dengan memasukan perintah cd/etc/proftpd

![](https://user-images.githubusercontent.com/78775747/109769302-967b4b80-7c2c-11eb-8e4c-5091a28d24d1.png)

6.Buat direktori baru dengan memasukan perintah mkdir(namafolder)

![](https://user-images.githubusercontent.com/78775747/109769464-d0e4e880-7c2c-11eb-89ec-c273b3c5d84b.png)

7.Ubah permission dengan memasukan perintah chmod 655 (namafolder)

![](https://user-images.githubusercontent.com/78775747/109769580-fd006980-7c2c-11eb-8a68-d59b8fa17be7.png)

8.Buat grup dengan memasukan perintah addgroup(namafolder)

![](https://user-images.githubusercontent.com/78775747/109769592-012c8700-7c2d-11eb-9b77-1a5c22bbf92b.png)

9.Restart FTP dengan memasukan perintah systemctl restart proftpd

![](https://user-images.githubusercontent.com/78775747/109769597-04c00e00-7c2d-11eb-9444-eaffcbc047ed.png)

10.Cek status FTP apakah sudah running apa belum dengan memasukan perintah  systemctl status proftpd

![](https://user-images.githubusercontent.com/78775747/109769616-0984c200-7c2d-11eb-9f04-9860cffa2888.png)

## Pengujian

1.Buka WinSCP yang sudah di install. login dengan memasukan ip address pada bagian hostname, setelah itu masukan username dan password yang sudah dibuat

![](https://user-images.githubusercontent.com/78775747/109770447-2bcb0f80-7c2e-11eb-9a8a-007d438f27e2.png)

2.Transferfile dari manager ke FTP server dengan cara di-drag filenya

![](https://user-images.githubusercontent.com/78775747/109770482-35547780-7c2e-11eb-9907-f913ec97ee21.png)

![](https://user-images.githubusercontent.com/78775747/109770521-40a7a300-7c2e-11eb-886d-8cf04ed7f2ca.png)

klik ok untuk mentransfernya

![](https://user-images.githubusercontent.com/78775747/109770536-443b2a00-7c2e-11eb-833e-dcc97992b360.png)

3.Kemudian buka FTP server pada browser dengan menulis contoh ftp://ipaddress atau ftp://192.168.43.27 masukan username dan password  yang telah dibuat sebelumnya

![](https://user-images.githubusercontent.com/78775747/109770552-48674780-7c2e-11eb-9cbb-d2fca7de239e.png)

4.Jika tampilan sudah seperti dibawah ini, download file tersebut dengan mmengklik file tersebut

![](https://user-images.githubusercontent.com/78775747/109770569-4d2bfb80-7c2e-11eb-858e-ede04140534b.png)

![](https://user-images.githubusercontent.com/78775747/109770585-51581900-7c2e-11eb-8359-feb2869334a4.png)

