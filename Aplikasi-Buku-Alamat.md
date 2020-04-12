Langkah - langkah Membuat Aplikasi Buku Alamat :
1. Membuat projek buku-alamat
![tw1](https://user-images.githubusercontent.com/62318365/79071402-c4e6f400-7d05-11ea-8c9c-a8668a588161.PNG)
2.  Mengaktifkan projek buku alamat, menggunakan perintah ng serve. Sehingga kita dapat buka pada browser localhost:4200/. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![tw2](https://user-images.githubusercontent.com/62318365/79071460-0a0b2600-7d06-11ea-8dac-8ac4ef9bc6f8.PNG)
3. Mengintegrasikan MD kedalam project Angular dengan menulis perintah ng add @angular/material. Dan memilih tema yang akan di gunakan.
![tw3](https://user-images.githubusercontent.com/62318365/79071544-90c00300-7d06-11ea-8562-847e298ce6ba.PNG)
4.  Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
![tw4](https://user-images.githubusercontent.com/62318365/79071574-b4834900-7d06-11ea-92e5-c9d1482c73bd.PNG)
5. Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:
![tw5](https://user-images.githubusercontent.com/62318365/79071613-e399ba80-7d06-11ea-9422-6d6e75b31ee2.PNG)
6. Tambahkan button pada app.component.html didalam Toolbar
![tw6](https://user-images.githubusercontent.com/62318365/79071663-278cbf80-7d07-11ea-81af-3ba9313a7834.PNG)
7.  Membuat card daftar alamat. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![tw7](https://user-images.githubusercontent.com/62318365/79071703-5440d700-7d07-11ea-9a8b-466e3a8a994b.PNG)
8. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama icon.jpg agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![tw8](https://user-images.githubusercontent.com/62318365/79071733-789cb380-7d07-11ea-95ef-96bfe1aff12c.PNG)
9. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
![tw9](https://user-images.githubusercontent.com/62318365/79071748-8fdba100-7d07-11ea-857b-56585f580e42.PNG)
10. Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian app.module.ts berikut ini :
![tw10](https://user-images.githubusercontent.com/62318365/79071780-c7e2e400-7d07-11ea-93e4-2be60a88ac4c.PNG)
11. Kode pada app.component.html
![tw11](https://user-images.githubusercontent.com/62318365/79071827-f496fb80-7d07-11ea-86c8-8f7f350975fd.PNG)
12. Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
![tw12](https://user-images.githubusercontent.com/62318365/79071983-cebe2680-7d08-11ea-88f5-2ea85bcd3b0f.PNG)
13. Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
![tw13](https://user-images.githubusercontent.com/62318365/79072042-1775df80-7d09-11ea-90ad-984ed2e2bbd2.PNG)
14. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
![tw14](https://user-images.githubusercontent.com/62318365/79072065-34121780-7d09-11ea-9d50-25623f2284d7.PNG)
15. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
![tw15](https://user-images.githubusercontent.com/62318365/79072093-5310a980-7d09-11ea-8be9-13d5ee68b566.PNG)
16. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts
![tw16](https://user-images.githubusercontent.com/62318365/79072119-818e8480-7d09-11ea-9872-79e7de27ec6a.PNG)
17. Hasil nya sebagai berikut : 💯 
![tw17](https://user-images.githubusercontent.com/62318365/79072149-ae429c00-7d09-11ea-83a0-22b326c00b55.PNG)
18. Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:
Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
![tw18](https://user-images.githubusercontent.com/62318365/79072200-eb0e9300-7d09-11ea-8858-873e979137f7.PNG)
19. Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![tw19](https://user-images.githubusercontent.com/62318365/79072276-68d29e80-7d0a-11ea-855f-1787cb2645cd.PNG)
![tw20](https://user-images.githubusercontent.com/62318365/79072288-6ec87f80-7d0a-11ea-8d00-eb786de483ca.PNG)
20. Tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![tw21](https://user-images.githubusercontent.com/62318365/79072313-9c152d80-7d0a-11ea-90fa-948b79472d3b.PNG)
21.  Membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
![tw22](https://user-images.githubusercontent.com/62318365/79072368-e1395f80-7d0a-11ea-9573-48293145d02c.PNG)
22. Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
![tw23](https://user-images.githubusercontent.com/62318365/79072405-0d54e080-7d0b-11ea-8b07-87acddb3ca5e.PNG)
![tw24](https://user-images.githubusercontent.com/62318365/79072410-10e86780-7d0b-11ea-9c8b-058c62acb702.PNG)
23. Tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![tw25](https://user-images.githubusercontent.com/62318365/79072618-37f36900-7d0c-11ea-9a2f-54e1534b56c6.PNG)
24. Instalasi Codeigniter
Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.
Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
![tw26](https://user-images.githubusercontent.com/62318365/79072672-75f08d00-7d0c-11ea-807a-4b0176afcad6.PNG)
25.  Memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
![tw27](https://user-images.githubusercontent.com/62318365/79072700-a2a4a480-7d0c-11ea-8f43-9868ca94c01f.PNG)
26. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
![tw28](https://user-images.githubusercontent.com/62318365/79072742-d384d980-7d0c-11ea-8fa6-f22487009f2f.PNG)
27. Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
![tw29](https://user-images.githubusercontent.com/62318365/79072756-f2836b80-7d0c-11ea-96d5-718fa01d0be4.PNG)
28. Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut:
![tw30](https://user-images.githubusercontent.com/62318365/79072805-37a79d80-7d0d-11ea-9879-be2e8e2276cc.PNG)
29.  Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
![tw31](https://user-images.githubusercontent.com/62318365/79072840-789fb200-7d0d-11ea-9008-02ecf5185420.PNG)
30.  Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
![TW32](https://user-images.githubusercontent.com/62318365/79072869-9bca6180-7d0d-11ea-9977-fb3eb4831e9a.PNG)
31. Buatlah data sample dengan mengeksekusi kode sql berikut ini:
![tw33](https://user-images.githubusercontent.com/62318365/79072923-c87e7900-7d0d-11ea-96f8-2b312c7ee57b.PNG)
32. Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![tw34](https://user-images.githubusercontent.com/62318365/79072946-ea77fb80-7d0d-11ea-9e15-a2f7b309a06a.PNG)
33. Menampilkan Data pada Aplikasi Angular. Update file api.service.ts sehingga menjadi seperti kode berikut:
![tw35](https://user-images.githubusercontent.com/62318365/79072984-2743f280-7d0e-11ea-9fa0-96905fa6f427.PNG)
34. Update file app.component.ts.
![tw36](https://user-images.githubusercontent.com/62318365/79072999-404ca380-7d0e-11ea-9b6e-2cc560549f98.PNG)
35. Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
![tw37](https://user-images.githubusercontent.com/62318365/79073019-56f2fa80-7d0e-11ea-8f86-93628c9d6fe0.PNG)
36. Update file app.component.html sehingga seperti pada kode berikut:
![tw38](https://user-images.githubusercontent.com/62318365/79073033-6c682480-7d0e-11ea-8634-7cbeb445ae39.PNG)
37. Hasil jadi
![tw39](https://user-images.githubusercontent.com/62318365/79073056-8bff4d00-7d0e-11ea-8bc6-8d8da2c85154.PNG)
38. Menambahkan Data Baru. Buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
![tw40](https://user-images.githubusercontent.com/62318365/79073076-a9ccb200-7d0e-11ea-855b-c111e23e560d.PNG)
Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.
39.  Buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
![tw41](https://user-images.githubusercontent.com/62318365/79073094-c79a1700-7d0e-11ea-932f-d77b177946b5.PNG)
ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).
Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.
40. Buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
![tw42](https://user-images.githubusercontent.com/62318365/79073123-f7491f00-7d0e-11ea-86f6-954cfaca191a.PNG)
41. Tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
![tw43](https://user-images.githubusercontent.com/62318365/79073153-2364a000-7d0f-11ea-8801-12206cc95d81.PNG)
42. Membuat List Daftar Alamat Otomatis Diperbarui
Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:
![tw44](https://user-images.githubusercontent.com/62318365/79073164-39726080-7d0f-11ea-980a-a61fd8352375.PNG)
43. Menampilkan Data. Sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
![tw45](https://user-images.githubusercontent.com/62318365/79073186-54dd6b80-7d0f-11ea-8fae-8f338e784f07.PNG)
Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).
44.  Buka file app.component.ts dan sesuaikan kode dengan kode berikut:
![tw46](https://user-images.githubusercontent.com/62318365/79073205-73436700-7d0f-11ea-9bd7-6cf94034ab75.PNG)
Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
45. Buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
![tw47](https://user-images.githubusercontent.com/62318365/79073229-9c63f780-7d0f-11ea-84ac-a564c5506307.PNG)
46. Buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
![tw48](https://user-images.githubusercontent.com/62318365/79073262-be5d7a00-7d0f-11ea-97d1-a222b4069c1f.PNG)
{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.
47. Memperbarui Data. Sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut: 
![tw49](https://user-images.githubusercontent.com/62318365/79073299-0381ac00-7d10-11ea-94e7-2fedf5f1f031.PNG)
Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.
48. Sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
![tw50](https://user-images.githubusercontent.com/62318365/79073327-214f1100-7d10-11ea-99fa-d676b359115e.PNG)
49. Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:
![tw51](https://user-images.githubusercontent.com/62318365/79073343-388dfe80-7d10-11ea-9ced-8352ab9b4091.PNG)
Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.
50. Menghapus Data. Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
![tw52](https://user-images.githubusercontent.com/62318365/79073367-5d827180-7d10-11ea-8770-6d1973cf08a2.PNG)
51.  Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![tw53](https://user-images.githubusercontent.com/62318365/79073384-6ffcab00-7d10-11ea-8ff1-368a5257bacb.PNG)
52. Mendistribusikan Aplikasi ke Website. Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
![tw54](https://user-images.githubusercontent.com/62318365/79073401-886cc580-7d10-11ea-87eb-2a75a3261b98.PNG)
53. Perintah tersebut akan menciptakan folder dist pada proyek Angular.
![tw55](https://user-images.githubusercontent.com/62318365/79073413-99b5d200-7d10-11ea-8bea-f59d77a3cc90.PNG)
File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web. File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.
HASILNYA 👍 💯 🥇 
![tw56](https://user-images.githubusercontent.com/62318365/79073430-ba7e2780-7d10-11ea-98c0-f1797a4ed2b3.PNG)
Sekian dan Terima Kasih :)))))))