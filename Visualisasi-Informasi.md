1. Kata Pengantar

   ![image](https://user-images.githubusercontent.com/61131073/80665300-007eff00-8a24-11ea-87da-1c4c2e3fc890.png)

  Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang 
  diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi 
  sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang 
  disajikan dalam bentuk grafis.
 
   Apa yang akan dibuat?
      
   ![image](https://user-images.githubusercontent.com/61131073/79754337-52948780-82a2-11ea-9c79-87e5102750ac.png)
   ![image](https://user-images.githubusercontent.com/61131073/79754567-b28b2e00-82a2-11ea-819c-f6033fd9b3a8.png)
   ![image](https://user-images.githubusercontent.com/61131073/80662676-ce1dd380-8a1c-11ea-9dae-d4fa77965547.png)

   
   Untuk Apa Visualisasi Data?
   Manfaat dari visualisasi data diantaranya adalah:
   - Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
   - Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
   - Membantu pengguna untuk menentukan keputusan.


2. Menyiapkan Framework Pengembangan

   Framework yang digunakan pada visualisasi data ini adalah:
   - Codeigniter v3.x.x (PHP Framework)
   - Uikit v3.x.x (UI Framework)
   - Google Charts (Visualization Framework)

   Syarat Pengembangan
   - Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
   - PHP (otomatis tersedia jika menggunakan Xampp).
   - Mysql (otomatis tersedia jika menggunakan Xampp).

   Instalasi Codeigniter
   - Unduh file master Codeigniter v3.x.x
   - Extrak file CI dan letakkan folder CI pada folder htdocs Xampp. Nama folder yang kita gunakan adalah visin-gcharts.
   = Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat localhost/visin-gcharts.

   Instalasi Uikit
   - Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.
   - Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder 
     vendor/uikit/.
   - Buka file *application/config/autoload.php* dan cari baris kode $autoload['helper']=array(). Update menjadi 
     $autoload['helper']=array('url') agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti base_url().
   - Buat file *application/views/visin.php* dan isi dengan kode berikut
![image](https://user-images.githubusercontent.com/61131073/79757109-8ec9e700-82a6-11ea-8bbe-8072e2e226d0.png)
   - Buat file *application/controllers/Visin.php* dan isi dengan kode dibawah ini. Fungsi $this->load->view('visin'); akan menampilkan view ke file views/visin.php
![image](https://user-images.githubusercontent.com/61131073/79757612-46f78f80-82a7-11ea-9e7b-6e599f8ea740.png)
   - Update file application/config/routes.php. Cari baris kode yang berisi $route['default_controller'] = 'welcome'; dan ganti menjadi $route['default_controller'] = 'visin';. Ini akan membuat default controller mengarah ke Visin.php sehingga saat diakses melalui browser localhost/visin-gcharts maka akan mengarah ke halaman visin
   - Yeah! Uikit sudah berhasil dipasang di Codeigniter. Kode pada langkah 4 akan membuat spinner yang berada di tengah halaman.
![image](https://user-images.githubusercontent.com/61131073/79757868-95a52980-82a7-11ea-88f4-75cb2a5dbed6.png)

   Instalasi Google Charts
   - Lampirkan tautan librari Javascript pada elemen head. Update file *application/views/visin.php*:
![image](https://user-images.githubusercontent.com/61131073/79758449-5f1bde80-82a8-11ea-94b1-b3da245f0730.png)
   - Buat sample grafik berikut ini untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter. Update file *application/views/visin.php*
![image](https://user-images.githubusercontent.com/61131073/79758952-fe40d600-82a8-11ea-86aa-c03e93dc5fb2.png)
![image](https://user-images.githubusercontent.com/61131073/79758980-0731a780-82a9-11ea-9fa8-a41aece5ebfa.png)
   - Akses melalui localhost/visin-gcharts. Yups! Visualisasi pertama kita berhasil ditampilkan.
![image](https://user-images.githubusercontent.com/61131073/79759582-ce460280-82a9-11ea-89b8-f068c4a7e44b.png)


3. Menentukan Data Row

   - Menyiapkan Data dalam File JSON
     Studi kasus ini adalah menggunakan sumber data dari file JSON. Anda dapat memperoleh data 
     tersebut di repostori Github. Untuk menggunakan file JSON tersebut pada project 
     Codeigniter, buat folder pada proyek Codeigniter visin-gcharts/assets dan letakkan file 
     json di dalamnya.
![image](https://user-images.githubusercontent.com/61131073/79826022-8e246580-8325-11ea-9218-a2adf34c364a.png)
   - Membaca File JSON
     Update file *application/controllers/Visin.php* menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/61131073/79826163-ebb8b200-8325-11ea-92b1-94377d60a415.png)
   - Untuk sementara kode $this->load->view('visin'); dinonaktifkan terlebih dahulu untuk 
     memeriksa apakah file json sudah berhasil dibaca. Pembacaan file json tersebut menggunakan 
     fungsi file_get_contens(). Buka browser utuk memastikan file berhasil terbaca.
![image](https://user-images.githubusercontent.com/61131073/79826296-43efb400-8326-11ea-9f03-aee178208a49.png)
   - Mengkonversi data JSON menjadi Array PHP
     Setelah memahami struktur data json yang akan diolah, tahap berikutnya adalah mengkonversi 
     data json tersebut dalam format Array PHP. Update kode pada Visin.php menjadi seperti 
     berikut ini:

     ![image](https://user-images.githubusercontent.com/61131073/79826608-22db9300-8327-11ea-98fa-a02ef155dd23.png)


    Kode diatas memiliki tiga tahapan untuk dapat memperoleh data row. Tahapan tersebut adalah:
      - Memaca file json dalam bentuk string dengan variabel $dataStringJson.
      - Mengkonversi data string json menjadi Array Json menggunakan json_decode().
      - Mengakses data row yang diperlukan. Dalam kasus ini data row berada pada index 2 dan 
        variabel data.
      - Variabel $data=$dataJson[2]->data; merupakan variabel yang akan kita olah lebih lanjut.

4. Menyusun Problem Statement

   Berdasarkan data row yang sudah kita peroleh, problem statement dapat kita susun. Problem 
   statement yang mungkin diperoleh dari data row terebut diantaranya adalah:
     - Bagaimana data penjualan berdasarkan region.
     - Bagaimana data penjualan berdasdarkan sales.
     - Bagaimana data penjualan berdasarkan produk.
     - Bagaimana data penjualan berdasarkan bulan di tahun tertentu.

5. Menentukan Layout Visualisasi

   Layout visualisasi kita susun berdasarkan problem statemen yang sudah dibuat. Studi kasus ini 
   menggunakan 5 problem statement sehingga akan menghasilkan 5 grafik visualisasi. Kita perlu 
   menyusun layout dalam Codeigniter yang kita buat. Update file visin.php menjadi seperti kode 
   berikut:

   ![image](https://user-images.githubusercontent.com/61131073/79826995-1dcb1380-8328-11ea-81ed-a094899c3537.png)


   Selanjutnya layout tersebut akan diisi dengan grafik visualisasi data.

6. Data Penjualan Berdasarkan Region

   - Algoritma Konversi
     Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi 
     yang diharapkan. Ikuti algoritma berikut untuk membuatnya:
      - Buatlah variabel array C.
      - Lakukan perulangan untuk setiap data.
      - Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
      - Jika terdapat region yang sama dalam C maka jumlahkan unit.

     Algoritma diatas kita konversi dalam PHP:

     ![image](https://user-images.githubusercontent.com/61131073/79827412-27a14680-8329-11ea-8daf-a6fc1c39bd10.png)

    Perhitungan tabulasi menggunakan fungsi region($data). Buka browser maka akan muncul hasil 
    sebagai berikut:

    ![image](https://user-images.githubusercontent.com/61131073/79828219-34bf3500-832b-11ea-86f0-f8f820b8f586.png)

    Data akumulasi jumlah units berdasarkan region sudah diperoleh. Tapi format data tersebut 
    belum seperti yang diharapkan. Sekarang kita perlu untuk mengkonversi data tersebut agar 
    sesuai.Lakukan prosedur konversi sehingga fungsi region() menjadi seperti kode berikut:

   ![image](https://user-images.githubusercontent.com/61131073/79827658-d9407780-8329-11ea-8a8d-782d13bc8bdb.png)

    Perubahan kode diatas akan menghasilkan luaran sebagai berikut:

    ![image](https://user-images.githubusercontent.com/61131073/79827671-dd6c9500-8329-11ea-91b0-5d4331b37882.png)

   - Visualisasi Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan 
     Google Charts. Pertama, pastikan kode pada file controllers/Visin.php adalah seperti berikut:

   ![image](https://user-images.githubusercontent.com/61131073/79828876-a186ff00-832c-11ea-9906-931c183346b2.png)

     Jalankan browser maka akan terlihat tampilan seperti berikut:

   ![image](https://user-images.githubusercontent.com/61131073/79828885-a946a380-832c-11ea-8537-bac61692410c.png)

     Jalankan browser maka akan terlihat tampilan seperti berikut:

    ![image](https://user-images.githubusercontent.com/61131073/79828896-aea3ee00-832c-11ea-9a5d-cc7b9079fad5.png)

7. Data Penjualan Berdasarkan Sales

   Untuk membuat visualisasi penjualan berdasarkan sales, update file controllers/Visin.php sehigga 
   menjadi seperti berikut:

   ![image](https://user-images.githubusercontent.com/61131073/79868682-327ccb00-836b-11ea-9254-f574bfa66478.png)

   ![image](https://user-images.githubusercontent.com/61131073/79868697-3872ac00-836b-11ea-9955-8157918255fd.png)

   Update juga file view/visin.php menjadi seperti kode berikut:

   ![image](https://user-images.githubusercontent.com/61131073/79868997-afa84000-836b-11ea-8ba7-3ae24fbad519.png)

   Perubahan kode-kode diatas akan menghasilkan tampilan sebagai berikut:

   ![image](https://user-images.githubusercontent.com/61131073/79869005-b46cf400-836b-11ea-9083-02e32e2af990.png)

8. Data Penjualan Berdasarkan Produk

  - Update file *controllers/Visin.php*

  ![image](https://user-images.githubusercontent.com/61131073/79869573-81773000-836c-11ea-98d3-073a798b16a7.png)

  ![image](https://user-images.githubusercontent.com/61131073/79869577-85a34d80-836c-11ea-965e-fb86d2837485.png)

  - Update file *views/visin.php*

  ![image](https://user-images.githubusercontent.com/61131073/79869585-8b992e80-836c-11ea-8c8b-335edce48320.png)
  - Tampilan hasil:

   ![image](https://user-images.githubusercontent.com/61131073/79869603-8fc54c00-836c-11ea-9c76-609c977c6d7f.png)

9. Data Penjualan Berdasarkan Bulan di Tahun Tertentu

  - Struktur data yang diharapkan untuk menampilkan data penjualan berdasdarkan bulan di tahun 
    tertentu. Update file *controllers/Visin.php*:
![image](https://user-images.githubusercontent.com/61131073/79871158-eb90d480-836e-11ea-8e0e-37e65d928695.png)
![image](https://user-images.githubusercontent.com/61131073/79871168-ef245b80-836e-11ea-8c83-9b7b0a7d852d.png)
![image](https://user-images.githubusercontent.com/61131073/79871187-f3e90f80-836e-11ea-9184-8e0ca8c9927d.png)

  - Selanjutnya, update juga file *views/visin.php*:
![image](https://user-images.githubusercontent.com/61131073/79871208-f9465a00-836e-11ea-9700-6ef176438306.png)

  - Tampilan yang dihasilkan dari program diatas adalah:
![image](https://user-images.githubusercontent.com/61131073/79871222-fd727780-836e-11ea-826f-eaa987e0f8cd.png)

10. Menambahkan variabel data yang disajikan dalam bentuk grafis
    
    - Total Penjualan Pertahun
    - Stok Barang

 ![image](https://user-images.githubusercontent.com/61131073/80662676-ce1dd380-8a1c-11ea-9dae-d4fa77965547.png)

11 Variable Penjualan Pertahun
   - Pada bagian ini akan ditampilkan kode-kode yang berkaitan dengan visualisasi yang dimaksud. Untuk membuat visualisasi 
     penjualan berdasarkan sales, update file controllers/Visin.php sehigga menjadi seperti berikut:

   ![image](https://user-images.githubusercontent.com/61131073/80664887-e85ab000-8a22-11ea-9998-dbc0db030b45.png)

   ![image](https://user-images.githubusercontent.com/61131073/80664898-f0b2eb00-8a22-11ea-9a37-4b80a6e75388.png)

   - Update juga file view/visin.php menjadi seperti kode berikut:

   ![image](https://user-images.githubusercontent.com/61131073/80664909-f8728f80-8a22-11ea-8cef-bf972e7d5e8a.png)

   ![image](https://user-images.githubusercontent.com/61131073/80664926-ff010700-8a22-11ea-84c7-e45fdd9afa44.png)

   - Perubahan kode-kode diatas akan menghasilkan tampilan sebagai berikut:

   ![image](https://user-images.githubusercontent.com/61131073/80664938-06c0ab80-8a23-11ea-83f0-642052c99e8a.png)

12. Variable Stok Barang Pertahun
   - Pada bagian ini akan ditampilkan kode-kode yang berkaitan dengan visualisasi yang dimaksud. Untuk membuat visualisasi 
     penjualan berdasarkan sales, update file controllers/Visin.php sehigga menjadi seperti berikut:

   ![image](https://user-images.githubusercontent.com/61131073/80665122-88b0d480-8a23-11ea-9d53-f1a700e6150b.png)

   ![image](https://user-images.githubusercontent.com/61131073/80665127-8ea6b580-8a23-11ea-879b-f90249b8e1e0.png)

   - Update juga file view/visin.php menjadi seperti kode berikut:

   ![image](https://user-images.githubusercontent.com/61131073/80665136-95cdc380-8a23-11ea-9d66-2cc938c2cb28.png)

   ![image](https://user-images.githubusercontent.com/61131073/80665142-9c5c3b00-8a23-11ea-9f60-54ea6d20f377.png)

   - Perubahan kode-kode diatas akan menghasilkan tampilan sebagai berikut:

   ![image](https://user-images.githubusercontent.com/61131073/80665157-a120ef00-8a23-11ea-989b-1096d2784ff6.png)
