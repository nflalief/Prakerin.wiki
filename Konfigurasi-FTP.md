FTP (File Transfer Protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload). FTP saat ini banyak digunakan untuk melakukan pertukaran data, karena lebih mudah daripada menggunakan perangkat kabel atau fisik.


![](https://user-images.githubusercontent.com/78775747/109762384-10a6d280-7c23-11eb-8a0b-6906681a7f49.jpg)

1.Login terlebih dahulu pada Debian

2.Masukan Repository terlebih dahulu dengan perintah nano /etc/apt/sources.list, jika sudah update dengan perintah apt-get update

3. Install paket _ProFTP_ dengan memasukan perintah apt-get install proftpd

![](https://user-images.githubusercontent.com/78775747/109762651-8a3ec080-7c23-11eb-881c-212aa4f4cb3f.png)

4. Buat user baru agar bisa mengakses FTP tersebut dengan memasukan perintah adduser(namauser), kemudian buat password, setelah itu enter saja pada bagian selanjutnya,kemudian tulis y