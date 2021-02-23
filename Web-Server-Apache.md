1.Login terlebih dahulu

2.Kemudian masukan perintah : **apt-get install apache2** untuk menginstall paket apache-nya tunggu intalasi sampai selesai

![](https://user-images.githubusercontent.com/78775747/108803277-e4f56e00-75cc-11eb-9aa0-d693574089b7.png)

3.Jika sudah selesai masukan perintah **systemctl status apache2** untuk mengecek apakah apache sudah bisa atau tidak untuk melakukan koneksi

![](https://user-images.githubusercontent.com/78775747/108829315-98c12280-75fa-11eb-9925-5fd83870e383.png)

4.Selanjutnya buka browser lalu ketik alamat IP Server kalian untuk mengecek server untuk memastikan berfungsi dengan benar

![](https://user-images.githubusercontent.com/78775747/108829422-bf7f5900-75fa-11eb-9955-b46710f7d8b5.png)

5.Lalu masukan perintah **cd /var/www/** kemudian ls-lah untuk melihat file yang ada dalam folder tersebut

![](https://user-images.githubusercontent.com/78775747/108829625-fa818c80-75fa-11eb-8fb8-35413dab369e.png)

6.Selanjutnya buat folder dengan perintah **mkdir -p (namafile)**

![](https://user-images.githubusercontent.com/78775747/108829698-1422d400-75fb-11eb-9550-38546ea0818b.png)

7.Selanjutnya masukan perintah **chmod -R 755 (namafile)** untuk mengubah permission pada suatu file

![](https://user-images.githubusercontent.com/78775747/108829795-33216600-75fb-11eb-9654-bf1d54db01f4.png)

8.Kemudian masuk kedalam folder yang sudah dibuat dengan perintah **cd (namafile)** kemudian ketik **touch filetest.txt** untuk masuk kedalam firektori tersebut

![](https://user-images.githubusercontent.com/78775747/108829933-5d732380-75fb-11eb-962e-9c708366329f.png)

Setelah masuk kedalam direktori tersebut masukan nama nama file dan server seperti dibawah ini

![](https://user-images.githubusercontent.com/78775747/108830072-872c4a80-75fb-11eb-892c-e8b8a2da4d12.png)

9.Selanjutnya masuk kedalam folder apache dengan perintah 
> cd /etc/apache2

> cd sites-available

kemudian masukan perintah **ls -lah** untuk mengecek kesuluruhan folder tersebut

![](https://user-images.githubusercontent.com/78775747/108830188-a88d3680-75fb-11eb-87f7-b55d4a6d9368.png)

10.kemudaian masukan perintah perintah "cp.."
>  cp 000-default.conf (namafile).conf

untuk mencopy file yang sudah dibuat sebelumnya

![](https://user-images.githubusercontent.com/78775747/108830285-c2c71480-75fb-11eb-9a19-9b876773a4ef.png)

11.Lalu masukan perintah **nano (namfile).conf**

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