1. buat program dahulu pada angular cmd ng new project-uas dan hasilnya kurang lebih seperti ini
![1](https://user-images.githubusercontent.com/62319906/88693209-37e76f80-d129-11ea-9f94-40c1a211c887.JPG)

2. install material design pada projek angular kita dengan perintah

ng add @angular/material
![2](https://user-images.githubusercontent.com/62319906/88693211-37e76f80-d129-11ea-949c-698d48b33b3b.JPG)

3. buat component baru hapus, home, login, tambah dengan perintah

ng g c login // untuk halaman login ng g c home // untuk halaman home ng g c tambah // untuk dialog tambah data ng g c hapus // untuk dialog hapus

dan hasil foldernya akan seperti ini:
![3](https://user-images.githubusercontent.com/62319906/88693214-38800600-d129-11ea-957e-4451e2872da1.JPG)

4. buat file material.ts pada folder app lalu masukan code berikut
![4](https://user-images.githubusercontent.com/62319906/88693216-39189c80-d129-11ea-8934-9ab604ea0dfd.JPG)
![4a](https://user-images.githubusercontent.com/62319906/88693148-2736f980-d129-11ea-86b8-d3cd55fbad26.JPG)

5. setelah itu pada app.module.ts masukan code seperti berikut
![5](https://user-images.githubusercontent.com/62319906/88693155-28682680-d129-11ea-93fe-6cc817483d44.JPG)

6. atur routingnya seperti berikut 
![6](https://user-images.githubusercontent.com/62319906/88693157-29995380-d129-11ea-914d-304d604ad4e4.JPG)

7. pada app.component.html ubah jadi seperti ini
![7](https://user-images.githubusercontent.com/62319906/88693161-2a31ea00-d129-11ea-8b2f-4be6cc559bb7.JPG)

8. codingan untuk login.component.html
![8](https://user-images.githubusercontent.com/62319906/88693163-2aca8080-d129-11ea-8b63-48dce61e9890.JPG)

9. tambahkan fungsi masuk pada login.component.ts seperti gambar berikut, ketika usernamenya azhar dan passwordnya 1 maka akan masuk ke halaman home tetapi jika username dan password salah maka akan tetap berada pada halaman login
![9](https://user-images.githubusercontent.com/62319906/88693166-2b631700-d129-11ea-9f4c-e0abfe88aca4.JPG)

10. codingan untuk login.component.css
![10](https://user-images.githubusercontent.com/62319906/88693168-2bfbad80-d129-11ea-9603-f051bfe64399.JPG)

11. tampilan halaman login
![11](https://user-images.githubusercontent.com/62319906/88693171-2c944400-d129-11ea-8d29-20b9adc1a653.JPG)

12. codingan untuk home.component.html
![12](https://user-images.githubusercontent.com/62319906/88693174-2d2cda80-d129-11ea-9e5e-8d6d732fb6cf.JPG)

13. codingan untuk home.component.css
![13](https://user-images.githubusercontent.com/62319906/88693176-2dc57100-d129-11ea-8e02-f70eaffa473b.JPG)

14. codingan untuk home.component.ts
![14](https://user-images.githubusercontent.com/62319906/88693177-2e5e0780-d129-11ea-8f06-377a90d72e71.JPG)
![14a](https://user-images.githubusercontent.com/62319906/88693178-2ef69e00-d129-11ea-9e8f-1b304aaaa3ea.JPG)

15. dan beginilah tampilan home
![15](https://user-images.githubusercontent.com/62319906/88693179-2f8f3480-d129-11ea-9fa0-c697b62ea116.JPG)

16. berikutnya kita ubah codingan tambah.component.html menjadi seperti berikut
![16](https://user-images.githubusercontent.com/62319906/88693181-3027cb00-d129-11ea-9061-afc28b761a6e.JPG)

17. tambah.component.css
![17](https://user-images.githubusercontent.com/62319906/88693182-30c06180-d129-11ea-8c15-b68b3ff69b8e.JPG)

18. tambah.component.ts
![18](https://user-images.githubusercontent.com/62319906/88693184-30c06180-d129-11ea-8770-0e39f140f76a.JPG)

19. tampilan dialog tambah
![19](https://user-images.githubusercontent.com/62319906/88693186-3158f800-d129-11ea-8f82-3eaa45f3f153.JPG)

20. berikutnya kita ubah hapus.component.html menjadi seperti ini
![20](https://user-images.githubusercontent.com/62319906/88693188-31f18e80-d129-11ea-8885-a1ee18226d56.JPG)

21. hapus.component.css
![21](https://user-images.githubusercontent.com/62319906/88693191-328a2500-d129-11ea-9697-635cf9f63377.JPG)

22. hapus.component.ts
![22](https://user-images.githubusercontent.com/62319906/88693193-3322bb80-d129-11ea-8da7-a49395f4a3cf.JPG)

23. tampilan dialog hapus komik
![23](https://user-images.githubusercontent.com/62319906/88693195-33bb5200-d129-11ea-8744-09f62337ce24.JPG)

24. setelah itu kita mulai membuat rest-api dengan framework codeIgniter, pertama kita buat database project_uas dengan nama tabel komik dan sesuaikan kolomnya seperti dibawah ini
![24](https://user-images.githubusercontent.com/62319906/88693196-3453e880-d129-11ea-9fc3-225b399f5a88.JPG)

25. selanjutnya config/database.php configurasikan menjadi seperti ini agar dapat membaca database project_uas
![25](https://user-images.githubusercontent.com/62319906/88693197-34ec7f00-d129-11ea-892d-5203cbf2e895.JPG)

26. kita buat controller baru bernama komik.php dan masukan codingan fungsi CRUD seperti berikut
![26](https://user-images.githubusercontent.com/62319906/88693199-35851580-d129-11ea-971a-c5535d58c0e8.JPG)

27. jika sudah pada config/config.php ubah link base_url menjadi seperti ini
![27](https://user-images.githubusercontent.com/62319906/88693201-361dac00-d129-11ea-86ff-751924bdcdd7.JPG)

28. setelah itu kita integrasikan project angular yang sudah kita buat dengan rest-api yang sudah kita konfigurasi. pada project daftar komik kita buat services api dengan perintah

 ng g service api
jika sudah tambah fungsi" berikut
![28](https://user-images.githubusercontent.com/62319906/88693203-36b64280-d129-11ea-910d-253527211db3.JPG)

29. sebelumnya pastikan dulu mysql dan apache pada xampp sudah nyala lalu coba kita jalankan project_uas kita dengan perintah

ng serve
![29](https://user-images.githubusercontent.com/62319906/88693206-374ed900-d129-11ea-96b7-d04ebdc21b03.JPG)
