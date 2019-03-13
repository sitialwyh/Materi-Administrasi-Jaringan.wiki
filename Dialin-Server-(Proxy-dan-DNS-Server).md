## Prinsip Kerja DNS Server
Prinsip kerja dari DNS Server adalah dengan menerjemahkan sebuah nama jaringan komputer ke dalam bentuk IP Address, bisa juga dengan memetakan nama dari jaringan komputer tadi ke dalam alamat IP. Adapun DNS Server dan Client DNS sendiri dinamakan sebagai name servers. Client atau revolver mengirimkan sebuah permintaan menuju name servers berbent queries. Name Server sendiri nantinya memproses melalui cara pengecekan menuju local database DNS. Kemudian jika yang dicari ternyata tak ada dalam local database, sehingga name servers tadilah yang nantinya menghubungi jaringan name servers yang lainnya. Bisa juga DNS yang bertugas mengirimkan sebuah message failure apabila permintaan pada client tak ditemukan. Biasanya proses yang terjadi di atas dinamakan Forward Lookup Query, di mana permintaan client akan di proses melalui pemetaan host ke dalam IP Address.

## Installasi dan Konfigurasi DNS Server Pada Ubuntu Server 16.04

_Konfigurasi IP Address_

**nano /etc/network/interfaces**

Isikan konfigurasi IP Address seperti dibawah ini 

**#The primary network interface**

**auto enp0s3**

**iface enp0s3 inet static** <- Alamat IP Server

      `address 192.168.5.5`

      `netmask 255.255.255.0`

      `network 192.168.5.0`

      `dns-nameservers 192.168.5.5`

      `dns-search bem.poltektedc.org`

**auto enp0s8**

**iface enp0s8 inet dhcp** <- Alamat Ip ISP Untuk Koneksi ke Internet

_Install DNS Server_

**apt-get install bind9**

_Masuk ke Directori Bind9_

**cd/etc/nind**

_Konfigurasi File_

**nano named.conf.local**

Isilah konfigurasi IP Address seperti dibawah ini

      zone "bem.poltektedc.org" {

      type master;

      file "/etc/bind/db.1";

      };

Sesudah itu save konfigurasinya dengan **ctrl+x** kemudian ketik **y** dan **enter**.

_Copykan file db.local ke db.1 dan db.127 ke db.2_

**cp db.local db.1**

**cp db.127 db.2**

_Lalu konfigurasi File db.1_

**nano db.1**<br>

Lalu sesuaikan konfigurasi seperti dibawah ini

      ;

      ; BIND data file for local loopback interface

      ;

      $TTL 604800

      @ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (

           2         ; Serial

      604800         ; Refresh

       86400         ; Retry

     2419200         ; Expire

      604800 )       ; Negative Cache TTL

      ;

      @ IN NS bem.poltektedc.org.

      IN A 192.168.5.5

      IN A 192.168.5.5

      www IN A 192.168.5.5

Sesudah itu save konfigurasinya dengan **ctrl+x** kemudian ketik **y** dan **enter**.

_Lalu Konfigurasi Hosts Server_
Sesuaikan konfigurasinya seperti dibawah ini

     127.0.0.1 localhost
     192.168.5.5 bem.poltektedc.org
     # The following lines are desirable for IPv6 capable hosts
     ::1 localhost ip6-localhost ip6-loopback
     ff02::1 ip6-allnodes
     ff02::2 ip6-allrouters

Sesudah itu save konfigurasinya dengan **ctrl+x** kemudian ketik **y** dan **enter**.

_Restart Service Bind9 dan Network Interfaces_
**/etc/init.d/bind9 restart**
**/etc/init.d/networking restart**

## Testing DNS Server
Lalu mencoba DNS Server yang telah dibuah dengan perintah nslookup

**nslookup bem.poltektedc.org**

Jika berhasil maka hasilnya akan seperti dibawah ini


     Server: 192.168.5.5

     Address: 192.168.5.5#53

     Name: bem.poltektedc.org

     Address: 192.168.5.5

Kita mencoba **nslookup** lagi dengan menggunakan IP Address

**nslookup 192.168.5.5**

Jika berhasil makan hasilnya akan sama seperti dibawah


    Server: 192.168.5.5

    Address: 192.168.5.5#53

    5.5.168.192.in-addr.arpa name = bem.poltektedc.org.