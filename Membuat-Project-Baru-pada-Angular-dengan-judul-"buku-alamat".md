Langkah-langkah dalam membuat project “buku-alamat”

***

1.	Membuat project baru angular dengan menuliskan perintah “ng new buku-alamat” pada Node.js command prompt.
![1](https://user-images.githubusercontent.com/62318725/79527551-20144000-8092-11ea-9b9e-8ea96900fb2e.PNG)
 
2.	Selanjutnya masuk ke dalam project yang baru saja dibuat dengan menggunakan perintah cd buku-alamat lalu ng serve untuk menghidupkan server.
![2](https://user-images.githubusercontent.com/62318725/79527556-230f3080-8092-11ea-9a49-2306a97e964a.PNG)
 
3.	Lalu ukan localhost:4200 pada browser dan akan muncul tampilan seperti pada gambar dibawah ini.
![3](https://user-images.githubusercontent.com/62318725/79527562-23a7c700-8092-11ea-9967-5bfe2a9511f1.PNG)
 
4.	Langkah selanjutnya adalah memasang template, material template dapat diakses melalui http://material.angular.io. Buka cmd lalu masuk kedalam project buku-alamat dengan menuliskan perintah cd buku-alamat lalu ng add @angular/material. Jika server masih berjalan, tekan Ctrl+C untuk menghentikan server angular yang sedang berjalan. Material desain memberikan 4 pilihan tema yang bisa dgunakan.
![4](https://user-images.githubusercontent.com/62318725/79527797-ac266780-8092-11ea-9c08-a5f1b8dfc685.PNG)
 
5.	Selanjutnya, untuk menerapkan template dalam aplikasi langkah yang digunakan adalah memasukkan komponen material kedalam app.module.ts.
![5](https://user-images.githubusercontent.com/62318725/79527802-ae88c180-8092-11ea-9e7f-3510c1801c21.PNG)
 
6.	Selanjutnya, memasukkan komponen desain pada app.component.html. hapus semua file yang ada didalam app.component.html dan diganti dengan komponen seperti dibawah ini.
![6](https://user-images.githubusercontent.com/62318725/79527804-af215800-8092-11ea-923c-3fbf2fe08311.PNG)
 
7.	Langkah selanjutnya adalah membuat Toolbar. Disini akan ditambahkan tombol Buat Alamat yang diletakkan pada sisi kanan toolbar dengan menambahkan css. Buka file app.component.cs dan tambahkan kode seperti gambar dibawah ini.
![7](https://user-images.githubusercontent.com/62318725/79527901-f0196c80-8092-11ea-8816-665f06583d17.PNG)
 
8.	Lalu menambahkan komponen Button pada app.module.ts
![8 0](https://user-images.githubusercontent.com/62318725/79527907-f3145d00-8092-11ea-809f-3d3f6bc5b76c.PNG)
![8 1](https://user-images.githubusercontent.com/62318725/79527910-f4458a00-8092-11ea-973f-1165eb329ab8.PNG)
 
 
9.	Lalu menambahkan Button pada app.component.html.
![9](https://user-images.githubusercontent.com/62318725/79527912-f4de2080-8092-11ea-9540-69f1d1c33489.PNG)
 
10.	Langkah selanjutnya adalah membuat card daftar alamat. Card daftar alamat digunaakan untuk menampilkan data alamat. Caranya, memasukkan komponen card, list dan icon kedalam app.module.ts seperti gambar dibawah ini.
![10 0](https://user-images.githubusercontent.com/62318725/79528072-3e2e7000-8093-11ea-99f9-7578de338907.PNG)
![10 1](https://user-images.githubusercontent.com/62318725/79528074-3ff83380-8093-11ea-9d86-f9f45254d48f.PNG)
 
 
11.	Selanjutnya untuk membuat desain card. Masukkan kode pada app.component.html seperti pada gambar dibawah ini. Perlu diperhatikan, bahwa gambar oada matListAvatar harus mengarah pada foder src/assets.
![11](https://user-images.githubusercontent.com/62318725/79528079-42f32400-8093-11ea-8683-cb312a1ddc6f.PNG)
 
12.	Lalu menambahkan css pada app.component.css.
![12](https://user-images.githubusercontent.com/62318725/79528081-438bba80-8093-11ea-9548-a7979ed58af8.PNG)
 
13.	Selanjutnya membuat list menu. List menu merupakan komponen material desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Tambahkan kode pada app.module.ts seperti pada gambar dibawah ini.
![13 0](https://user-images.githubusercontent.com/62318725/79528082-44bce780-8093-11ea-84a7-b6f6b3ab5bdf.PNG)
![13 1](https://user-images.githubusercontent.com/62318725/79528083-45557e00-8093-11ea-8cbc-1e4b449c1762.PNG)
 
 
14.	Lalu menambahkan kode pada app.component.html.
 
15.	Selanjutnya, langkah untuk membuat dialog penambahan alamat. Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Untuk menambahkan dialog, tambahkan MatDialog, MatFormField dan MatInput pada app.module.ts seperti pada gambar dibawah ini.
 
 
16.	Lalu, membuat component baru untuk membuat dessain dialog, melalui terminal(cmd). Pastikan terminal(cmd) sudah mengarah pada project angular. Jika server masih berjalan, tekan CTRL+C untuk menghentikan server.
 
17.	Jika komponen sudah dibuat, secara otomatis system angular akan menambahkan kode baru pada app.module.ts.
 
 
18.	Komponen baru tersebut akan ditampilkan sebagai dialog. Tambahkan kode pada app.module.ts.
 
19.	Untuk membuat desain HTML unutuk menambahkan alamat bari, maka masukkan kode berikut ini pada fie tambah-alamat/tambah-alamat.component.html.
 
20.	Lalu untuk menampikan dialog, masukkan kode pada file.component.ts seperti pada gambar dibawah ini.
 
21.	Lalu pada file app.component.html ditambahkan kode seperti gambar dibawah ini.
 
22.	Selanjutnya, langkah untuk membuat dialog detai alamat. Dialog detail alamat diguanakan untuk emampilkan data alamat secara detail. Buatlah komponen baru menggunakan terminal(cmd) yang sudah mengarah pada project angular. Jika server masih berjalan, tekan CTRL+C untuk menghentikan server.
 
23.	Lalu masukkan kode HTML pada detail-alamat.componet.html seperti gambar dibawah ini.
 
24.	Lalu, menambahkan komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
 
25.	Kemudian, panggil fungsi detailalamat () melalui tombol DETAIL pada list menu.
 
26.	Langkah selanjutnya adalah membuat dialog konfirmasi hapus data. Konfirmasi dipelukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan karena ketidaksengajaan menekan tombol hapus data. Hal pertama yang dilakukan untuk membuat dialog konfirmasi data adalah membuat komponen dialog-konfirmasi pada terminal(cmd) yang sudah mengarah pada projevt angular. Masukkan perintah seperti pada gambar dibawah ini pada terminl(cmd).
 
27.	Lalu menambahkan DialogKonfirmasiComponent pada app.module.ts.
 
 
28.	Lalu tambahkan kode HTML pada file dialig-konfirmasi/dialog-konfirmasi.html.
 
29.	Kemudian, menambahkan fungs konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
 
30.	Langkah selanjutnya adalah membuat API menggunakan Codeigniter. Pastikan XAMPP sudah terpasang dalam perangkat agar dapat membantu membuat web service dengan mudah. API(Application Programming Interface) digunakan untuk media komunikasi antara aplikasi angular dengan database. Unduh file repository github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP, ubah nama folder menjadi rest-api.
 
31.	Isi folder res-api adalah seperti pada gambar dibawah ini.
 
32.	Selanjutnya, untuk mengatur koneksi HTTP Angular. Kita peru memasang mudul HTTP pada app.module.ts seperti pada gambar dibawah ini.
 
 
33.	Lalu, membuat api service dengan menjalankan perintah berikut pada terminal(cmd). Pastikan terminal(cmd) sudah mengarah pada project angular.
 
34.	Perintah diatas akanmenghasilkan 2 file baru yaitu api.service.spec.ts dan api.service.ts. tuliskan kode seperti pada gambar dibawah ini kedalam api.service.ts.
  
35.	Kemudian, memanggil data pada server melalui komponen app.component.ts.
 
 
36.	Selanjutnya, buka localhost:4200 lalu CTRL+SHIFT+I atau buka http://localhost/rest-api/index.php/api/status lalu periksa bagian network. Lihat apakah sudah “OK”atau belum.
 
37.	Langkah selanjutnya adalah menampilkan data server. Hal yang perlu dilakukan adalah membuat mysql database. Buatlah data dummy pada mysql database. Buka aplikasi phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
 
38.	Buatlah data sampel dengan mengeksekusi kode sql seperti pada gambar dibawah ini.
 
39.	Setelah itu, buka file pada application > config > database.php dan isikan buku alamat pada atribut database sesuai dengan nama database yang sudah dibuat pada langkah sebelumnya.
 
40.	Selanjutnya, buka file application > controllers > Api.php.
 
 
41.	Langkah selanjutnya adalah menampilkan data pada aplikasi angular. Update file api.service.ts seperti pada gambar dibawah ini.
 
42.	Lalu update file app.component.ts
 
43.	Jalankan aplikasi angulardan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tersedia dengan memeriksa network pada browser.
 
44.	Update file app.component.htnl.
 
45.	Gambar dibawah in merupakan contoh tampilan yang berhasil diambil dari server.
 
46.	Langkah selanjutnya adalah menambahkan data baru. Hal pertama yang harus dilakukan adalah membuka file api.service.ts dan masukkan kode seperti pada gambar dibawah ini.
 
47.	Kemudian, buka file tambah-akamat.component.ts dan masukkan kode seperti pada gambar dibawah ini.
 
48.	Lalu, buka file tambah-alamat.component.html dan masukkan kode seperti pada gambar dibawah ini.
 
 
49.	Setelah itu, tambahkan modul form pada app.module.ts seperti pada gambar dibawah ini.
 
 
50.	Untuk membuat list daftar alamat otomatis diperbarui, langkah yang perlu dilakukan adalah membuka file app.component.ts dan masukkan kode seperti pada gambar dibawah ini.
 
51.	Langkah selanjutnya adalah menampilkan data. Pada tahap ini dibuat untuk menampilkan detail data yang tersimpan. Sesuaikan trigger pada tombol yang membuka dialog detail pada file app.component.html seperti pada gambar dibawah ini.
 
52.	Selanjutnya, buka file app.component.ts dan masukkan kode seperti pada gambar dibawah ini.
 
53.	Kemudian, buka file detail-alamat.component.ts dan masukkan kode sesuai dengan gambar dibawah ini.
 
54.	Lalu, buka file detai-alamat.component.html dan masukkan kode seperti pada gambar dibawah ini.
 
55.	Langkah selanjutnya adalah memperbarui data. Untuk memperbarui data, akan digunakan desain UI yang sama dengan fungsi penambahan data. Buka file app.component.html dan pstika tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi parameter item (editAlamat(item)).
 
56.	Lalu, buka file app.component.ts dan masukkan kode seperti pada gambar dibawah ini.
 
57.	Kemudian, buka file tambah-alamat.component.ts dan masukkan kode seperti pada gambar dibawah ini.
 
58.	Perbarui kode pada file app.component.ts seperti pada gambar dibawah ini.
 
59.	Langkah selanjutnya adalah menghapus data. Untuk menambahkan penghapusan data, perlu dilakukan modifikasi pada app.component.ts.
 
60.	Pastikan perintah haps pada tombol sudah dilengkapi dengan parameter id data.
 
61.	Langkah selanjutnya adalah mendistribusikan aplikasi ke website. Buka terminal(cmd) dan pastikan sudah masuk kedalam project angular lalu jalankan perintah berikut ini.
 
62.	Perintah diatas akan menghasilkan folder dist pada project angular.
 
63.	File-file diatas merupakan file hasil deployment angular yang dapat dijalankan diberbagai lingkungan misalnya web, ekstensi chrom, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs dalam XAMPP dan pastikan nama folder pada htdocs adalah buku-alamat. Lalu akses melalui browser dengan alamat localhost/buku-alamat.


