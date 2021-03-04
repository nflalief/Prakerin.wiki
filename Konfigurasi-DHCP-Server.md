DHCP (Dynamic Host Configuration Protocol) adalah protokol yang dipakai untuk memudahkan penyebaran alamat IP (internet protocol) secara otomatis ke perangkat lainnya. 
Tanpanya, konfigurasi harus dilakukan secara manual pada setiap komputer supaya mendapatkan alamat IP yang berbeda. Hal ini tentu akan merepotkan dan menghabiskan banyak waktu, bukan? Terlebih jika konfigurasi dilakukan pada jaringan besar. 

Pada prinsipnya, pengertian DHCP Server adalah perangkat komputer yang mendistribusikan alamat IP Server ke seluruh DHCP client/perangkat bawah yang masih dalam satu jaringan network. Penggunaan DHCP Server tidak mungkin dihindari, salah satunya bagi Anda yang memiliki bisnis buka warnet.

Selain IP Addres, nantinya DHCP Server juga mendistribusikan parameter yang lain. Misalnya, Default Gateway dan DNS Server. Setiap ada server pusat, jelas ada client atau bawahan server. Karena DHCP Server berarsitektur client/server, maka komputer yang pendistribusi IP Addres ialah DHCP Server, sedangkan penerimanya adalah DHCP Client.

Seperti yang telah dijelaskan di atas. Fungsi DHCP Server ialah melakukan alokasi melalui sistem distribusi menyangkut IP Address server sehingga semua client mampu mengotomatisasi IP Address dari DHCP Server. Hal ini sangat menghemat tenaga sekaligus waktu.

## Langkah-langkah Konfigurasi

1.Login terlebih dahulu pada Debian

2.Siapkan repository dengan memasukan perintah nano /etc/sources.list, jika sudah update dengan memasukan perintah apt-get update

3


