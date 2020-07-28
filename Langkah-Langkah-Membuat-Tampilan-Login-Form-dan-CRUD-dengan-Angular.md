Halaman yang dibuat adalah login, jadi user akan login dengan username dan password kemudian akan masuk pada halaman Aplikasi Data.

1. ng new untuk membuat app ( ng new nama aplikasi) disini nama appnya adalah uastekweb

2. Kemudian butalah folder pada app/material-design dengan nama material.ts

![Capture2 1](https://user-images.githubusercontent.com/62325591/88678724-9c5feb80-d0a3-11ea-8691-fa4279773036.PNG)

![Capture2 2](https://user-images.githubusercontent.com/62325591/88678730-9d911880-d0a3-11ea-8535-75549d98e787.PNG)

3. Menggabungkan Login ( ng g c login ) pada cmd

![Capture3 1](https://user-images.githubusercontent.com/62325591/88678732-9e29af00-d0a3-11ea-859a-3dad60e7ca4d.PNG)

![Capture3 2](https://user-images.githubusercontent.com/62325591/88678735-9ec24580-d0a3-11ea-9a6e-84f22e0edb5d.PNG)

4. Menggabungkan buku alamat ( ng g c buku-alamat )

![Capture4](https://user-images.githubusercontent.com/62325591/88678739-9f5adc00-d0a3-11ea-8002-4f9a85ba524e.PNG)

5. Menggabungkan module buku alamat ( ng g module buku-alamat )

6. Membuat tambah alamat di dalam folder buku alamat ( ng generate component buku-alamat/tambah-alamat )

![Capture6](https://user-images.githubusercontent.com/62325591/88678742-9ff37280-d0a3-11ea-8849-d1a0878fec96.PNG)

7. Membuat detail alamat di dalam folder buku alamat ( ng g c buku-alamat/detail-alamat )

![Capture7](https://user-images.githubusercontent.com/62325591/88678747-a08c0900-d0a3-11ea-8ea7-99ff940e21c4.PNG)

8. Membuat dialog konfirmasi di dalam folder buku alamat ( ng g c buku-alamat/dialog-konfirmasi )

![Capture8](https://user-images.githubusercontent.com/62325591/88678751-a08c0900-d0a3-11ea-9be0-7091bf189dad.PNG)

9. Untuk membuat url baru tambahkan kode berikut pada app-routing.module.ts 

![Capture9](https://user-images.githubusercontent.com/62325591/88678754-a1249f80-d0a3-11ea-871c-0bf94edc6894.PNG)

10. Tulis kode router outlet pada app.component.html

![Capture10](https://user-images.githubusercontent.com/62325591/88678756-a1bd3600-d0a3-11ea-8835-17c91906309d.PNG)

11. Tulis kode tampilan login di login.component.html

![Capture11](https://user-images.githubusercontent.com/62325591/88678760-a255cc80-d0a3-11ea-85a3-2f9deb822d18.PNG)

12. Hasil

![Capture12 1](https://user-images.githubusercontent.com/62325591/88678767-a2ee6300-d0a3-11ea-80f0-aee03b2750f2.PNG)

![Capture12 2](https://user-images.githubusercontent.com/62325591/88678769-a2ee6300-d0a3-11ea-873a-6368c8c069de.PNG)

![Capture12 3](https://user-images.githubusercontent.com/62325591/88678773-a386f980-d0a3-11ea-9e45-94cbaa3544f1.PNG)

![Capture12 4](https://user-images.githubusercontent.com/62325591/88678775-a41f9000-d0a3-11ea-8e09-e9cb6616acb4.PNG)

