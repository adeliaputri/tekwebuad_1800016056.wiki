Langkah  Membuat Navigasi
1.   Buka CMD dan masuk ke dalam Direktori yang telah dibuat contohnya cd nama direktori yaitu cd tekweb1800016056. 
2.   Setelah masuk kedalam direktori, ketik perintah **ng serve** berfungsi untuk mengaktifkan localhost agar dapat dilihat
![1](https://user-images.githubusercontent.com/62319506/78154635-aca1ea00-7466-11ea-91f7-d4d92099c577.jpg)
3.   Sebelum itu kita bisa memilih gambar yang diinginkan  dan dapat menampilkan gambar tersebut dengan syntax src. Dapat dilihat pada gambar dibawah ini saya memasukkan perintah src=”assets/FAST_UAD/jpg” berarti file gambar disimpan pada folder assets dengan nama gambar yaitu FAST_UAD
![2](https://user-images.githubusercontent.com/62319506/78154515-8e3bee80-7466-11ea-9349-a8ac47b4ea98.jpg)
4.   Letakkan gambar folder yang sama dengan folder utama
![3](https://user-images.githubusercontent.com/62319506/78154528-9136df00-7466-11ea-9520-b1e7e87a848e.jpg)
5.   Mengubah atau melakukan modifikasi pada bagian file app.component.html. untuk mendapatkan tampilan yang diinginkan
![4](https://user-images.githubusercontent.com/62319506/78154529-92680c00-7466-11ea-9305-0ae59521a7d0.jpg)
6.   Kita dapat melakukan pemanggilan link pada bagian home dan student dengan cara menambahkan syntax href, seperti pada gambar dibawah ini.
![5](https://user-images.githubusercontent.com/62319506/78154533-93993900-7466-11ea-8a15-d9862436307e.jpg)
7.   Jika berhasil maka pada tulisan home dan  student akan berubah menjadi warna biru, seperti pada gambar dibawah ini
![6](https://user-images.githubusercontent.com/62319506/78154539-94ca6600-7466-11ea-874c-9be6bbeaa73b.jpg)
Cara Membuat folder baru dan menambahkan file didalamnya secara otomatis
8.   Buka folder tekweb1800016056   src    app,  klik kanan , pilih git bash here. Ini berarti bahwa kita akan masuk dan melakukan modifikasi pada didalam folder app
![7](https://user-images.githubusercontent.com/62319506/78154542-9562fc80-7466-11ea-949c-9801b4c0ac82.jpg)
9.   Masukkan perintah ng generate component pages/student
10.  Setelah berhasil, masukkan perintah ng generate component pages/home
Hal tersebut berfungsi untuk membuat folder baru dengan nama pages yang didalamnya berisi folder student  dan home  
![8](https://user-images.githubusercontent.com/62319506/78154548-972cc000-7466-11ea-96c6-ef80b57f9b56.jpg)
11.  Folder  yang telah berhasil dibuat (folder pages) akan terlihat di dalam folder app.
![9](https://user-images.githubusercontent.com/62319506/78154551-985ded00-7466-11ea-91ef-abc97830170d.jpg)
Cara melakukan navigasi 
>>> Bagian home
12.  Pastikan langkah-langkah sebelumnya telah berhasil di lakukan. 
13.  Selanjutnya buka file-file yang ada didalam folder app termasuk file yang ada didalam folder pages.
14.  Pastikan di file app.module.ts telah dilakukan pemanggilan terhadap file homecomponent, contohnya dapat dilihat pada gambar dibawah ini. 
15.  Biasanya apabila kita melakukan penambahan folder menggunakan gitbash hal tersebut akan secara otomatis ditambahkan
![10](https://user-images.githubusercontent.com/62319506/78154558-998f1a00-7466-11ea-8639-50c0b7b17114.jpg)
16.  Kemudian buka file app.routing-module.ts . masukkan syntax pada bagian const routes: Routes 
{ 
   path:’home’,
   component:HomeComponent
 }
![11](https://user-images.githubusercontent.com/62319506/78154574-9bf17400-7466-11ea-8a73-902a62e18474.jpg)
17.  Kita dapat melakukan modifikasi tampilan home dengan mengedit pada file home.component.html. Maka tampilannya akan seperti gambar dibawah ini
![12](https://user-images.githubusercontent.com/62319506/78154585-9e53ce00-7466-11ea-93a0-1fc5834c7ba8.jpg)
18.  Lakukan routing link. Dapat dilakukan dari file app.component.html, tambahkan syntax routerLink=”/alamatnya”. Contohnya routerLink=”/home”.  Berarti tulisan Home apabila di klik akan berpindah ke halaman home. Dapat dilihat pada gambar dibawah ini
![13](https://user-images.githubusercontent.com/62319506/78154592-9f84fb00-7466-11ea-9c9f-96b7191d733b.jpg)
>>> Bagian Student
19.  Langkahnya hampir sama melakukan navigasi home.
![14](https://user-images.githubusercontent.com/62319506/78154599-a0b62800-7466-11ea-965c-06121ceaf462.jpg)
20.  Tambahkan syntax pada file app.routing-module.ts . masukkan syntax pada bagian const routes: Routes 
{ 
path:’student’,
component:StudentComponent
 	}
Contohnya dapat dilihat dari gambar dibawah ini.
![15](https://user-images.githubusercontent.com/62319506/78154605-a27feb80-7466-11ea-928c-97d5c63e5f11.jpg)
21.  Kita dapat melakukan modifikasi tampilan home dengan mengedit pada file student.component.html. Maka tampilannya akan seperti gambar dibawah ini
![16](https://user-images.githubusercontent.com/62319506/78154607-a3b11880-7466-11ea-8b68-ef0437c23855.jpg)
>>> Bagian Membuat Halaman-Baru
22.  Masukkan perintah ng generate component pages/Halaman-baru
Hal tersebut berfungsi untuk membuat folder baru dengan nama pages yang didalamnya berisi folder Halaman-baru
![17](https://user-images.githubusercontent.com/62319506/78154613-a4e24580-7466-11ea-9d9b-90acad92f4e4.jpg)
23.  Jika berhasil maka pada folder pages akan ada folder Halaman-baru yang telah dibuat.
![18](https://user-images.githubusercontent.com/62319506/78154616-a6ac0900-7466-11ea-9d12-dacc0c4db526.jpg)
24.  Isi dari folder Halaman-baru yang dibuat
![19](https://user-images.githubusercontent.com/62319506/78154622-a875cc80-7466-11ea-9492-7c34a7cdad32.jpg)
25.  Tambahkan syntax pada file app.routing-module.ts . masukkan syntax pada bagian const routes: Routes 
{ 
path:’halaman-baru’,
component:HalamanComponent
 	}
Contohnya dapat dilihat dari gambar dibawah ini.
26.  Pastikan di file app.module.ts telah dilakukan pemanggilan terhadap file HalamanBaruComponent, contohnya dapat dilihat pada gambar dibawah ini. 
27.  Hal ini dapat dilihat di gambar dibawah :
![20](https://user-images.githubusercontent.com/62319506/78154629-aa3f9000-7466-11ea-8254-bc86342c0b41.jpg)
28.  Kita dapat melakukan modifikasi tampilan home dengan mengedit pada file Halaman-baru.component.html. Maka tampilannya akan seperti gambar dibawah ini
![21](https://user-images.githubusercontent.com/62319506/78154634-ab70bd00-7466-11ea-9248-1120a173cdb0.jpg)

Hasil Tampilan :
![22](https://user-images.githubusercontent.com/62319506/78157921-cf360200-746a-11ea-8b33-baa7ece1e26f.jpg)
![23](https://user-images.githubusercontent.com/62319506/78157940-d52be300-746a-11ea-9031-a8bff2817869.jpg)
![24](https://user-images.githubusercontent.com/62319506/78157944-d65d1000-746a-11ea-9876-1c770e89af5a.jpg)


