DHCP (Dynamic Host Configuration Protocol) adalah protokol yang dipakai untuk memudahkan penyebaran alamat IP (internet protocol) secara otomatis ke perangkat lainnya. 
Tanpanya, konfigurasi harus dilakukan secara manual pada setiap komputer supaya mendapatkan alamat IP yang berbeda. Hal ini tentu akan merepotkan dan menghabiskan banyak waktu, bukan? Terlebih jika konfigurasi dilakukan pada jaringan besar. 

Pada prinsipnya, pengertian DHCP Server adalah perangkat komputer yang mendistribusikan alamat IP Server ke seluruh DHCP client/perangkat bawah yang masih dalam satu jaringan network. Penggunaan DHCP Server tidak mungkin dihindari, salah satunya bagi yang memiliki bisnis warnet.
Seperti yang telah dijelaskan di atas. Fungsi DHCP Server ialah melakukan alokasi melalui sistem distribusi menyangkut IP Address server sehingga semua client mampu mengotomatisasi IP Address dari DHCP Server. 
## Langkah-langkah Konfigurasi

1.Login terlebih dahulu pada Debian

2.Siapkan repository dengan memasukan perintah nano /etc/sources.list, jika sudah update dengan memasukan perintah apt-get update

3.Install DHCP server dengan memasukan perintah apt-get isntall isc-dhcp-server

![](https://user-images.githubusercontent.com/78775747/109906328-deed4480-7cd2-11eb-9586-cf8052bfbcba.png)

4.Buka file dhcp.conf dengan memasukan perintah nano /etc/dhcp/dhcpd.conf

![](https://user-images.githubusercontent.com/78775747/109906893-cc273f80-7cd3-11eb-9342-b3589093b9f9.png)

edit pada bagian Aslighty, hilangkan tanda # dari subnet sampai } (step ini dilakukan unruk menyeting IP dhcp yang akan di berikan kepada client)

![](https://user-images.githubusercontent.com/78775747/109906141-7d2cda80-7cd2-11eb-8fc0-eec03fc62592.png)

5.Selanjutnya masukan perintah nano /etc/default/isc-dhcp-server

![](https://user-images.githubusercontent.com/78775747/109906081-64bcc000-7cd2-11eb-868e-e2a9254cb4e3.png)

edit pada bagian interface dengan memasukan enp0s8

![](https://user-images.githubusercontent.com/78775747/109906069-5f5f7580-7cd2-11eb-839a-c69b0c2d0106.png)

6.Selanjutnya masukan perintah nano/etc/network/interfaces

![](https://user-images.githubusercontent.com/78775747/109906114-71d9af00-7cd2-11eb-9b52-09ec47a5ca44.png)

tambah interface pada enp0s 8 dengan mengisikan ip address untuk dhcp server

![](https://user-images.githubusercontent.com/78775747/109906133-79995380-7cd2-11eb-8a5b-a0542e03796b.png)

7.Selanjutnya masukan perintah nano /etc/resolv.conf

![](https://user-images.githubusercontent.com/78775747/109906630-705cb680-7cd3-11eb-80ea-ffec017a4b74.png)

edit nameserver sesuai ip address dhcp dan edit search dengan hostname

![](https://user-images.githubusercontent.com/78775747/109907826-b581e800-7cd5-11eb-93e6-ce68bef642ff.png)

8.Selanjutnya masukan perintah /etc/inti.d/networking restart untuk merestartnetwork sampai statusnya ok

![](https://user-images.githubusercontent.com/78775747/109907972-04c81880-7cd6-11eb-96cf-0c140016a71c.png)

9.Reboot sistem dengan memasukan perintah systemctl reboot

![](https://user-images.githubusercontent.com/78775747/109907841-bd418c80-7cd5-11eb-8ce8-b198c814a324.png)

10.Selanjutnya restart dhcp server dengan memasukan perintah systemctl restart isc-dhcp-server

![](https://user-images.githubusercontent.com/78775747/109908215-72744480-7cd6-11eb-941e-39f3d44e928e.png)

11.Cek status dhcp dengan memasukan perintah systemctl status isc-dhcp-server

![](https://user-images.githubusercontent.com/78775747/109908339-aea7a500-7cd6-11eb-98f2-dfbe7f5d085d.png)

## Pengujian

1.Untuk pengujian disini saya menggunakan Debian 9.5 versi GUI, buka client kemudian lihat detail networknya

![](https://user-images.githubusercontent.com/78775747/109907850-c599c780-7cd5-11eb-84e8-e3976dd72e47.png)

2.Lihat client sudah mendapatkan Ip address dari dhcp yang sudah dibuat

![](https://user-images.githubusercontent.com/78775747/109907845-c2064080-7cd5-11eb-998a-e600bb913fa7.png)

3.Cek server mana yang sudah terkoneksi

![](https://user-images.githubusercontent.com/78775747/109908784-7359a600-7cd7-11eb-908d-f3ad1b4be4ba.png)




