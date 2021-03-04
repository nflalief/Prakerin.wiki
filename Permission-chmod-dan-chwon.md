CHMOD atau CHange MOde yang berartikan merubah mod, yang dimaksudkan mode si sini adalah akses dari suatu file atau direktori pada sistem operasi linux. chmod berfungsi sebagai mengatur hak akses terhadap suatu file kepada user,grup dan other. ada tiga jenis hak akses yang biasanya dipakai chmod yaitu 

* r = read
* w = write

* x = execute

setiap folder dan file mempunyai kepemilikan yaitu owner dan group, sedangkan other digunakan untuk user yang tidak menjadi pemilik dan tidak didalam grup yang sama.semua file yang ada pada linux mempunyai tiga tipe user
1. owner = user yang memiliki file atau direktori suatu bangunan
1. grup = subuah tempat dari beberapa pengguna untuk menjadi satu
1. other = merupakan pengguna yang bukan pemilik dan bukan pengguna yang tergabung pada grup

Ugo . u yaitu pengguna. g yaitu group dan o yaitu lainnya.

Dan izin file linux akan seperti ini

d rwx rwx rwx

d diartikan sebagai Direktori, rwx Pertama merupakan izin untuk review pengguna , rwx kedua merupakan izin untuk review kelompok , rwx Ketiga merupakan izin untuk review lain Tanda Dan - Yang Berarti TIDAK ADA izin .

