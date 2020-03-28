## **APA ITU ANGULAR JS ?**

     **YUK KEPOIN APA ITU ANGULAR JS DAN CARA INSTALLASINYA 👍** 

_Angular JS merupakan framework javascript open souce yang dirilis oleh google pada tahun 2009. Konsep dari Angular JS adalah meningkatkan fungsi dari HTML untuk membangun web app. Bayangkan awalnya HTML hanya digunakan untuk membuat halaman website statis dan kini bisa berfungsi untuk membuat web app dengan menggunakan Angular JS._

      KEUNGGULAN ANGULAR JS : 

1. Mengenalkan browser dengan sintak HTML baru

      HTML5 telah menawarkan elemen baru seperti video, audio, canvas dan sebagainya. Dengan Angular JS kita dapat 
      menambah banyak lagi elemen baru yang dimengerti oleh browser seperti draggable yang berfungsi agar elemen bisa di 
      drag, zippy yang membuat akordion, juga sintak bisa dibuat dalam bahasa indonesia seperti <sembunyikan> yang 
      berfungsi jika diklik maka elemen akan disembunyikan. Fungsi ini disebut Directive. Kitalah yang bertanggung jawab 
      dalam pembuatan atau penambahan fungsi elemen HTML atau dengan kata lain kita mengajari browser mengerti bahasa 
      sintak HTML yang kita buat.

2. HTML Template

      Template yang digunakan Angular JS adalah template HTML biasa dengan penambahan ekspresi. Tidak perlu template yang 
      memiliki engine khusus

3. Dependency Injection

      Developer dapat membuat beberapa komponen kode yang bisa digunakan fungsinya berulang kali. Komponen ini disebut 
      juga reusable komponen. Developer dapat memanggil komponen yang dibuat secara terpisah. yaitu No data.




**BERIKUT INI MERUPAKAN LANGKAH-LANGKAH MENGINSTALL ANGULAR DAN MEMBUAT FILE BARU :**

1. Sebelumnya pastikan PC anda sudah terinstall node js dan npm. jika belum silahkan download terlebih dahulu di https://nodejs.org/en/download/

2. Selanjutnya buka command prompt untuk mengecek apakah node js dan npm benar-benar sudah terinstall. 
Ketikkan perintah node -v dan npm -v untuk memastikan node js dan npm sudah terinstall atau belum

3. Kemudian kita dapat melakukan install angular melalui command prompt dengan memasukkan perintah :
_npm install -g @angular/cli_. 

Dapat dilihat gambar dibawah ini merupakan hasil ketika kita sudah memasukkan perintah **npm install - g @angular/cli.** 
> Hal yang paling penting untuk diperhatikan adalah pastikan perintah sudah sesuai, karena ketika kita memasukkan perintah yang salah seperti npm install **- g @ angular**/cli (maka akan terjadi error), kemudian pastikan juga anda sudah terkoneksi dengan jaringan internet. 
![1](https://user-images.githubusercontent.com/62319506/77816582-429be480-70f6-11ea-9499-aa82248a5b29.jpg)

> ![2](https://user-images.githubusercontent.com/62319506/77816583-43cd1180-70f6-11ea-86c3-0abbc8404595.jpg)

4. Langkah selanjutnya masukkan perintah **ng --version** berfungsi untuk melihat secara detail angular yang sudah terinstall . dapat dilihat hasilnya pada gambar di bawah ini .
![3](https://user-images.githubusercontent.com/62319506/77816585-44fe3e80-70f6-11ea-9c8a-f684528eebbd.jpg). 

5. Langkah berikutnya adalah membuat projek baru dengan nama yang diinginkan . contohnya saya ingin membuat projek dengan nama tekweb1800016056. Kita dapat memasukkan perintah **ng new tekweb1800016056**. 
 > *  Kemudian jika sudah akan ada muncul pertanyaan seperti ini _would you like to add Angular routing ? (y/N) _. Maka masukkan atau ketikkan huruf y yang berarti yes. 
 > *  Selanjutnya akan ada perintah untuk memilih format stylesheet yang diinginkan . disini saya memilih menggunakan format CSS. hasilnya akan terlihat pada gambar dibawah ini
![4](https://user-images.githubusercontent.com/62319506/77816587-462f6b80-70f6-11ea-89b9-ff1c2a9cbaa8.jpg)

6. Selanjutnya untuk melihat hasil yang telah dibuat masukkan perintah :
_ng serve_. 
Maka akan muncul hasil seperti ini.
![5](https://user-images.githubusercontent.com/62319506/77816589-47609880-70f6-11ea-8d5a-01a25fb0de48.jpg)

SELANJUTNYA LANGKAH MELAKUKAN MODIFIKASI ATAU PENAMBAHAN FILE BARU :

7. Kemudian buka lah pada google chrome atau app untuk mengakses website yang ada dengan mengetikkan : 
http://localhost:4200/
Maka akan muncul tampilan seperti ini 
![6](https://user-images.githubusercontent.com/62319506/77816590-4891c580-70f6-11ea-83bd-f7a3698f623a.jpg)

8. Selanjutnya buka folder **tekweb1800016056 - src - app** . Kemudian buka seluruh file yang ada di folder app seperti gambar dibawah ini .
> ![7](https://user-images.githubusercontent.com/62319506/77820747-0dec5500-7117-11ea-8971-b5f63814f3bf.jpg)

> ![8](https://user-images.githubusercontent.com/62319506/77820748-10e74580-7117-11ea-97b5-5f8b236cf51a.jpg)

9. Kemudian buka file **app.component.ts** , **app.component.html** dan file lain yang diperlukan untuk melakukan modifikasi
![9](https://user-images.githubusercontent.com/62319506/77820749-12b10900-7117-11ea-92ff-644100b4fd9e.jpg)

10. Selanjutnya membuat file baru dengan nama Halaman-utama.html ,  masukkan isi dari hmtl tersebut
![10](https://user-images.githubusercontent.com/62319506/77820754-15136300-7117-11ea-88d5-4bdf05e5d90c.jpg)

11.  Setelah halaman-utama.html dibuat, maka lakukan pengubahan dibagian file app.component.ts, ubah barisan templateUrl yang semula berisi pemanggilan terhadap file app.component.html menjadi pemanggilan file Halaman-utama.html yang telah dibuat tadi. 
![11](https://user-images.githubusercontent.com/62319506/77820755-1775bd00-7117-11ea-9e62-f0056bf7b32a.jpg)

12. Ada bagian index.html kita tidak perlu mengubah apapun.
![12](https://user-images.githubusercontent.com/62319506/77820756-18a6ea00-7117-11ea-9987-9470ef1b2c24.jpg)

13. Langkah terakhir adalah melihat kembali web atau localhost:4200 yang telah dibuat. maka tampilannya akan seperti isi file dari Halaman-utama.html
![13](https://user-images.githubusercontent.com/62319506/77820758-19d81700-7117-11ea-840f-deca76dee58e.jpg)

