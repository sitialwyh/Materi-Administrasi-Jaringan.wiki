Hello, My name is Siti Alawiyah
NIM D11161063

**Pengertian Administrasi Jaringan**

Administrasi Jaringan bertugas mengatur sebuah jaringan komputer baik dalam skala kecil maupun skala besar. Hal ini terjadi dalam perusahaan besar terdapat data-data perusahaan yang sangat penting, oleh karena itu diperlukan Administrasi Jaringan untuk mengamankan semua data-data tersebut.

Administrasi jaringan dikerjakan oleh seorang administrator, tugas dari administrator jaringan adalah sebagai berikut 
* Menginstall dan Mengkonfigurasi Server
* Menginstall dan Mengkonfigurasi Application Software
* Membuat dan Mengolah User
* Mengkonfigurasi Keamanan Sistem
* Menggunakan Tool untuk Memonitor Keamanan Jaringan

Tools yang digunakan dalam Administrasi Jaringan yaitu : 

1. Telnet
      Suatu protokol client-server yang bisa memberikan akses remote (jarak jauh) untuk login komputer tertentu dalam sebuah jaringan. Telnet bisa diartikan sebagai virtual atau emulasi terminal yang memakai protokol tersebut untuk tujuan yang sama yaitu mengakses komputer tujuan secara remote.

     **[admin@router]>system telnet ?**

    Perintah diatas untuk melihat sekilas parameter yang ada. Misalnya mesin remote dengan ip address 192.168.0.21 dan port 23. Maka

     **[admin@router] > system telnet 192.168.0.21**

     Penggunaan telnet sebaiknya dibatasi untuk kondisi tertentu dengan alasan keamanan, seperti kita ketahui, packet data yang dikirim melalui telnet belum di enskripsi. Agar lebih amannya kita pergunakan SSH.

2. SSH 

   Merupakan suatu protokol jaringan untuk melakukan remote shell pada sebuah jaringan, yang membedakan SSH dengan Software Remote Login lain adalag SSH memiliki kemampuan enkripsi dan deksripsi pada end to end device yang membuat SSH itu lebih aman dibandingan dengan remote login lain.

   **admin@router] > system ssh 192.168.0.21**

   Parameter SSH diatas, sedikit perbedaan dengan telnet. Jika lihat helpnya memiliki parameter tambahan yaitu user.

   **[admin@router] > system ssh ?**    

   The SSH feature can be used with various SSH Telnet clients to securely connect  to and administrate the router

   user -- User name
   port -- Port number

   **[admin@router] >**

   Misalkan kita akan melakukan remote pada suatu mesin dengan sistem operasinya Linux, yang memiliki Account, username Root dan Password 123456 pada Address 66.213.7.30. Maka perintahnya,

   **[admin@router] > system ssh 66.213.7.30 user=root
   root@66.213.7.30's password:**

3. File Transfer Protocol (FTP) adalah suatu protokol yang berfungsi untuk tukar-menukar file dalam suatu network yang menggunakan TCP koneksi bukan UDP. Dua hal yang penting dalam FTP adalah FTP Server dan FTP Client. FTP server adalah suatu server yang menjalankan software yang berfungsi untuk memberikan layanan tukar menukar file dimana server tersebut selalu siap memberikan layanan FTP apabila mendapat permintaan (request) dari FTP client.

4. DNS (Domain Name Server) adalah server yang digunakan untuk mengetahui IP Address suatu host lewat host name-nya. Dalam dunia internet, komputer berkomunikasi satu sama lain dengan mengenali IP Address-nya.

5. Proxy server (peladen proxy) adalah sebuah komputer server atau program komputer yang dapat bertindak sebagai komputer lainnya untuk melakukan request terhadap content dari Internet atau intranet. 

6. Database Server adalah sebuah program komputer yang menyediakan layanan pengelolaan basis data dan melayani komputer atau program aplikasi basis data yang menggunakan model klien/server.

7. DHCP adalah protokol client-server yang digunakan untuk memberikan alamat IP kepada komputer client/ perangkat jaringan secara otomatis.