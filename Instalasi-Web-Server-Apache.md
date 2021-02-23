## Apache

![](https://user-images.githubusercontent.com/78775747/108833898-04f25500-7600-11eb-8d94-741cd01a4e9d.jpg)

  Apache adalah salah satu dari jenis-jenis webserver yang dapat dijalankan di berbagai sistem operasi seperti Linux,Unix,Microsoft Windows dan lain-lain yang digunakan untuk melakukan pengaturan fasilitas web menggunakan sebuah protokol yang disebut HTTP(Hypertext Transfer Protocol)
Adapun kelebihan dan kekurangan webserver apache :

### Kelebihan

1.Open-source dan gratis, bahkan untuk tujuan komersial.

2.Software yang andal dan stabil.

3.Patch keamanan yang terus-menerus diperbarui.

4.Fleksibel karena memiliki struktur berbasis modul.

5.Kemudahan konfigurasi dan tidak sulit bagi pemula.

6.Lintas platform (dapat berfungsi baik di server Unix maupun Windows).

7.Pun dapat digunakan di situs WordPress.

8.Komunitasnya besar dan memudahkan pengguna jika menemukan masalah.

### Kekurangan

1.Terjadi gangguan pada performa jika suatu website menerima traffic dengan jumlah sangat tinggi.

2.Terlalu banyak opsi konfigurasi yang bisa mengarah ke rentannya keamanan.

1. Login terlebih dahulu

2. Selanjutnya install apache dengan memasukan perintah
> apt-get install apache2

![](https://user-images.githubusercontent.com/78775747/108803277-e4f56e00-75cc-11eb-9aa0-d693574089b7.png)

3.jika sudah menginstall cek apache apkah sudah bisa melakukan untuk koneksi dengan memasukan perintah
> systemctl stsatus apache2 

![](https://user-images.githubusercontent.com/78775747/108829315-98c12280-75fa-11eb-9925-5fd83870e383.png)

4.Selanjutnya buka browser lalu ketik alamat IP Server kalian untuk mengecek server untuk memastikan berfungsi dengan benar

![](https://user-images.githubusercontent.com/78775747/108829422-bf7f5900-75fa-11eb-9955-b46710f7d8b5.png)

5.Selanjutnya masuk kedalam direktori _www_ dengan memasukan perintah
> cd /var/www/

untuk melihat isi dalam direktori tersebut 
> ls -lah

![](https://user-images.githubusercontent.com/78775747/108829625-fa818c80-75fa-11eb-8fb8-35413dab369e.png)

6.selanjutnya buat folder dengan memasukan perintah
> mkdir (namafolder)

![](https://user-images.githubusercontent.com/78775747/108829698-1422d400-75fb-11eb-9550-38546ea0818b.png)

7.Selanjutnya untuk mengubah permission file masukan perintah 
> chmod -R 755 (namafile)

![](https://user-images.githubusercontent.com/78775747/108829795-33216600-75fb-11eb-9654-bf1d54db01f4.png)

8.Selanjutnya masuk kedalam file yang sudah dibuat sebelumnyadengan memasukan perintah
> cd (namafile)

untuk masuk kedalam file direktori tersebut masukan perintah 
> touch filetest.txt

![](https://user-images.githubusercontent.com/78775747/108829933-5d732380-75fb-11eb-962e-9c708366329f.png)

Setelah masuk kedalam direktori tersebut masukan nama nama file dan server seperti dibawah ini

![](https://user-images.githubusercontent.com/78775747/108830072-872c4a80-75fb-11eb-892c-e8b8a2da4d12.png)

9.Selanjutnya masuk kedalam folder apache dengan perintah 
> cd /etc/apache2

> cd sites-available

untuk melihat isi dari folder tersebut masukan perintah 
> ls -lah

![](https://user-images.githubusercontent.com/78775747/108830188-a88d3680-75fb-11eb-87f7-b55d4a6d9368.png)

10.kemudaian masukan perintah perintah "cp.."
>  cp 000-default.conf (namafile).conf

untuk mencopy file yang sudah dibuat sebelumnya

![](https://user-images.githubusercontent.com/78775747/108830285-c2c71480-75fb-11eb-9a19-9b876773a4ef.png)

11.selanjutnya untuk mengedit folder nano masukan perintah
> nano (namafile).conf

tambahkan nama file disamping html

![](https://user-images.githubusercontent.com/78775747/108830374-dd998900-75fb-11eb-9b8f-5d2f7ec77fc7.png)

12.setelah itu reload dengan memasukan perintah 
> systemctl reload apache2

![](https://user-images.githubusercontent.com/78775747/108830445-f609a380-75fb-11eb-9f3e-07c3a3d642b7.png)

13.kemudian masukan perintah direktori www dengan perintah lalu pindahkan file kedalam folder html 
> cd /var/www/

> mv oviv -t html

> ls -lah

![](https://user-images.githubusercontent.com/78775747/108830506-0a4da080-75fc-11eb-821e-d9ece31b49b2.png)

14.Selanjutnya masuk kedalam folder html dengan perintah 
> cd html

lalu untuk melihat isi yang ada pada folder tersebut

> ls -lah

![](https://user-images.githubusercontent.com/78775747/108830622-31a46d80-75fc-11eb-803a-46fa3e8afe3a.png)

15.Selanjutnya reload kembali dengan perintah 
> systemctl reload apache2

![](https://user-images.githubusercontent.com/78775747/108831228-67e1ed00-75fc-11eb-8787-8b661a8fa418.png)

16.Selanjutnya buka browser ketik IP yang sebelumnya dibuat untuk menegcek sistem berhasil dengan benar
> IP/namafile/

lalu klik filetest.txt

![](https://user-images.githubusercontent.com/78775747/108831288-7d571700-75fc-11eb-801b-815277613463.png)

![](https://user-images.githubusercontent.com/78775747/108831300-81833480-75fc-11eb-98ba-285ac841ba95.png)