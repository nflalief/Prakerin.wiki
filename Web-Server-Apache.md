1.Login terlebih dahulu

2.Kemudian masukan perintah : **apt-get install apache2** untuk menginstall paket apache-nya tunggu intalasi sampai selesai

![](https://1.bp.blogspot.com/-tTyuS-vftI0/YDRx_qLKpXI/AAAAAAAAA0U/utvGfPLSXVkkgNRphfjCxWY2w2xWtK9jQCLcBGAsYHQ/s320/Screenshot_2.png)

3.Jika sudah selesai masukan perintah **systemctl status apache2** untuk mengecek apakah apache sudah bisa atau tidak untuk melakukan koneksi

![](https://1.bp.blogspot.com/-fBmne-4KkqY/YDRyOY3Hw0I/AAAAAAAAA0c/s8pT8fRD59QRGL9w-R9rqUzoyDDJHDp-wCLcBGAsYHQ/s320/Screenshot_4.png)

4.Selanjutnya buka browser lalu ketik alamat IP Server kalian untuk mengecek server untuk memastikan berfungsi dengan benar

![](https://1.bp.blogspot.com/-6mxOmqX-5lM/YDRx_lPBoBI/AAAAAAAAA0Q/4bYpFMXKqRsTo5aDF_DAq7Cef9OZkx9hQCLcBGAsYHQ/s320/Screenshot_3.png) 

5.Lalu masukan perintah **cd /var/www/** kemudian ls-lah untuk melihat file yang ada dalam folder tersebut

![](https://1.bp.blogspot.com/-xY28eRf0HNc/YDR3u_0QsTI/AAAAAAAAA1I/hyIJkTkdfjACHUzVuS4x7_Jpv5mLeFdmgCLcBGAsYHQ/s320/Screenshot_29.png)

6.Selanjutnya buat folder dengan perintah **mkdir -p (namafile)**

![](https://1.bp.blogspot.com/-WgU0yfrJCLE/YDRyOPLxNII/AAAAAAAAA0g/vC7W4eRTHVcxBV00eou9bRN03wKdui2IQCLcBGAsYHQ/s320/Screenshot_6.png)

7.Selanjutnya masukan perintah **chmod -R 755 (namafile)** untuk mengubah permission pada suatu file

![](https://1.bp.blogspot.com/-NWmH5AN6Jmc/YDRyPLUJGRI/AAAAAAAAA0k/nl4Om6D3cm0ykYhP8SVkz05O-yGE5qvzgCLcBGAsYHQ/s320/Screenshot_7.png) 

8.Kemudian masuk kedalam folder yang sudah dibuat dengan perintah **cd (namafile)** kemudian ketik **touch filetest.txt** untuk masuk kedalam firektori tersebut

![](https://1.bp.blogspot.com/-KsIJrKTPDZ4/YDRyPhePYcI/AAAAAAAAA0s/qJekUhqkOFgEMep-GLBmY1PDmyU_B1ekgCLcBGAsYHQ/s320/Screenshot_8.png)

Setelah masuk kedalam direktori tersebut masukan nama nama file dan server seperti dibawah ini

![](https://1.bp.blogspot.com/-bD6gmNMF5vs/YDR8Zv6CRTI/AAAAAAAAA1o/Vxp6xLlAqM0ZjYq1zgMKEytpWKfvxpzSgCLcBGAsYHQ/s320/Screenshot_18.png)

9.Selanjutnya masuk kedalam folder apache dengan perintah 
> cd /etc/apache2

> cd sites-available

kemudian masukan perintah **ls -lah** untuk mengecek kesuluruhan folder tersebut

![](https://1.bp.blogspot.com/-xA_FYR2xStU/YDR8OZBJdnI/AAAAAAAAA1g/Bw5eG_n_kC4_qNEJ_rtqe1NRvE8vCJrNgCLcBGAsYHQ/s320/Screenshot_9.png)

10.kemudaian masukan perintah perintah "cp.."
>  cp 000-default.conf (namafile).conf

untuk mencopy file yang sudah dibuat sebelumnya

![](https://1.bp.blogspot.com/-zcvhBM6jQxQ/YDSA9MFAYNI/AAAAAAAAA2I/lvzDd8wD_8s5cnVVPZ7HcIGdt_8D9UnvACLcBGAsYHQ/s320/Screenshot_30.png)

11.Lalu masukan perintah **nano (namfile).conf**

tambahkan nama file disamping html

![](https://1.bp.blogspot.com/-n9T2SN1ji9Y/YDR8NidrOtI/AAAAAAAAA1U/AFbfXpf_F2wiMGGmL2bbWui2SZG8BbG8wCLcBGAsYHQ/s320/Screenshot_11.png)

12.setelah itu reload dengan memasukan perintah 
> systemctl reload apache2

![](https://1.bp.blogspot.com/-Sc0ylwVMlmc/YDSCmrRkWpI/AAAAAAAAA2c/H0p0SNQB1e4DOp-vpeYX8GFnlWb4dOvGgCLcBGAsYHQ/s320/Screenshot_12.png)

13.kemudian masukan perintah direktori www dengan perintah lalu pindahkan file kedalam folder html 
> cd /var/www/

> mv oviv -t html

> ls -lah

![](https://1.bp.blogspot.com/-o2Y3zz7-7kQ/YDSCm837zaI/AAAAAAAAA2g/2dQ5Em6VRTIrcr3TEU-OenwZhw9g7o8QwCLcBGAsYHQ/s320/Screenshot_13.png)

14.Selanjutnya masuk kedalam folder html dengan perintah 
> cd html

lalu ketilihat isi yang ada pada folder tersebut

> ls -lah

![](https://1.bp.blogspot.com/-kGpvHiP1bQ0/YDSCmrA3VXI/AAAAAAAAA2Y/-eFQbcnO1CEDN-D61frtiaD_1_FbdsKiQCLcBGAsYHQ/s320/Screenshot_14.png)

15.Selanjutnya reload kembali dengan perintah 
> systemctl reload apache2

![](https://1.bp.blogspot.com/-OuLi3cAmICc/YDSCnXuxPrI/AAAAAAAAA2k/IdA4vlgkWeIQz8dsra_VfHjAwghVXp3CQCLcBGAsYHQ/s320/Screenshot_15.png)

16.Selanjutnya buka browser ketik IP yang sebelumnya dibuat untuk menegcek sistem berhasil dengan benar
> IP/namafile/

lalu klik filetest.txt

![](https://1.bp.blogspot.com/-9urXZ2GQeJM/YDSGL5zHllI/AAAAAAAAA24/b_snEW4C9g0mrqUJbHit916OE2PZg4G-gCLcBGAsYHQ/s320/Screenshot_16.png)

![](https://1.bp.blogspot.com/-5_tQww4XRfA/YDR8Nq0XqCI/AAAAAAAAA1Y/aY6RzGy-LRcB4tamD7ZyRxEcwRSiShCJgCLcBGAsYHQ/s320/Screenshot_21.png)