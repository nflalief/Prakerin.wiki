Domain Name Server atau DNS adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address).
Normalnya, untuk mengakses internet, Anda perlu mengetikkan IP Address sebuah website. Cara ini cukup merepotkan. Sebab, ini artinya, Anda perlu punya daftar lengkap IP Address website yang dikunjungi dan memasukkannya secara manual.

DNS adalah sistem yang meringkas pekerjaan ini untuk Anda. Kini, Anda tinggal mengingat nama domain dan memasukkannya dalam address bar. DNS kemudian akan menerjemahkan domain tersebut ke dalam IP Address yang komputer pahami.

## Langkah-Langkah Konfigurasi

1.Login  terlebih dahulu pada Debian

2.Masukan repository dengan memasukan perintah nano /etc/sources.list, kemudian update dengan memasukan apt-get update

3.Install paket bind9 dengan memasukan perintah apt-get install bind9

![](https://user-images.githubusercontent.com/78775747/109910783-87070b80-7cdb-11eb-90f0-d8589b031399.png)

4.Jika ada perintah untuk memasukan ISO debian binary-1

![](https://user-images.githubusercontent.com/78775747/109910788-88383880-7cdb-11eb-9912-fb544a7fc87d.png)

5.kemudian klik kanan device pada bagian atas pilih optical drive dan pilih DVD1-iso, jika sudah tekan enter untuk melanjutkan proses penginstalan 

![](https://user-images.githubusercontent.com/78775747/109910791-88d0cf00-7cdb-11eb-8fe2-81388c08be21.png)

6.Masuk ke direktori bind dengan memasukan perintah cd /etc/bind

![](https://user-images.githubusercontent.com/78775747/109910829-971eeb00-7cdb-11eb-962e-b96b349bfcdc.png)

7.Selanjutnya buka file hostname dengan memasukan perintah nano /etc/hostname 

![](https://user-images.githubusercontent.com/78775747/109910845-9ab27200-7cdb-11eb-93ad-64d046090b29.png)

lalu ubah hostname dengan memasukan domain yang ingin dibuat

![](https://user-images.githubusercontent.com/78775747/109910855-a0a85300-7cdb-11eb-8fd7-2c0ece5373c9.png)

8.Lalu buka file hosts dengan memasukan perintah nano /etc/hosts

![](https://user-images.githubusercontent.com/78775747/109910871-a56d0700-7cdb-11eb-8355-c74e3f821385.png)

lalu ubah IP nya menjadi IP yang ingin digunakan dan ubah namanya menjadi domaian yang sebelumnya dibuat dan tambahkan www dibelakangnya

![](https://user-images.githubusercontent.com/78775747/109910888-ab62e800-7cdb-11eb-8628-b42c5374aa08.png)

9.Selanjutnya masukan perintah nano named.conf.default-zones

![](https://user-images.githubusercontent.com/78775747/109910896-b0279c00-7cdb-11eb-9d2b-82f44952a94f.png)

lalu buat ip domaian dengan nama domain yang sebelumnya dibuat save jika sudah

![](https://user-images.githubusercontent.com/78775747/109910910-b3bb2300-7cdb-11eb-9b88-df4a9bf45dc4.png)

10.masuk kedirektori bind dengan perintah cd /etc/bind kemudian ls 

![](https://user-images.githubusercontent.com/78775747/109912820-693ba580-7cdf-11eb-8a0d-9c5070ce82db.png)

lalu copy file db.127 dan file db.local, dengan memasukan perintah cp db.127 (namafile) dan cd db.local (namafile)

![](https://user-images.githubusercontent.com/78775747/109910925-ba499a80-7cdb-11eb-95b9-606c1a8f258f.png)

11.Buka file yang sebelumnya dicopy dari file db.127 

![](https://user-images.githubusercontent.com/78775747/109913332-5d9cae80-7ce0-11eb-9d07-d11a529788c6.png)

lalu masukan nama domain seperti pada gambar dibawah ini 

![](https://user-images.githubusercontent.com/78775747/109910934-bfa6e500-7cdb-11eb-97d2-839f2b7e9920.png)

12.Buka file yang sebelumnya dicopy dari db.local

![](https://user-images.githubusercontent.com/78775747/109913342-61c8cc00-7ce0-11eb-9162-ee8d815b6397.png)

lalu masukan nama domaian dan IP yang digunakan

![](https://user-images.githubusercontent.com/78775747/109910941-c2a1d580-7cdb-11eb-8304-b9ea3f6c08c1.png)

13.Masuk ke file resolv.conf dengan memasukan perintah nano /etc/resolv.conf

![](https://user-images.githubusercontent.com/78775747/109910962-cc2b3d80-7cdb-11eb-915e-f8169d2b0942.png)

![](https://user-images.githubusercontent.com/78775747/109910966-cc2b3d80-7cdb-11eb-935a-3cc82ea0977b.png)

14.Selanjutnya lakukan restart pada bind9 dengan memasukan perintah /etc/init.d/bind9 restart

![](https://user-images.githubusercontent.com/78775747/109910995-db11f000-7cdb-11eb-9e74-acef0dfe7e7a.png)

15.Selanjutnya cek port dns dengan memasukan perintah netstat -tulpen

![](https://user-images.githubusercontent.com/78775747/109910991-d9482c80-7cdb-11eb-9c73-4ecc2d7d75ea.png)

16.install paket dnsutils dengan memasukan perintah appt-get install dnsutils

![](https://user-images.githubusercontent.com/78775747/109910994-da795980-7cdb-11eb-9580-55e6b5f6ae8f.png)

17.Kemudian cek apakah dns sudah berhasil atau belum dengan memasukan perintah nslookup(ip address)

![](https://user-images.githubusercontent.com/78775747/109911041-f250dd80-7cdb-11eb-8d71-d79ba1f7a0d3.png)

18.Selanjutnya cek dengan memasukan perintah nslookup(domainname), jika seperti dibawah ini maka dns berhasil

![](https://user-images.githubusercontent.com/78775747/109911046-f2e97400-7cdb-11eb-81fa-cd475f6302d9.png)

