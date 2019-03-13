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

     Cara menginstall Telnet

     **apt-get -y install telnetd**

     Cara Remote Menggunakan Telnet

     Dengan menggunakan aplikasi Puty Client dapat me remote server berbasis CLI, hanya dengan memasukan IP Server dan Port Telnetnya diaplikasi Puty dan Server pun dapat diremote oleh Client

     Contoh Masukan IP Server 192.168.5.5 Port 23 diaplikasi Puty -> untuk telnet Port yang dipake 23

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

## Instalasi Tools
a. Ubuntu Server 16.04 <br>
b. Intallasi Ubuntu Server 16.04 

Langkah pertama adalah memasukan DVD installer Ubuntu Server 16.04 kedalam komputer. Ubah setting bios anda supaya prioritas device boot memilih DVD lebih dulu dibandingkan harddisk. Apabila anda menggunakan VM, anda bisa menggunakan file iso yang sudah anda unduh tanpa harus menuliskan terlebih dahulu ke DVD.Beberapa sistem virtualisasi memiliki opsi tambahan untuk mengaktifkan file ISO yang sudah anda pilih agar dimount oleh VM.

1. Pilihan Installasi
2. Pilih Bahasa Untuk Intallasi Langkah berikutnya adalah pemilihan bahasa untuk instalasi. Kita akan menggunakan Bahasa Inggris untuk tutorial ini.
3. Pilihan Lokasi Menu selanjutnya adalah pemilihan lokasi. Karena Indonesia tidak ada di daftar utama saya akan memilih Other - Asia - Indonesia.
4. Locale Pilihan berikutnya adalah Locale. Saya akan menggunakan locale English (US).
5. Konfigurasi Keyboard Menu berikutnya meminta kita untuk mengkonfigurasi keyboard. Kita meminta installer Ubuntu untuk tidak mendeteksi Keyboard yang kita gunakan dengan memilih No. Asal keyboard kita pilih English (US).Layout keyboard kita pilih English (US).
6. Deteksi Hardware Installer ubuntu melakukan deteksi hardware.
7. Konfigurasi Hostname Sekarang kita akan mengkonfigurasi hostname untuk server Ubuntu kita. Anda bisa memasukkan nama yang akan anda gunakan untuk server ini.
8. Memasukkan Informasi User Sekarang kita akan memasukkan informasi user pertama di server Ubuntu kita. User pertama ini adalah akan memiliki akses setara root lewat sudo. User ini bisa melakukan command apapun lewat sudo.
9. Nama Lengkap Pengguna
10. Usernmae
11. Password Masukkan username yang akan anda gunakan. Anda bisa menggunakan username admin / administrator atau user lain.
12. Konfigurasi Password
13. Enkripsi Direktori Home
14. Konfigurasi Timezone
15. Partisi Untuk partisi disk kita akan menggunakan seluruh disk yang dibantu oleh installer (guided) dan menggunakan LVM. Pilih Guided – Use entire disk and set up LVM -Pilih disk yang akan dipartisi-Yes-Masukkan space disk yang ingin anda gunakan untuk instalasi ini, saya menggunakan seluruh disk. Anda bisa memilih untuk menggunakan ukuran lebih kecil dari ukuran total disk anda jika dibutuhkan- Yes.
16. Konfigurasi Proxy
17. Long Instalasi
18. Konfigurasi Update
19. Memilih Software Yang Akan Di Install Anda bisa memilih berbagai macam group paket server untuk di install di server ini. Di tutorial ini kita hanya akan melakukan instalasi standard system utilities dan OpenSSH Server.
20. Instalasi Boot Loader
21. Instalasi Selesai Instalasi selesai, keluarkan DVD installer Ubuntu Server atau unmount ISO dari VM Ubuntu Server anda. Pilih continue. Installer akan melakukan kegiatan bersih-bersih file installer sebelum reboot.
22. Menu Boot Loader Komputer akan boot dari harddisk setelah DVD / iso kita unmount. Anda bisa membiarkan menu boot loader untuk memilih opsi default.
23. Login Prompt Ubuntu Server 16.04

Updating Installasi dan Pemeriksaan Service
<br>
Untuk update package gunakan perintah dibawah ini : 
<br>
**apt-get update**