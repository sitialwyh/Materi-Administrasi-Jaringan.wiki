## Konsep Remote Connection

Remote Desktop adalah salah satu aplikasi remote akses yang dapat memonitor kegiatan orang lain atau memonitor sebuah kinerja server dari jarak jauh.

## Contoh - Contoh Remote Connection

**Dari segi kerja Remote Connection**

1. Mengendalikan komputer lain dari lokasi yang remote, misalnya untuk mengakses softwaredi komputer yang ada di divisi atau bagian lain di perusahaan oleh pengguna technicalsupport perusahaan diruang kerjanya.
2. Mematikan komputer dari jarak jauh
3. Merestart komputer dari jarak jauh.
4. Mengawasi penggunaan komputer lain.
5. Mengawasi penggunaan program berjalan atau internet.

**Dari Aplikasi untuk Remote Connection**

1. Windows Remote Dekstop
2. Team Viewer
3. Unified Remote Dekstop

## Installasi dan Konfigurasi Telnet

**sudo apt-get -y install telnetd**

Apabila installasi selesai, maka sudah bisa meremote server dari client. Untuk meremote server pada sistem operasi linux yang digunakan client bisa menggunakan terminal. Apabila client menggunakan Windows bisa menggunakan aplikasi Putty.

_Merubah Default Port Telnet_

**nano /etc/services**

Perintah diatas digunakan untuk mengedetik file /etc/services, pada file ini akan merubah port telnet dari 23 menjadi 26. Cari bagian yang ditunjukan dengan teks warna hijau, untuk mempercepat pencarian maka gunakan tombol kombinasi dengan menekan **ctrl+w** kemudian ketikkan kata kunci pencarian dengan telnet. Selanjutnya rubah angka 23 menjadi 26. Simpan perubahan dengan menekan tombol kombinasi yaitu **ctrl+x** kemudian **yes**, dan restart komputer dengan perintah **rebort**.

## Testing Telnet

     sudo /etc/init.d/xinetd status
     telnet serverip
     telnet 29/tcp
     sudo /etc/init.d/xinetd restart

## Konsep FTP Server

Mendefinisikan perintah yang berpartisipasi dalam sebuah perpindahan file dari kedua kanal komunikasi yang terbentuk serta komponen-komponen FTP yang mengatur kedua kanal dan definisi terminologi yang digunakan untuk komponen-komponen tersebut.

## Installasi dan Konfigurasi FTP Server

Masuklah sebagai root dengan perintah **sudo su**, lalu install aplikasi vsftpd dengan perintah **apt-get install vsftpd**.

Install aplikasi NFS dengan perintah **apt-get install nfs-kernel-server**.

_Mengubah alamat IP_

**nano /etc/network/interface**
Lalu masukan IP yang akan digunakan untuk proxy server.

_Restart Network_
Langkah selanjutnya merestart jaringan agar IP pada Ubuntu berubah, ketikan perintah 

**/etc/init.d/networking restart** 

pada terminal untuk merestart jaringan. 

_Konfigurasi file vsftpd_

Masuklah pada direktori squid lalu buka file konfigurasi squid dengan mengetikan perintah nano **/etc/vsftpd.conf**.

Lalu cari baris **allow anonymous FTP** dengan **ctrl+w**, disable anonymous agar anonymous user tidak bisa masuk dan pastikan tidak ada tanda pagar di depan **anonymous_enable=NO**. 

_Start Service FTP_

**/etc/init.d/vsftpd start**

Untuk menjalankan vsftpd, lalu masuk pada direktori dengan mengetikkan

**/srv/ftp** dan buah file bernama **ftp1.txt** isi file sesuai dengan kebutuhan.

_Membuat layanan Authenticated FTP_

Langkah selanjutnya membuat layanan authenticated FTP untuk memberikan hak akses pada user yang diizinkan. Lalu isi data untuk user yang diberi hak akses. 

Setelah itu restart service vsftpd dengan perintah berikut

**/etc/init.id/vsftpd restart**.

