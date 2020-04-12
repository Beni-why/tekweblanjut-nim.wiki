pertama kita membuat folder buku-alamat melalui command line(cmd) dengan perintah ng new buku-alamat,nama folder tidak boleh mengunakan garis bawah.kemudian akan muncul Would you like to add Angular routing? (y/N). maka selanjutnya ketik y kemudian enter.kemudian pilih css kemudian enter lagi.seperti gambar berikut:
![1](https://user-images.githubusercontent.com/62318591/78795454-3f9ad100-79df-11ea-9029-346a32c7c542.PNG)

kemudian masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut,apabila proses sukses maka akn muncul compiled succerssfully.
![2](https://user-images.githubusercontent.com/62318591/78795460-40336780-79df-11ea-89b2-305a605bdb53.PNG)

selanjutnya memasang template dengan perintah ng add @angular/material,kemudian pilih sesuai keinginan template yang ingin di gunakan:
![3](https://user-images.githubusercontent.com/62318591/78795464-41649480-79df-11ea-996c-244c8349900e.PNG)

Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan tambahkan import {MatToolbarModule} from '@angular/material/toolbar'; dan MatToolbarModule seperti pada kode program berikut:
![4](https://user-images.githubusercontent.com/62318591/78795469-41fd2b00-79df-11ea-9a78-28fa548ba173.PNG)

selanjutnya buka app.component.html kemudian tambah kode program seperti berikut,tampilan ini di gunakan untuk mengubah tampilan utama pada web buku alamat.

![5](https://user-images.githubusercontent.com/62318591/78795470-432e5800-79df-11ea-9d74-1f9d03369c00.PNG)

selanjutnya membuat toolbar yaitu kita akan menambahkan tombol buat alamat.pertama buka app.component.css kemudian tambahkan kode program berikut:

![6](https://user-images.githubusercontent.com/62318591/78795472-43c6ee80-79df-11ea-9d2b-406ba4d5e17d.PNG)

pada app.module.ts tambahkan import {MatButtonModule} from '@angular/material/button'; dan MatButtonModule, seperti pada gambar:
![7](https://user-images.githubusercontent.com/62318591/78795475-445f8500-79df-11ea-9a8e-8f778803fc6c.PNG)

kemudian buka app.component.html kemudian tambahkan kode program seperti berikut ini:

![8](https://user-images.githubusercontent.com/62318591/78795479-4590b200-79df-11ea-899d-f704dd91073b.PNG)

Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.
Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

![9](https://user-images.githubusercontent.com/62318591/78795482-46294880-79df-11ea-823a-6e1b5c3ddc35.PNG)

Membuat desain card pada app.component.html seperti kode program di bawah. Gambar pada matListAvatar mengarah pada folder src/assets.Anda perlu memindahkan gambar dengan nama avatar.png ke dalam foldef buku-alamat >> src >> assets agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

![10](https://user-images.githubusercontent.com/62318591/78795487-475a7580-79df-11ea-9346-e8254cf6c56f.PNG)

Agar tampilan lebih menarik maka tambahkan CSS pada app.component.css. CSS container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![11](https://user-images.githubusercontent.com/62318591/78795492-47f30c00-79df-11ea-8b2b-aad6f6cab48f.PNG)

Membuat List Menu
List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE.Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode import {MatMenuModule} from '@angular/material/menu'; dan MatMenuModule pada bagian berikut ini:
Pada app.module.ts 

![12](https://user-images.githubusercontent.com/62318591/78795493-488ba280-79df-11ea-9b70-3ddb9e5d6fa5.PNG)

sedangkan pada app.component.html tambahkan kode seperti berikut:

![13](https://user-images.githubusercontent.com/62318591/78795496-49bccf80-79df-11ea-9ac4-233a467a4ab4.PNG)

Dialog Penambahan Alamat
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru.Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts seperti gambar di bawah

![14](https://user-images.githubusercontent.com/62318591/78795499-4a556600-79df-11ea-892f-7a5858f2924a.PNG)

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah ng generate component tambah-alamat.Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:

![15](https://user-images.githubusercontent.com/62318591/78795501-4aedfc80-79df-11ea-9792-7b4c82e78cf8.png)

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru yaitu import { TambahAlamatComponent } from './tambah-alamat/tambah-alamat.component';
Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts

![16](https://user-images.githubusercontent.com/62318591/78795502-4c1f2980-79df-11ea-9004-103f5ff15b14.PNG)

selanjutnya membuat desain tampilan pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut: 

![17](https://user-images.githubusercontent.com/62318591/78795505-4cb7c000-79df-11ea-9651-2177e20c1987.PNG)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.

![18](https://user-images.githubusercontent.com/62318591/78795512-4de8ed00-79df-11ea-9eca-e0e676aea74e.PNG)

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

![19](https://user-images.githubusercontent.com/62318591/78795516-4e818380-79df-11ea-8fb1-e7ac9f9b0131.PNG)

Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:
Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
 ng generate component detail-alamat
Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

![20](https://user-images.githubusercontent.com/62318591/78795521-4fb2b080-79df-11ea-8c98-9d415ac6870d.PNG)

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

![21](https://user-images.githubusercontent.com/62318591/78795529-50e3dd80-79df-11ea-92fe-1ec31de838c4.PNG)

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![22](https://user-images.githubusercontent.com/62318591/78795531-517c7400-79df-11ea-9e5a-44548dc9e723.PNG)

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog.
Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
 ng g c dialog-konfirmasi
Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.

![23](https://user-images.githubusercontent.com/62318591/78795536-52ada100-79df-11ea-85f4-863655b3d1da.PNG)

Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![24](https://user-images.githubusercontent.com/62318591/78795539-53463780-79df-11ea-9cb2-45d0257b3f6e.PNG)

Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![25](https://user-images.githubusercontent.com/62318591/78795541-53dece00-79df-11ea-824f-0491b86bf3c4.PNG)

selanjutnya adalah membuat Api mwngunakan codeigniter mewajibkan untuk memiliki aplikasi xampp yang di dalam nya sudah ada apache dan mysql.
API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)
downliad melalu web github https://github.com/faridsurya/restapi_codeigniter3 kemudian ekstraksi fielkemudian pidahkan file ke dalam fokdel htdoc yang berada di folder xampp kemudian remane menjaid rest-api.

Mengatur Koneksi HTTP Angular
Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:

![26](https://user-images.githubusercontent.com/62318591/78795542-550ffb00-79df-11ea-8af6-c7cb8f72cbcc.PNG)

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah ng g service api melalui terminal.
Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.Selanjutnya adalah membuat fungsi pada api.service.ts.

![27](https://user-images.githubusercontent.com/62318591/78795545-55a89180-79df-11ea-8588-7f2c14cb6018.PNG)

Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.

![28](https://user-images.githubusercontent.com/62318591/78795552-56d9be80-79df-11ea-913c-0c5e97189d2a.PNG)

Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.
Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network apabila status terlihat "OK" berarti aplikasi angular sudah berjalan dengan baik.

Menampilkan Data Server
Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular.

Menyediakan Data pada API
Kita kembali pada aplikasi API Codeigniter.

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.kemudian buat tabel seperti pada gambar berikut kemudian Buatlah data sample dengan mengeksekusi kode sql berikut ini:
INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');

![29](https://user-images.githubusercontent.com/62318591/78795557-57725500-79df-11ea-8b64-72f578defd89.PNG)

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![30](https://user-images.githubusercontent.com/62318591/78795558-580aeb80-79df-11ea-8121-f32dddac5781.PNG)

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![31](https://user-images.githubusercontent.com/62318591/78795561-593c1880-79df-11ea-961f-83790b4bdb23.PNG)

Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.


Menampilkan Data pada Aplikasi Angular
Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular.

Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:

![32](https://user-images.githubusercontent.com/62318591/78795565-59d4af00-79df-11ea-863b-cf52aff75bfd.PNG)

kedua, Update file app.component.ts.

![33](https://user-images.githubusercontent.com/62318591/78795566-5a6d4580-79df-11ea-9bbf-2c4134357098.PNG)

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

![34](https://user-images.githubusercontent.com/62318591/78795572-5b9e7280-79df-11ea-96e1-7611d465020f.PNG)

Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

Ketiga, update file app.component.html sehingga seperti pada kode berikut:

![35](https://user-images.githubusercontent.com/62318591/78795576-5c370900-79df-11ea-9780-e6f43100e247.PNG)

Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

![36](https://user-images.githubusercontent.com/62318591/78795579-5ccf9f80-79df-11ea-99fa-fcb49b3dd940.PNG)

Menambahkan Data Baru
Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database.
Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

![37](https://user-images.githubusercontent.com/62318591/78795583-5e00cc80-79df-11ea-913d-2073dfd8a44c.PNG)

Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:

![38](https://user-images.githubusercontent.com/62318591/78795587-5e996300-79df-11ea-825c-302440354070.PNG)

ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).

Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:

![39](https://user-images.githubusercontent.com/62318591/78795592-5fca9000-79df-11ea-97c7-f495bc2ebe0d.PNG)

Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).

Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).

Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan import { FormsModule, ReactiveFormsModule } from '@angular/forms';

Membuat List Daftar Alamat Otomatis Diperbarui
Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.tsdan tambahkan kode berikut :
buatAlamat()
  {
    const dialogRef = this.dialog.open(TambahAlamatComponent, {
      width: '450px',      
    });
    dialogRef.afterClosed().subscribe(result => {
      this.getData(); // data diambil lagi dari server saat dialog tertutup
    });
  }

Menampilkan Data
Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:

Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

![40](https://user-images.githubusercontent.com/62318591/78795596-60632680-79df-11ea-9792-7eddfcf6e420.PNG)

Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:

![41](https://user-images.githubusercontent.com/62318591/78795415-36a9ff80-79df-11ea-801b-600bc5b66375.PNG)

Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:

![42](https://user-images.githubusercontent.com/62318591/78795421-390c5980-79df-11ea-8e58-db8fb93e09a3.PNG)

Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.
Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

![43](https://user-images.githubusercontent.com/62318591/78795428-39a4f000-79df-11ea-88df-97cfa5d028b5.PNG)

{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

Memperbarui Data
Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:

Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

![44](https://user-images.githubusercontent.com/62318591/78795433-3a3d8680-79df-11ea-9584-108e56262d9b.PNG)

Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:

![45](https://user-images.githubusercontent.com/62318591/78795437-3b6eb380-79df-11ea-9c44-78a8ad6be35e.PNG)

Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

![46](https://user-images.githubusercontent.com/62318591/78795439-3c074a00-79df-11ea-8414-a0f0f1b6dd11.PNG)

Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

![47](https://user-images.githubusercontent.com/62318591/78795441-3c9fe080-79df-11ea-9043-6d675f2b938c.PNG)

Menghapus Data
Untuk menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:

![48](https://user-images.githubusercontent.com/62318591/78795444-3d387700-79df-11ea-84f8-b3ab61b7e7c2.PNG)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![49](https://user-images.githubusercontent.com/62318591/78795448-3e69a400-79df-11ea-8b5e-dc57143c5cfa.PNG)

Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
ng build --base-href ./

![50](https://user-images.githubusercontent.com/62318591/78795451-3f023a80-79df-11ea-8acb-9bd5e7e53767.PNG)

tambahan :

1.tentunya dalam mebuat aplikasi angular ini banyakl di temukan erorr,namun eror yang terjadi hanya karena tingkat ketelitian yang kurang,seperti pada saat saya memindahkan file rest-api ke dalam folder xampp,ternyata folder tersebut saya letakan di folder xampp yang tidak aktif dan yang terjadi maka keterangan STATUS pada network saat di buka melalui console terlihat erorr,

2.selain itu juga tidak munculnya alert konfirmasi delete pada saat saya klik delete,hal tersebut terjadi karena pada app.component.html pada button delete tidak ada menu klik untuk kode program yang benar aternyata seperti berikut:
            <button mat-menu-item (click)="konfirmasiHapus(item.id)">Delete</button>

3.pada saat browser di jalankan masih terjadi eror pada tampilan webnya ternyata kesalahan terletak pada file tambah-alamat.component.ts class simpan data yang benar kode programnya adalah seperti berikut 
simpan(data)
  {
    if(data.id == undefined)
    {
      this.api.simpan(data).subscribe(res=>{
        this.dialogRef.close(true);
      });
    }else{
      this.api.ubah(data).subscribe(res=>{
        this.dialogRef.close(true);
      })
    }
  }  