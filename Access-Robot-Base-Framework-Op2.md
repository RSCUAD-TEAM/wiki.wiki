R-SCUAD memiliki 4 robot yang masih menggunakan Base framework darwin Op2, pada dasarnya akses ke semua robot sama, yang membedakan adalah masing-masing robot memiliki motionnya sendiri sesuai dengan perannya dilapangan. Berikut cara kami mengakses robot-robot tersebut.

### Akses Remote Desktop
> Akses remote desktop bisa dilakukan secara nirkabel dan menggunakan kabel. Untuk mengakses robot diperlukan remote desktop yang terkonfigurasi sesuai dengan robot. remote desktop dapat menggunakan [ultravnc](https://www.uvnc.com/) atau [vncviewer](https://www.realvnc.com/en/connect/download/viewer/) dan kemudian setting ip disesuaikan dengan alamat ip dari lan maupun jaringan yaang digunakan 192.168.123.1 sesuai gambar berikut:
<br>
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/runningawal/1.png" width="600" height="300" /> 
<br><br>

> anda akan diminta memasukan pasword, masukan password _**"odroid"**_ dan tekan enter maka anda akan masuk halaman deskop robot seperti di bawah ini:
<br>
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/runningawal/4.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/runningawal/2.png" width="600" height="300" />

### Build Program
> Build Program dilakukan dengan cara masuk ke library program, kemudian buka file Bismillah_juara pada terminal, masukkan perintah _make clean_ lalu _make all_.<br>
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/runningawal/7.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/runningawal/8.png" width="600" height="300" />

### Roboplus 
> Pembuatan motion pada robot dilakukan dengan menggunakan software Roboplus. Library program yang berisikan motion, vision, dan lainnya dapat diakses melalui folder framework darwin-op. Akses ke roboplus dapat dilakukan melalui library file, pilih roboplus kemudian open in terminal.
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/roboplus/1.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/roboplus/2.png" width="600" height="300" />


### Melihat koneksi Servo
> Untuk melihat koneksi dari tiap servo pada robot pilih file dxl_monitor kemudian open in terminal, masukkan perintah dxl_monitor, maka status koneksi dari setiap servo akan  ditampilkan.

<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/dxlmonitor/1.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/dxlmonitor/3.png" width="600" height="300" />

### Kalibrasi Robot
> Untuk memastikan robot dapat berdiri dengan tegak lurus maka harus dilaukan kalibrasi terlebih dahulu dengan cara, pilih file offset_tunner kemudian open in terminal, masukkan perintah ofset tunner pada command windows.

<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/offsettunner/1.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/offsettunner/2.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/offsettunner/3.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/offsettunner/4.png" width="600" height="300" />

### Walking Servo
> Untuk mengatur nilai walking tiap servo pada robot,dapat dilakukan dengan cara masuk ke administrative tasks kemudian buka file framework-src-motion-modules selanjutnya pilih walking.cpp

<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/walking/5.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/walking/7.png" width="600" height="100" />

### Melakukan Demo walking
> Robot bisa didemokan apabila sebelumnya melakukan pengaturan untuk jalan robot dengan cara, pilih file project kemudian open in terminal, masukkan perintah ./walk_tunner, kemudian anda boleh mengatur parameter yang ada pada halaman selanjutnya.

<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/walktunner/1.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/walktunner/2.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/walktunner/3.png" width="600" height="300" />
<img src="https://github.com/R-SCUAD-PROGRESS/wiki/blob/main/asset/walktunner/4.png" width="600" height="300" />

### Menjalankan 1 misi penuh
> Untuk melakukan demo atau memerintahkan robot untuk menjalani 1 misi penuh, pertama-tama masuk melalui VNC Viewer, kemudian masukkan alamat ip 162.168.123.1, setelah itu anda akan diarahkan ke halaman selanjutnya daa melihat file robot-1-2020komunikasi, buka file tersebut dengan cara klik kanan kemudian openfolder as root untuk masuk ke administrative task, masukkan kata sandi robot,kemudian buka file linux-project, kemudian buka file bismillah_juara dengan cara klik kanan dan open in terminal,pada halaman comand windows masukkan perintah ./demo.