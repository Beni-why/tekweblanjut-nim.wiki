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

![9](https://user-images.githubusercontent.com/62318591/78795482-46294880-79df-11ea-823a-6e1b5c3ddc35.PNG)

![10](https://user-images.githubusercontent.com/62318591/78795487-475a7580-79df-11ea-9346-e8254cf6c56f.PNG)

![11](https://user-images.githubusercontent.com/62318591/78795492-47f30c00-79df-11ea-8b2b-aad6f6cab48f.PNG)

![12](https://user-images.githubusercontent.com/62318591/78795493-488ba280-79df-11ea-9b70-3ddb9e5d6fa5.PNG)

![13](https://user-images.githubusercontent.com/62318591/78795496-49bccf80-79df-11ea-9ac4-233a467a4ab4.PNG)

![14](https://user-images.githubusercontent.com/62318591/78795499-4a556600-79df-11ea-892f-7a5858f2924a.PNG)

![15](https://user-images.githubusercontent.com/62318591/78795501-4aedfc80-79df-11ea-9792-7b4c82e78cf8.png)

![16](https://user-images.githubusercontent.com/62318591/78795502-4c1f2980-79df-11ea-9004-103f5ff15b14.PNG)

![17](https://user-images.githubusercontent.com/62318591/78795505-4cb7c000-79df-11ea-9651-2177e20c1987.PNG)

![18](https://user-images.githubusercontent.com/62318591/78795512-4de8ed00-79df-11ea-9eca-e0e676aea74e.PNG)

![19](https://user-images.githubusercontent.com/62318591/78795516-4e818380-79df-11ea-8fb1-e7ac9f9b0131.PNG)

![20](https://user-images.githubusercontent.com/62318591/78795521-4fb2b080-79df-11ea-8c98-9d415ac6870d.PNG)

![21](https://user-images.githubusercontent.com/62318591/78795529-50e3dd80-79df-11ea-92fe-1ec31de838c4.PNG)

![22](https://user-images.githubusercontent.com/62318591/78795531-517c7400-79df-11ea-9e5a-44548dc9e723.PNG)

![23](https://user-images.githubusercontent.com/62318591/78795536-52ada100-79df-11ea-85f4-863655b3d1da.PNG)

![24](https://user-images.githubusercontent.com/62318591/78795539-53463780-79df-11ea-9cb2-45d0257b3f6e.PNG)

![25](https://user-images.githubusercontent.com/62318591/78795541-53dece00-79df-11ea-824f-0491b86bf3c4.PNG)

![26](https://user-images.githubusercontent.com/62318591/78795542-550ffb00-79df-11ea-8af6-c7cb8f72cbcc.PNG)

![27](https://user-images.githubusercontent.com/62318591/78795545-55a89180-79df-11ea-8588-7f2c14cb6018.PNG)

![28](https://user-images.githubusercontent.com/62318591/78795552-56d9be80-79df-11ea-913c-0c5e97189d2a.PNG)

![29](https://user-images.githubusercontent.com/62318591/78795557-57725500-79df-11ea-8b64-72f578defd89.PNG)

![30](https://user-images.githubusercontent.com/62318591/78795558-580aeb80-79df-11ea-8121-f32dddac5781.PNG)

![31](https://user-images.githubusercontent.com/62318591/78795561-593c1880-79df-11ea-961f-83790b4bdb23.PNG)

![32](https://user-images.githubusercontent.com/62318591/78795565-59d4af00-79df-11ea-863b-cf52aff75bfd.PNG)

![33](https://user-images.githubusercontent.com/62318591/78795566-5a6d4580-79df-11ea-9bbf-2c4134357098.PNG)

![34](https://user-images.githubusercontent.com/62318591/78795572-5b9e7280-79df-11ea-96e1-7611d465020f.PNG)

![35](https://user-images.githubusercontent.com/62318591/78795576-5c370900-79df-11ea-9780-e6f43100e247.PNG)

![36](https://user-images.githubusercontent.com/62318591/78795579-5ccf9f80-79df-11ea-99fa-fcb49b3dd940.PNG)

![37](https://user-images.githubusercontent.com/62318591/78795583-5e00cc80-79df-11ea-913d-2073dfd8a44c.PNG)
![38](https://user-images.githubusercontent.com/62318591/78795587-5e996300-79df-11ea-825c-302440354070.PNG)
![39](https://user-images.githubusercontent.com/62318591/78795592-5fca9000-79df-11ea-97c7-f495bc2ebe0d.PNG)
![40](https://user-images.githubusercontent.com/62318591/78795596-60632680-79df-11ea-9792-7eddfcf6e420.PNG)
![41](https://user-images.githubusercontent.com/62318591/78795415-36a9ff80-79df-11ea-801b-600bc5b66375.PNG)
![42](https://user-images.githubusercontent.com/62318591/78795421-390c5980-79df-11ea-8e58-db8fb93e09a3.PNG)
![43](https://user-images.githubusercontent.com/62318591/78795428-39a4f000-79df-11ea-88df-97cfa5d028b5.PNG)
![44](https://user-images.githubusercontent.com/62318591/78795433-3a3d8680-79df-11ea-9584-108e56262d9b.PNG)
![45](https://user-images.githubusercontent.com/62318591/78795437-3b6eb380-79df-11ea-9c44-78a8ad6be35e.PNG)
![46](https://user-images.githubusercontent.com/62318591/78795439-3c074a00-79df-11ea-8414-a0f0f1b6dd11.PNG)
![47](https://user-images.githubusercontent.com/62318591/78795441-3c9fe080-79df-11ea-9043-6d675f2b938c.PNG)
![48](https://user-images.githubusercontent.com/62318591/78795444-3d387700-79df-11ea-84f8-b3ab61b7e7c2.PNG)
![49](https://user-images.githubusercontent.com/62318591/78795448-3e69a400-79df-11ea-8b5e-dc57143c5cfa.PNG)
![50](https://user-images.githubusercontent.com/62318591/78795451-3f023a80-79df-11ea-8acb-9bd5e7e53767.PNG)