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
![14](https://user-images.githubusercontent.com/62318725/79528085-45ee1480-8093-11ea-9efe-53aff1ab25ad.PNG)
 
15.	Selanjutnya, langkah untuk membuat dialog penambahan alamat. Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Untuk menambahkan dialog, tambahkan MatDialog, MatFormField dan MatInput pada app.module.ts seperti pada gambar dibawah ini.
![15 0](https://user-images.githubusercontent.com/62318725/79532896-bfd8ca80-80a0-11ea-9931-dd0438801902.PNG)
![15 1](https://user-images.githubusercontent.com/62318725/79532897-c1a28e00-80a0-11ea-90a7-b7cab7f601d3.PNG)
 
16.	Lalu, membuat component baru untuk membuat dessain dialog, melalui terminal(cmd). Pastikan terminal(cmd) sudah mengarah pada project angular. Jika server masih berjalan, tekan CTRL+C untuk menghentikan server.
![16](https://user-images.githubusercontent.com/62318725/79532898-c23b2480-80a0-11ea-8ca6-cbd0f226abef.PNG)
 
17.	Jika komponen sudah dibuat, secara otomatis system angular akan menambahkan kode baru pada app.module.ts.
![17 0](https://user-images.githubusercontent.com/62318725/79532900-c2d3bb00-80a0-11ea-8df6-96a44a156ba8.PNG)
![17 1](https://user-images.githubusercontent.com/62318725/79532902-c36c5180-80a0-11ea-8b27-d61a82b5e988.PNG)

18.	Komponen baru tersebut akan ditampilkan sebagai dialog. Tambahkan kode pada app.module.ts.
![18](https://user-images.githubusercontent.com/62318725/79532903-c404e800-80a0-11ea-889c-697ab1c8a774.PNG)
 
19.	Untuk membuat desain HTML unutuk menambahkan alamat bari, maka masukkan kode berikut ini pada fie tambah-alamat/tambah-alamat.component.html.
![19](https://user-images.githubusercontent.com/62318725/79532904-c49d7e80-80a0-11ea-8598-85d96b24020f.PNG)
 
20.	Lalu untuk menampikan dialog, masukkan kode pada file.component.ts seperti pada gambar dibawah ini.
![20](https://user-images.githubusercontent.com/62318725/79532905-c5361500-80a0-11ea-9873-52a848632ea8.PNG)
 
21.	Lalu pada file app.component.html ditambahkan kode seperti gambar dibawah ini.
![21](https://user-images.githubusercontent.com/62318725/79532906-c5ceab80-80a0-11ea-9d47-189da1ab1678.PNG)
 
22.	Selanjutnya, langkah untuk membuat dialog detai alamat. Dialog detail alamat diguanakan untuk emampilkan data alamat secara detail. Buatlah komponen baru menggunakan terminal(cmd) yang sudah mengarah pada project angular. Jika server masih berjalan, tekan CTRL+C untuk menghentikan server.
![22](https://user-images.githubusercontent.com/62318725/79533019-0fb79180-80a1-11ea-916a-9ad8bf4e4854.PNG)
 
23.	Lalu masukkan kode HTML pada detail-alamat.componet.html seperti gambar dibawah ini.
![23](https://user-images.githubusercontent.com/62318725/79533023-10e8be80-80a1-11ea-97bf-596093a67f9c.PNG)
 
24.	Lalu, menambahkan komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![24](https://user-images.githubusercontent.com/62318725/79533026-11815500-80a1-11ea-82e4-a3a6682c3b4e.PNG)
 
25.	Kemudian, panggil fungsi detailalamat () melalui tombol DETAIL pada list menu.
![25](https://user-images.githubusercontent.com/62318725/79533027-1219eb80-80a1-11ea-8aee-245c2a52f200.PNG)
 
26.	Langkah selanjutnya adalah membuat dialog konfirmasi hapus data. Konfirmasi dipelukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan karena ketidaksengajaan menekan tombol hapus data. Hal pertama yang dilakukan untuk membuat dialog konfirmasi data adalah membuat komponen dialog-konfirmasi pada terminal(cmd) yang sudah mengarah pada projevt angular. Masukkan perintah seperti pada gambar dibawah ini pada terminl(cmd).
![26](https://user-images.githubusercontent.com/62318725/79533028-12b28200-80a1-11ea-9600-4902594b6a0a.PNG)
 
27.	Lalu menambahkan DialogKonfirmasiComponent pada app.module.ts.
![27 0](https://user-images.githubusercontent.com/62318725/79533031-134b1880-80a1-11ea-997a-a8a75290c7d7.PNG)
![27 1](https://user-images.githubusercontent.com/62318725/79533032-13e3af00-80a1-11ea-9832-36454f8dacee.PNG)
 
28.	Lalu tambahkan kode HTML pada file dialig-konfirmasi/dialog-konfirmasi.html.
![28](https://user-images.githubusercontent.com/62318725/79533033-147c4580-80a1-11ea-905d-a67fb1d28ae4.PNG)
 
29.	Kemudian, menambahkan fungs konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![29](https://user-images.githubusercontent.com/62318725/79533034-1514dc00-80a1-11ea-9918-fd1b17289c3f.PNG)

 
30.	Langkah selanjutnya adalah membuat API menggunakan Codeigniter. Pastikan XAMPP sudah terpasang dalam perangkat agar dapat membantu membuat web service dengan mudah. API(Application Programming Interface) digunakan untuk media komunikasi antara aplikasi angular dengan database. Unduh file repository github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP, ubah nama folder menjadi rest-api.
![30](https://user-images.githubusercontent.com/62318725/79533168-73da5580-80a1-11ea-8c7b-f75c2f8656ef.PNG)
 
31.	Isi folder res-api adalah seperti pada gambar dibawah ini.
![31](https://user-images.githubusercontent.com/62318725/79533172-750b8280-80a1-11ea-9116-e99858614291.PNG)
 
32.	Selanjutnya, untuk mengatur koneksi HTTP Angular. Kita peru memasang mudul HTTP pada app.module.ts seperti pada gambar dibawah ini.
![32 0](https://user-images.githubusercontent.com/62318725/79533174-75a41900-80a1-11ea-9568-efd6416d8858.PNG)
![32 1](https://user-images.githubusercontent.com/62318725/79533175-76d54600-80a1-11ea-88e4-070eb91b1f2f.PNG)
 
 
33.	Lalu, membuat api service dengan menjalankan perintah berikut pada terminal(cmd). Pastikan terminal(cmd) sudah mengarah pada project angular.
![33](https://user-images.githubusercontent.com/62318725/79533179-776ddc80-80a1-11ea-815a-e6ba080c24ff.PNG)
 
34.	Perintah diatas akanmenghasilkan 2 file baru yaitu api.service.spec.ts dan api.service.ts. tuliskan kode seperti pada gambar dibawah ini kedalam api.service.ts.
![34](https://user-images.githubusercontent.com/62318725/79533182-78067300-80a1-11ea-9120-a528afec6a8b.PNG)
  
35.	Kemudian, memanggil data pada server melalui komponen app.component.ts.
![35 0](https://user-images.githubusercontent.com/62318725/79533185-789f0980-80a1-11ea-9e1e-308b8afa1104.PNG)
![35 1](https://user-images.githubusercontent.com/62318725/79533187-7937a000-80a1-11ea-9e19-8b6b300ff172.PNG)
 
 
36.	Selanjutnya, buka localhost:4200 lalu CTRL+SHIFT+I atau buka http://localhost/rest-api/index.php/api/status lalu periksa bagian network. Lihat apakah sudah “OK”atau belum.
![36](https://user-images.githubusercontent.com/62318725/79533189-79d03680-80a1-11ea-94f0-2fb78950b943.PNG)
 
37.	Langkah selanjutnya adalah menampilkan data server. Hal yang perlu dilakukan adalah membuat mysql database. Buatlah data dummy pada mysql database. Buka aplikasi phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
![37](https://user-images.githubusercontent.com/62318725/79533327-c9166700-80a1-11ea-8379-658988e4b255.jpeg)
 
38.	Buatlah data sampel dengan mengeksekusi kode sql seperti pada gambar dibawah ini.
![38](https://user-images.githubusercontent.com/62318725/79533330-cae02a80-80a1-11ea-834a-0cfc344bd574.jpeg)
 
39.	Setelah itu, buka file pada application > config > database.php dan isikan buku alamat pada atribut database sesuai dengan nama database yang sudah dibuat pada langkah sebelumnya.
![39](https://user-images.githubusercontent.com/62318725/79533335-cb78c100-80a1-11ea-9b90-786005f84231.PNG)
 
40.	Selanjutnya, buka file application > controllers > Api.php.
![40 0](https://user-images.githubusercontent.com/62318725/79533336-cc115780-80a1-11ea-99f4-eaf96b5e6ea6.PNG)
![40 1](https://user-images.githubusercontent.com/62318725/79533338-cd428480-80a1-11ea-8dfe-42afc6c95645.PNG)
 
 
41.	Langkah selanjutnya adalah menampilkan data pada aplikasi angular. Update file api.service.ts seperti pada gambar dibawah ini.
![41](https://user-images.githubusercontent.com/62318725/79533341-cd428480-80a1-11ea-9b1a-5570306c9c36.PNG)
 
42.	Lalu update file app.component.ts
![42](https://user-images.githubusercontent.com/62318725/79533342-cddb1b00-80a1-11ea-96f4-e410c511125f.PNG)
 
43.	Jalankan aplikasi angulardan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tersedia dengan memeriksa network pada browser.
![43](https://user-images.githubusercontent.com/62318725/79533343-ce73b180-80a1-11ea-8c7c-b792a5f2f8d0.jpeg)
 
44.	Update file app.component.html.
![43](https://user-images.githubusercontent.com/62318725/79533346-cfa4de80-80a1-11ea-9e28-8f5cb495eefa.PNG)
 
45.	Gambar dibawah in merupakan contoh tampilan yang berhasil diambil dari server.
![44](https://user-images.githubusercontent.com/62318725/79533349-d03d7500-80a1-11ea-9170-1ccbfc051017.PNG)
 
46.	Langkah selanjutnya adalah menambahkan data baru. Hal pertama yang harus dilakukan adalah membuka file api.service.ts dan masukkan kode seperti pada gambar dibawah ini.
![45](https://user-images.githubusercontent.com/62318725/79533457-1eeb0f00-80a2-11ea-8b08-991536ef03b9.PNG)
 
47.	Kemudian, buka file tambah-akamat.component.ts dan masukkan kode seperti pada gambar dibawah ini.
![46](https://user-images.githubusercontent.com/62318725/79533459-201c3c00-80a2-11ea-8f68-9987b2f229cd.PNG)
 
48.	Lalu, buka file tambah-alamat.component.html dan masukkan kode seperti pada gambar dibawah ini.
![47 0](https://user-images.githubusercontent.com/62318725/79533463-20b4d280-80a2-11ea-875d-d75f9cbc0be6.PNG)
![47 1](https://user-images.githubusercontent.com/62318725/79533464-21e5ff80-80a2-11ea-9845-37c62f40b50f.PNG)
 
49.	Setelah itu, tambahkan modul form pada app.module.ts seperti pada gambar dibawah ini.
![48 0](https://user-images.githubusercontent.com/62318725/79533466-227e9600-80a2-11ea-8d3b-e282a1d81da1.PNG)
![48 1](https://user-images.githubusercontent.com/62318725/79533471-23afc300-80a2-11ea-9aea-61aa810bd167.PNG)
 
 
50.	Untuk membuat list daftar alamat otomatis diperbarui, langkah yang perlu dilakukan adalah membuka file app.component.ts dan masukkan kode seperti pada gambar dibawah ini.
![49](https://user-images.githubusercontent.com/62318725/79533472-24485980-80a2-11ea-8c2b-8d67c1809ff5.PNG)
 
51.	Langkah selanjutnya adalah menampilkan data. Pada tahap ini dibuat untuk menampilkan detail data yang tersimpan. Sesuaikan trigger pada tombol yang membuka dialog detail pada file app.component.html seperti pada gambar dibawah ini.
![1](https://user-images.githubusercontent.com/62318725/79533563-5d80c980-80a2-11ea-9521-f4b5f311b8bd.PNG)
 
52.	Selanjutnya, buka file app.component.ts dan masukkan kode seperti pada gambar dibawah ini.
![2](https://user-images.githubusercontent.com/62318725/79533565-5eb1f680-80a2-11ea-9fcd-fb00283a3fdb.PNG)
 
53.	Kemudian, buka file detail-alamat.component.ts dan masukkan kode sesuai dengan gambar dibawah ini.
![3](https://user-images.githubusercontent.com/62318725/79533566-5f4a8d00-80a2-11ea-8edf-7af307ee6a2b.PNG)
 
54.	Lalu, buka file detai-alamat.component.html dan masukkan kode seperti pada gambar dibawah ini.
![4](https://user-images.githubusercontent.com/62318725/79533567-5fe32380-80a2-11ea-9724-8cab207e45b2.PNG)
 
55.	Langkah selanjutnya adalah memperbarui data. Untuk memperbarui data, akan digunakan desain UI yang sama dengan fungsi penambahan data. Buka file app.component.html dan pstika tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi parameter item (editAlamat(item)).
![1](https://user-images.githubusercontent.com/62318725/79533663-9a4cc080-80a2-11ea-8a2a-6dd321bb22c2.PNG)
 
56.	Lalu, buka file app.component.ts dan masukkan kode seperti pada gambar dibawah ini.
![2](https://user-images.githubusercontent.com/62318725/79533666-9b7ded80-80a2-11ea-878c-6d4001488d09.PNG)
 
57.	Kemudian, buka file tambah-alamat.component.ts dan masukkan kode seperti pada gambar dibawah ini.
![3](https://user-images.githubusercontent.com/62318725/79533668-9c168400-80a2-11ea-80dc-33914651dcf2.PNG)
 
58.	Perbarui kode pada file app.component.ts seperti pada gambar dibawah ini.
![4](https://user-images.githubusercontent.com/62318725/79533669-9caf1a80-80a2-11ea-9f92-870699057172.PNG)
 
59.	Langkah selanjutnya adalah menghapus data. Untuk menambahkan penghapusan data, perlu dilakukan modifikasi pada app.component.ts.
![1](https://user-images.githubusercontent.com/62318725/79533722-cb2cf580-80a2-11ea-953b-1925713a746b.PNG)
 
60.	Pastikan perintah haps pada tombol sudah dilengkapi dengan parameter id data.
![2](https://user-images.githubusercontent.com/62318725/79533725-ccf6b900-80a2-11ea-9cf6-1ee02d7a51c1.PNG)
 
61.	Langkah selanjutnya adalah mendistribusikan aplikasi ke website. Buka terminal(cmd) dan pastikan sudah masuk kedalam project angular lalu jalankan perintah berikut ini.
![langkah 19](https://user-images.githubusercontent.com/62318725/79533757-e39d1000-80a2-11ea-82ba-a8a11ab244ef.PNG)
 
62.	Perintah diatas akan menghasilkan folder dist pada project angular.
![langkah19 1](https://user-images.githubusercontent.com/62318725/79533759-e4ce3d00-80a2-11ea-8426-c15563ca7cfd.PNG)
 
63.	File-file diatas merupakan file hasil deployment angular yang dapat dijalankan diberbagai lingkungan misalnya web, ekstensi chrom, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs dalam XAMPP dan pastikan nama folder pada htdocs adalah buku-alamat. Lalu akses melalui browser dengan alamat localhost/buku-alamat.