![](https://user-images.githubusercontent.com/78775747/109972648-25ba5900-7d2a-11eb-96a4-80761924d380.png)

Perintah chmod juga dapat menggunakan angka / numerik untuk mendeklarasikan tipe hak akses yang diinginkan.
1.Login terlebih dahulu pada debian

2.Buat user baru dengan memasukan perintah useradd(namuser)

![](https://user-images.githubusercontent.com/78775747/109959954-c012a080-7d1a-11eb-9a16-5646b72b4943.png)

3.Selanjutnya buat grup dengan measukan perintah groupadd(namagrup)

![](https://user-images.githubusercontent.com/78775747/109959959-c0ab3700-7d1a-11eb-94a4-40fed4b3b08d.png)

4.Jika sudah, buat folder dengan memasukan perintah mkdir -p(namafolder)

![](https://user-images.githubusercontent.com/78775747/109959960-c143cd80-7d1a-11eb-9d90-0236f6ec40f2.png)

5.Kemudian atur user dengan membagi kedalm grup yang berbeda,

![](https://user-images.githubusercontent.com/78775747/109959962-c1dc6400-7d1a-11eb-8eae-d9542bc64512.png)

6.Kemudian cek apakah user sudah masuk kedalam grup yang sebelumnya  sudah dibuat dengan memasukan perintah nano /etc/group

![](https://user-images.githubusercontent.com/78775747/109959964-c1dc6400-7d1a-11eb-9bd0-707483589067.png)

dapat dilihat user sudah masuk kedalam grup

![](https://user-images.githubusercontent.com/78775747/109959967-c274fa80-7d1a-11eb-8ecd-c2b4e2a06fdb.png)

7.Selanjutnya masuk kedalam folder yang seblumnya sudah dibuat dan buatlah file baru dengan memasukan perintah touch(namafile.txt)

![](https://user-images.githubusercontent.com/78775747/109959970-c30d9100-7d1a-11eb-990b-d8120f735758.png)

### g+w

1.Pindahkan direktori dengan memasukan perintah cd(namagrup), lalu ketik ls -lah untuk menampilkan permission dan kepemilikan filenya

![](https://user-images.githubusercontent.com/78775747/109959972-c30d9100-7d1a-11eb-99c0-6eb4d9126a47.png)

2.Ubah permission file dengan memasukan perintah chmod g+w(namafile)

![](https://user-images.githubusercontent.com/78775747/109959973-c3a62780-7d1a-11eb-9b08-0fef2b9087d2.png)

3.Ubah kepemilikan filenya dengan memasukan perintah chown -R(namauser):(namagrup) (namfile)

![](https://user-images.githubusercontent.com/78775747/109959976-c43ebe00-7d1a-11eb-93ee-36306baf32d8.png)

4.Masuk sebagai user alif untuk mengecek permission dan kepemilikan dengan memasukan perintah su alif kemudian masukan perintah nano alif.txt

![](https://user-images.githubusercontent.com/78775747/109959978-c4d75480-7d1a-11eb-82bc-58044a34c5a8.png)

5.Kemudian coba edit filenya lalu save, file dapat disimpan karena mendapat hak akses dan diedit oleh pemilik folder

![](https://user-images.githubusercontent.com/78775747/109959980-c4d75480-7d1a-11eb-8597-1db1fb9434fd.png)

6.kemudian coba untuk mengedit menggunakan user lain

![](https://user-images.githubusercontent.com/78775747/109959981-c56feb00-7d1a-11eb-9cc5-2228c505a2b5.png)

ketika selesai diedit akan terdapat permission denied dikarenakan tidak mendapatkan hak akses

![](https://user-images.githubusercontent.com/78775747/109959982-c6088180-7d1a-11eb-83de-fb34e32ca56d.png)

### g-wx

1.Masuk kedalam direktori lain dengan memasukan perintah cd (namafolder) kemudian ls -lah urnuk melihat permission dan kepemilikan filenya

![](https://user-images.githubusercontent.com/78775747/109959983-c6088180-7d1a-11eb-8919-ba1a6f2417ef.png)

2.Ubah hak akses dengan memasukan  perintah chmod g+wx(namafile)

![](https://user-images.githubusercontent.com/78775747/109959985-c6a11800-7d1a-11eb-987e-76cc4b549646.png)

3.Kemudian ubah hak aksesnya dengan memasukan perintah chmod g-wx(namafile)

![](https://user-images.githubusercontent.com/78775747/109959987-c739ae80-7d1a-11eb-8791-c44f3e6aa5c9.png)

4.Ubah kepemilikan dengan memasukan perintah chown(namauser):(namagrup) (namafile)

![](https://user-images.githubusercontent.com/78775747/109959991-c7d24500-7d1a-11eb-8bd4-8d83386c838b.png)

5.Selanjutnya tes edit file dengan masuk sebagai user yang memegang hak kepemilikan

![](https://user-images.githubusercontent.com/78775747/109959992-c7d24500-7d1a-11eb-93ad-5ebc6209280d.png)

6.terdapat tulisan is not writtable yang berarti  file dapat diedit

![](https://user-images.githubusercontent.com/78775747/109959994-c86adb80-7d1a-11eb-9f0d-1056da8c9870.png)

7.Selanjutnya masuk keuser yang berbeda group dan coba edit

![](https://user-images.githubusercontent.com/78775747/109959996-c9037200-7d1a-11eb-958d-1e6d8929b4bb.png)

terdapat tulisan is unwritable yang berarti dile tidak dapat di edit karena tidak mendapat hakakses

![](https://user-images.githubusercontent.com/78775747/109959997-c9037200-7d1a-11eb-9bbf-407619cef41e.png)

### o+w 

1.Masuk kedalam direktori dengan perintah cd(namagrup)

![](https://user-images.githubusercontent.com/78775747/109959998-c99c0880-7d1a-11eb-815a-9d5f77d5b8ef.png)

2.ubah kepemilikan file

![](https://user-images.githubusercontent.com/78775747/109960001-ca349f00-7d1a-11eb-889c-e8f85bbcf187.png)

3.Ubah permission dengan perintah chmod o+w(namafile)

![](https://user-images.githubusercontent.com/78775747/109960004-cacd3580-7d1a-11eb-91b5-58d6e1d218e9.png)

4.masuk sebagai user yang berbeda grup

![](https://user-images.githubusercontent.com/78775747/109960006-cb65cc00-7d1a-11eb-8785-42df85f81ef2.png)

5.file tersebutt dapat diedit dikarenakan mendapat permission untuk user grup yang berbeda

![](https://user-images.githubusercontent.com/78775747/109960008-cb65cc00-7d1a-11eb-849e-6c1ee3b0c0a9.png)

6.kemudian masuk ke user grup yang sama 

![](https://user-images.githubusercontent.com/78775747/109968105-da517c00-7d24-11eb-8117-37b2f20d8db5.png)

file tidak dapat diedit dikarenakan user grup yang sama tidak mendapatkan permission file

![](https://user-images.githubusercontent.com/78775747/109960009-cbfe6280-7d1a-11eb-86f5-3dd76f9c49b9.png)

### o-wx

1.Pindah ke direktori utama dengan memasukan perintah cd .. kemudian ls -lah untuk melihat permission

![](https://user-images.githubusercontent.com/78775747/109960012-cc96f900-7d1a-11eb-9246-65715ed35259.png)

2.Ubah permission grup dengan memasukan perintah chmod o-wx(namagrup)

kemudian ls -lah untuk melihat permissionya apakah sudah berubah

![](https://user-images.githubusercontent.com/78775747/109960013-cd2f8f80-7d1a-11eb-9e2a-406d4687fb9c.png)

3.Pindah ke grup yang telah diubah permissionnya kemudian masuk sebagai user grup berbeda dan edit salah satu filenya

![](https://user-images.githubusercontent.com/78775747/109969122-1b965b80-7d26-11eb-848e-7191c6456b03.png)

akan ada bacaan permission denied karena diluar user grup tidak bisa mendapatkan akses untuk mengedit file

![](https://user-images.githubusercontent.com/78775747/109960016-cd2f8f80-7d1a-11eb-9c25-0fa96c55f14a.png)

