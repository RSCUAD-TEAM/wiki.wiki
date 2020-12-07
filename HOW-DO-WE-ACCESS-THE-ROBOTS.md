## Akses Remote Desktop
> untuk mengakses robot diperlukan remote desktop yang terkonfigurasi sesuai dengan robot. remote desktop dapat menggunakan [ultravnc](https://www.uvnc.com/) dan kemudian disetting dengan ip _192.168.123.1_ sesuai gambar berikut:
![d](https://www.google.com/imgres?imgurl=https%3A%2F%2Fcdn0-production-images-kly.akamaized.net%2FgFnMRqJQrbBNTi4P5WzbAEFVV30%3D%2F640x360%2Fsmart%2Ffilters%3Aquality(75)%3Astrip_icc()%3Aformat(jpeg)%2Fkly-media-production%2Fmedias%2F3206256%2Foriginal%2F018623700_1597202695-tes_kepribadian.jpg&imgrefurl=https%3A%2F%2Fwww.liputan6.com%2Fcitizen6%2Fread%2F4328799%2Fobjek-pertama-yang-dilihat-di-gambar-ini-ungkap-karakter-diri&tbnid=1pT0y5wJdH_LKM&vet=12ahUKEwis9c_rwbztAhX-5XMBHRRTBz4QMygDegUIARC2AQ..i&docid=ort1HHoe87RfDM&w=640&h=360&q=gambar&safe=strict&client=ubuntu&ved=2ahUKEwis9c_rwbztAhX-5XMBHRRTBz4QMygDegUIARC2AQ)
## Roboplus 
> Untuk membuat motion pada robot,kami menggunakan koneksi ke software Roboplus.Library program yang berisikan motion,vision,dan lainnya dapat diakses melalui folder framework darwin-op.
Akses ke roboplus dapat dilakukan melalui library file,pilih roboplus kemudian open in terminal.
## Build Program
> Build Program dilakukan dengan cara masuk ke library program,kemudian buka file Bismillah_juara pada terminal,masukkan perintah _make clean_ lalu _make all_.

## Melihat koneksi Servo
Untuk melihat koneksi dari tiap servo pada robot pilih file dxl_monitor kemudian open in terminal,
masukkan perintah dxl_monitor,maka status koneksi dari setiap servo akan  ditampilkan.
## Kalibrasi Robot
Untuk memastikan robot dapat berdiri dengan tegak lurus maka harus dilaukan kalibrasi terlebih dahulu dengan cara,
pilih file offset_tunner kemudian open in terminal,masukkkan perintah ofset tunner pada command windows.
## Mengatur Running Robot
Untuk mengatur running awal dari robot,pertama-tama masuk melalui VNC Viewer,kemudian masukkan alamat ip 162.168.123.1,setelah itu anda akan diarahkan ke halaman selanjutnya daa melihat file robot-1-2020komunikasi,buka file tersebut dengan cara klik kanan kemudian openfolder as root untuk masuk ke administrative task,masukkan kata sandi robot,kemudian buka file linux-project,kemudian buka file bismillah_juara dengan cara klik kanan dan open in terminal,pada halaman comand windows masukkan perintah ./demo.
## Walking Servo
Untuk mengatur nilai walking tiap servo pada robot,dapat dilakukan dengan cara masuk ke administrative tasks
kemudian buka file framework-src-motion-modules selanjutnya pilih walking.cpp
## Melakukan Demo
Robot bisa didemokan apabila sebelumnya melakukan pengaturan untuk jalan robot dengan cara,pilih file project kemudian open in terminal,
masukkan perintah ./walk_tunner,kemudian anda boleh mengatur nilai yang ada pada halaman selanjutnya.