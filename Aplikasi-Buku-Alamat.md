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