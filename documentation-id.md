# Legacy Hardware Repurpose & System Recovery Docs
## Bahasa / Language
1. [Bahasa Indonesia](./documentation-id.md)
2. [English](./documentation-en.md)


## Daftar isi
1. [TL;DR (Too Long Didn't Read)](#tldr-too-long-didnt-read)
2. [Case](#case)
3. [Log dokumentasi](#log-dokumentasi)
4. [Daftar masalah dan solusi](#daftar-masalah-dan-solusi)
5. [Hasil](#hasil)
6. [Pelajaran](#pelajaran)


### TL;DR (Too Long Didn't Read)
[Kembali ke daftar isi](#daftar-isi)\
Saya memiliki PC lama berumur 13 tahun dengan OS Windows XP, sudah lama tidak dipakai lalu saya mencoba agar setidaknya PC lama tersebut bisa digunakan untuk kegiatan biasa seperti browsing,  tanpa memiliki resiko tinggi terkena virus dengan install linux. 

Spesifikasi krusial hardware sebagai berikut
```
1. Intel G2010
2. Ram 2GB DDR3
3. HDD 500GB
```

Namun pada saat install linux saya mendapati dan menyelesaikan permasalahan 
1. Virus Windows XP
2. Di beberapa linux tidak dapat dimatikan via GUI, jika dimatikan menggunakan tombol power off akan membuat settingan terminal yang saya jalankan sebelum dimatikan akan direset.
3. Saat boot mendapati error pada terminal
4. Mencari tahu akar dari permasalahan yang terjadi

Lebih lanjut dapat dilihat pada [Daftar masalah dan penyelesaiannya](#daftar-masalah-dan-penyelesaiannya)

Pada akhirnya kedua masalah tersebut dapat terselesaikan dengan troubleshooting dan trial error solusi, Upgrade dari HDD ke SSD, lalu diagnosis permasalahan dengan benar.

Dari: 
![Pemberitahuan Virus](./img/OldPC03.jpeg)
Gambar: Virus di Win XP

![Masalah tidak bisa mati dengan baik](./img/OldPC09.jpg)
Gambar: PC tidak dapat mati dengan baik

![Masalah terminal (initramfs) Linux Mint](./img/OldPC10.jpg)
Gambar: Masalah terminal initramfs

![Masalah superuser pada Linux Lite](./img/OldPC12.jpg)
Gambar: Masalah booting terminal superuser

![Hasil dari mencoba 10GB Ram DDR3](./img/OldPC26.jpg)
Gambar: Hasil mencoba 10GB ram DDR3

Menjadi : 
![Test HDD menggunakan badblocks](./img/OldPC27.jpg)
Gambar: Hasil akhir


### Case
[Kembali ke daftar isi](#daftar-isi)\
Saya memiliki PC lama berumur 13 tahun dengan OS Windows XP, sudah lama tidak dipakai lalu saya mencoba agar setidaknya PC lama tersebut bisa digunakan untuk kegiatan biasa seperti browsing tanpa memiliki resiko tinggi terkena virus dengan install linux. 

Spesifikasi krusial hardware sebagai berikut
```
1. Intel G2010
2. Ram 2GB DDR3
3. HDD 500GB
```

Objektif : 
1. Install linux di PC dengan baik 
2. Setelah install linux, pastikan PC berjalan dengan baik dan bisa digunakan.

### Log Dokumentasi
[Kembali ke daftar isi](#daftar-isi)\
Sebelum saya melakukan apapun saya langsung backup data yang ada pada PC. Berikut spesifikasi PC dari Win XP, saya bahkan baru pertama kali mendengar nama CPU tersebut (karena CPU intel biasanya dimulai dari I contoh: I3,I5). 
![Win XP](./img/OldPC01.jpeg)
Gambar: Spesifikasi PC di Win XP

Namun sebelum itu karena PC tidak memiliki cara akses ke wifi wireless, saya ingin coba test dongle wifi terlebih dahulu apakah bisa digunakan atau tidak.

![Test Wi-Fi di Win XP](./img/OldPC02.jpeg)
Gambar: Test Wi-Fi di Win XP

Lalu karena saya penasaran apakah benar benar bisa digunakan atau tidak untuk memastikan dongle bisa digunakan atau tidak, dan saya gunakan untuk browsing sebentar. 
Setelah browsing saya mendapati dongle wifi aman, dan dapat digunakan. Lalu setelah itu saya mencoba menonton youtube dan mendapati video dari Eric Parker mengenai apa yang akan terjadi ketika Win XP terhubung ke internet: https://www.youtube.com/watch?v=6uSVVCmOH5w

Walaupun di video firewall dimatikan dan sebagainya, saya merasa bahwa lebih baik berjaga jaga daripada menyesal. Lalu saya berpikir "Anggap saja ini sudah terkena virus dan sebaiknya cepat cepat clean install ke linux". Lalu saya mencoba scan antivirus, walaupun menggunakan SMADAV 2014 bawaan Win XP, namun coba saja, dan benar saya mendapati 2 virus

Pemberitahuan Virus Dari Smadav 2014
![Pemberitahuan Virus](./img/OldPC03.jpeg)
Gambar: Pemberitahuan Virus di Win XP

![Virus 1](./img/OldPC04.jpeg)
Gambar: Virus 1

![Virus 2](./img/OldPC05.jpeg)
Gambar: Virus 2

Saya tidak tahu itu virus apa dan mengakibatkan apa, namun pada saat itu yang saya pikirkan adalah segera clean install ke linux. Saya juga sudah research dan mendapati bahwa linux mint XFCE, atau Linux Lite layak dicoba untuk PC lawas. Lalu saya coba liveboot dan saya coba untuk test apakah bisa atau tidak

![Linux Mint LiveBoot](./img/OldPC06.jpeg)
Gambar : Linux Mint XFCE LiveBoot


![Linux Lite LiveBoot](./img/OldPC07.jpeg)
Gambar : Linux Lite LiveBoot

Karena pada Linux Lite saya merasa bahwa agak lag, maka saya memutuskan menggunakan Linux Mint XFCE. 

![Selesai Install Linux Mint XFCE](./img/OldPC08.jpg)
Gambar: Selesai Install Linux Mint XFCE

Setelah saya coba install Linux Mint XFCE saya lumayan tenang dahulu, karena
1. Data sudah dibackup dengan baik
2. Menyelesaikan masalah dari Win XP yang rentan dan sudah mendapati Virus tanpa kehilangan data
3. Berhasil menginstall Linux Mint XFCE di HDD dengan baik

Lalu saya coba untuk menggunakan Linux Mint XFCE untuk pertama kali. Saya juga test beberapa hal
1. Apakah setelah install jaringan wifi dapat bekerja dengan baik => Untuk wifi bisa bekerja dengan baik
2. Apakah Linux Mint XFCE dapat download dan menjalankan aplikasi dengan baik => Untuk download dan menjalankan aplikasi dapat berjalan dengan baik
3. Apakah lag atau tidak => Untuk lag ya, agak lag namun tidak separah saat menggunakan Linux Lite

Lalu setelah test saya mencoba shutdown PC karena saya sudah puas dan tenang karena masalah Virus sudah terselesaikan. 

Namun ketika saya shutdown PC Via GUI 
![Masalah tidak bisa mati dengan baik](./img/OldPC09.jpg)
Gambar: Masalah linux mint shutdown PC via GUI tidak bisa mati dengan baik

Oke, gambar apa ini, akan saya jelaskan. Jadi saat PC dimatikan, layar monitor akan berubah menjadi seperti itu. Pada kondisi tersebut saya mencoba untuk menunggu selama 5-10 menit, namun layar seperti itu dan PC masih menyala. Saya berpikir "Yasudah saya paksa menggunakan tombol power off saja". Masalah ini saya tidak tahu penyebabnya apa, apakah Linux Mint tidak kompatibel dengan Processor saya, atau Ram terlalu rendah (Seharusnya ini tidak mungkin) atau apa saya tidak tahu. 

Setelah saya mematikan dengan paksa PC dengan tombol power off, saya menghidupkan kembali, dan mencoba troubleshooting dan googling mengapa PC saya tidak dapat mati dengan normal saya tidak mendapatkan jawabannya yang pasti. Namun saya mencoba trial error terminal dengan menambahkan command

```
force shutdown
acpi=off
pci=noacpi
```

namun hasilnya sama saja. layar tetap seperti itu, dan PC tidak mau mati dengan normal. Lalu saya shutdown, dan ketika saya mencoba menghidupkan PC lagi saya mendapati bahwa\
`Setting terminal yang saya lakukan seperti force shutdown acpi=off dan pci=noacpi tidak tersimpan dengan baik ketika dimatikan dengan paksa melalui tombol power`\
Lalu saya coba hal yang sama lagi, lalu matikan dan masih tetap tidak bisa mati dengan baik, dan ketika saya mencoba menghidupkan PCnya lagi saya mendapati error terminal seperti ini 
#### Catatan initramfs linux mint
![Masalah terminal (initramfs) Linux Mint](./img/OldPC10.jpg)
Gambar: Masalah terminal (initramfs) pada Linux Mint ketika PC dihidupkan

Karena dulu saya masih pemula, saya tidak tahu ini sebenarnya apa yang bermasalah, saya mencoba troubleshoot dan trial error mencoba menggunakan command yang "kurang lebih masuk akal" seperti 

```
continue
exit
```

Saya mendapati tidak bisa kembali ke Linux Mint Desktop sama sekali. Pada point ini saya masih berpikir positif dan merasa bahwa permasalahannya sederhana `"Linux Mint XFCE Tidak cocok dengan Hardware saya"`. Lalu saya berpikir "Coba ke linux lite, walaupun lag, kalau bisa tanpa gangguan lebih baik". Lalu saya coba LiveBoot Linux Lite dan Install Linux lite

![Install Linux Lite](./img/OldPC11.jpeg)
Gambar: Install Linux Lite

Pada saat install Linux Lite, sama saja tidak dapat dimatikan dengan GUI, dan ketika saya hidupkan lagi saya mendapati masalah ini 

![Masalah superuser pada Linux Lite](./img/OldPC12.jpg)
Gambar: Masalah superuser pada Linux Lite ketika PC dihidupkan

Penjelasan singkat dari gambar diatas adalah, saya mematikan PC saya, tidak bisa dimatikan dengan baik, lalu saya paksa menggunakan tombol shutdown, lalu ketika saya mencoba untuk menghidupkan PC saya kembali saya tidak masuk ke DE (desktop environment) namun saya malah masuk ke terminal seperti itu. Saya di point ini saya tidak tahu apapun mengenai ini, dan saya tidak memiliki kenalan yang paham linux sampai sejauh ini. saya coba 

```
unmount /dev/sda5
```

`catatan : saya dulu mencoba itu tanpa mengetahuinya, untung saja tidak bisa dijalankan, kalau bisa itu akan mencabut paksa hubungan HDD dengan PC kalau tidak salah. Dan akan membuat masalah lebih rumit`

Saya berpikir "Data di HDD sudah dibackup dan aman, kalau memang tidak bisa atau apa setidaknya data sudah aman dahulu" lalu saya paksa matikan PC karena saya tidak tahu bagaimana. Lalu saya hidupkan lagi dan mendapati error initramfs

#### Catatan masalah initramfs Linux Lite
![Masalah terminal (initramfs) Linux Lite](./img/OldPC13.jpg)
Gambar: Masalah terminal (initramfs) Linux Lite ketika PC dihidupkan

Pada saat itu saya tidak sadar bahwa errornya sama dengan Linux Mint. Karena saya masih berpikir bahwa `Distro ini tidak cocok dengan hardware saya` maka saya masih research dan mencari distro linux yang pas.

Berikut adalah daftar distro linux yang saya coba dan mendapati error yang kurang lebih sama, antara tidak bisa dimatikan atau masalah terminal ketika diboot, atau masalah initramfs ketika di boot.
```
1. AntiX => Tidak bisa dimatikan dengan baik
2. MX1 => Hanya LiveBoot dan melihat peforma htop
3. Bodhi Linux => Tidak bisa dimatikan dengan baik
4. Lubuntu => Tidak bisa masuk ke Dekstop Environment stuck di Grub
5. VoidPup => Gagal install
```

Lalu saya menemukan Fossapup, di FossaPup saya mendapati bahwa bisa boot, dan bisa dimatikan dengan baik, namun memang untuk tampilannya sederhana. 
![Tampilan Installasi FossaPup](./img/OldPC22.jpeg)
Gambar: Tampilan Installasi FossaPup

Namun setelah saya coba coba matikan dan hidupkan untuk kedua kalinya saya mendapati bahwa memang sama tetap error saja namun ini error grub. 
![Error Grub FossaPup](./img/OldPC23.jpeg)
Gambar: Error Grub FossaPup

Setelah itu saya merasa sudah mencoba semuanya, saya berpikir, coba upgrade SSD bagaimana ya ? Saya berpikir tentang hal ini agak lama karena harga SSD baru tinggi. Lalu saya memutuskan untuk membeli SSD SATA dan upgrade dari HDD ke SSD. Dan saya juga membeli Ram 8gb DDR3 namun ini dibahas nanti

![Upgrade HDD ke SSD](./img/OldPC24.jpg)
Gambar: Upgrade HDD ke SSD

Setelah saya upgrade saya coba Zorin OS, Distro linux yang belum saya coba. Saya sebenarnya bisa ke FossaPup yang sudah pasti hidup mati sudah ada bukti, namun saya ingin mencoba ini yang terakhir dahulu.

![LiveBoot Zorin OS](./img/OldPC25.jpg)
Gambar: LiveBoot Zorin OS

Pada Zorin OS saya mendapati bahwa, PC bisa mati, namun anehnya saat mati PC itu kembali hidup. Kurang lebih deskripsinya :\
`Menekan tombol shutdown, namun yang terjadi restart`
Lalu saya berpikir "Mungkin ini ada potensi penyelesaian masalah", Saya coba troubleshoot, googling dan mencoba 

```
force shutdown
acpi=off
pci=noacpi
```

tetap tidak bisa dan tetap restart saat coba dishutdown, namun saya mendapatkan informasi dan sedikit yakin bahwa Zorin mungkin memiliki potensi penyelesaian masalah. Dan karena Zorin juga agak lag dengan CPU dan Ram 2GB DDR3 saya, namun saya masih yakin Zorin dapat menyelesaikan masalah ini. Saya coba install Zorin OS Lite, awalnya tidak bisa, namun setelah troubleshooting dan googling sederhana PC dapat hidup, dan mati dengan normal. 

Setelah PC normal saya mencoba eksperimen Ram 10GB, dengan konteks 2GB bawaan lama dari PC, dan 8GB dari baru saja upgrade, dan hasilnya seperti ini 
![Hasil dari mencoba 10GB Ram DDR3](./img/OldPC26.jpg)
Gambar: Hasil dari mencoba 10GB Ram DDR3

Lalu saya, sudahlah 8GB saja cukup, tidak usah terlalu serakah.
Setelah itu saya mencoba mencari tahu / mendiagnosis apa yang salah dari masalah sebelumnya. lalu saya mencoba melihat foto dari error yang saya hasilkan ketika install linux sebelumnya pada bagian 

1. [initramfs Linux Mint](#catatan-initramfs-linux-mint)
2. [initramfs Linux Lite](#catatan-masalah-initramfs-linux-lite)

Saya mendapati informasi menarik dari situ yaitu. 
```
1. /dev/sda3 contains a file system with errors, check forced.
2. Error reading block 64488542 (input/output error) while getting inode for scan
3. /dev/sda3 contains a file system with errors, check forced.
4. ...I/O error, dev, sda, sector 46621032...
```

Dan saya sadar pada saat perjalanan saya menuju ke penyelesaian masalah ini, saya sering mendapati bahwa /dev/sda itu kurang lebih merujuk pada storage / penyimpanan. Lalu saya coba test cek penyimpanan HDD saya yang saya pakai untuk trial error install linux. 

![Test HDD menggunakan badblocks](./img/OldPC27.jpg)
Gambar: Test HDD menggunakan badblocks

Setelah saya coba test penyimpanan HDD saya mendapati bahwa benar bahwa HDD bermasalah, dan memiliki bad sectors atau badblocks. Lalu saya coba untuk ignore bad sectors tersebut

![Mengabaikan Bad Sector HDD](./img/OldPC28.jpeg)
Gambar: Mengabaikan Bad Sector HDD

Dari sini saya berpikir berarti jika saya benar, error yang saya baca di initramfs Linux Mint dan initramfs Linux Lite itu sebenarnya linux ingin memberitahu bahwa filesystem linux yang ditaruh di HDD ada yang rusak. Filesystemnya seharusnya penting untuk menjalankan OS, dan tidak ada yang salah dari filesystem itu sendiri, namun karena ada filesystem berada pada badsector yang dimana tidak bisa diakses / menyebabkan error ketika diakses menyebabkan semua hal ini.

Karena 2-3 bulan setelah install dengan menggunakan SSD untuk OS, saya tidak mendapati permasalahan yang sama lagi. Maka aman untuk dikatakan bahwa ini semua permasalahannya memang dari awal HDD sudah rusak, dan dipaksa install OS dimana OS itu sekarang standarnya menggunakan SSD, dan karena dipaksa itu HDD semakin rusak dan menyebabkan masalah ini.

Saya juga berpikir daripada saya memaksa HDD lama untuk menyimpan data penting, lebih baik tidak usah digunakan saja karena bisa berpotensi kehilangan data.


### Daftar masalah dan solusi
[Kembali ke daftar isi](#daftar-isi)
1. Virus pada Windows XP 
```
Backup data sebelum mengoperasikan PC, lalu clean install ke Linux
```
2. Linux tidak bisa dimatikan dengan baik via GUI, dan jika dipaksa menggunakan Power Button di PC akan reset setting terminal
```
1. Troubleshooting
2. Riset kemungkinan permasalahan
3. Diagnosa permasalahan dengan mempertimbangkan informasi yang sudah didapatkan pada percobaan sebelumnya
4. Riset solusi
5. Trial error solusi dan catat informasi apa yang didapatkan
6. Jika belum bisa pastikan apakah diagnosa benar atau salah
7. Ulangi lagi dari troubleshooting sampai masalah selesai.
Jika tetap tidak bisa mencari Linux Distro yang lebih ringan / bisa menyelesaikan ini "out of the box"

Dan pada akhirnya solusinya ditemukan yaitu mengganti dari HDD ke SSD dan menggunakan Zorin OS Lite dengan sedikit tweak.
```
3. Masalah saat menghidupkan PC selalu ke terminal dan tidak bisa masuk ke Desktop Environment
```
Masalah ini saya selesaikan dengan mencari OS yang tepat lalu karena semuanya sama saja saya mencoba mengganti SSD. Dan memang masalah tersebut dikarenakan HDD sudah rusak dan dipaksa untuk menjalankan OS di HDD padahal standar sekarang menggunakan SSD untuk menjalankan OS.
```
4. Mencari akar permasalahan apa yang menyebabkan masalah ini terjadi. 
```
Saya menyelesaikan masalah ini dengan cara mencari OS yang cocok, lalu setelah itu saya coba mencari tahu apa yang menyebabkan masalah ini dengan troubleshooting dari error yang ada. Dan mendapati bahwa HDD rusak.
```

5. Diagnosa kurang tepat, yang benar adalah HDD bermasalah dan solusi yang diberikan pertama itu salah (mencoba install linux yang benar)

```
Penjelasan : saya awalnya diagnosa bahwa ada distro linux yang tidak cocok dengan kondisi PC saya, walaupun itu pada akhirnya benar. namun saya mendapati ada permasalahan yang lebih mendasar daripada itu yaitu rusaknya HDD sebelum operasi dimulai.

Saya salah diagnosa namun saya kembali troubleshooting, riset kemungkinan permasalahan, riset solusi, lalu trial error solusi lagi sampai dapat diselesaikan masalahnya.

Walaupun diagnosa salah, sebenarnya tidak apa setidaknya dari diagnosa tersebut mendekatkan diri pada mengetahui permasalahan intinya itu apa. 
```

### Hasil
[Kembali ke daftar isi](#daftar-isi)
1. Menyelesaikan permasalahan awal dimana ingin pindah ke linux agar dapat memanfaatkan hardware lama
2. Menyelesaikan permasalahan virus windows xp dengan clean install ke linux
3. Menyelesaikan masalah install terminal initramfs, serta mengetahui mendapatkan Linux yang bekerja pada hardware saya yaitu zorin os lite, dan juga Zorin Os Lite bekerja dengan baik.
4. Menyelesaikan masalah linux tidak dapat mati dengan baik jika di shutdown menggunakan GUI.
5. Mencoba diagnosis lebih lanjut dan mengetahui akar permasalahan yaitu HDD yang sudah rusak, dan menyelesaikan permasalahan dengan upgrade ke SSD

### Pelajaran
[Kembali ke daftar isi](#daftar-isi)
1. Backup data sebelum melakukan hal seperti ini memang sangat penting
2. Sebelum melakukan sesuatu yang menyentuh hardware, sebaiknya test kesehatan hardware satu per satu terlebih dahulu agar tahu kondisi hardware sebelum menjalankan operasi. Jadi nanti kalau ada apa apa lebih mudah mempersempit kemungkinan apa yang bermasalah dan masalahnya muncul kemungkinan dari mana. 
3. Kalau memiliki Error harus lebih tenang, dibaca dengan baik, riset dan cari tahu dengan baik.
4. Belajar siklus troubleshooting versi saya sendiri
```
1. Troubleshooting
2. Riset kemungkinan permasalahan
3. Diagnosa permasalahan dengan mempertimbangkan informasi yang sudah didapatkan pada percobaan sebelumnya
4. Riset solusi
5. Trial error solusi dan catat informasi apa yang didapatkan
6. Jika belum bisa pastikan apakah diagnosa benar atau salah
7. Ulangi lagi dari troubleshooting sampai masalah selesai.
```
5. Salah diagnosa sebenarnya tidak apa jika tidak menghasilkan krusial dampak buruk sampai kerusakan hardware, setidaknya sudah mencoba dan tahu bahwa salah diagnosa.
4. Jangan memaksa HDD untuk diberi OS, karena antara lambat, atau tidak bertahan lama.
5. Jangan memaksa OS lama seperti windows XP terhubung ke Internet untuk keamanan. 
6. Dokumentasi saat / setelah praktek itu penting agar tidak lupa persis apa yang dilakukan dan apa yang terjadi pada saat melakukan sesuatu (contoh error initramfs linux mint / linux lite)