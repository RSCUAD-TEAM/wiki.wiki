Berbeda dengan ketiga robot lain yang masih diakses menggunakan framework  darwin Op2, Botis (robot 4) menggunakan framework Op3. Berikut cara Mengakses  base framework robot Op3.

## you can see the official documentation
> https://emanual.robotis.com/docs/en/platform/op3/tutorials/

### Masuk ke Folder Make Op3
> Masukan perintah " cd ~/catkin_ws/ - catkin_make - source devel/setup.bash - roslaunch op3_manager op3_manager.launch" kemudian anda akan diarahkan ke base Robot Init Pose.

### Melakukan Demo
> Untuk melakukan demo, masukan perintah "roslaunch op3_gui_demo op3_demo.launch" pada terminal kemudian jalankan. Setelah itu buka browser dan masukan alamat 192.168.123.1 maka anda akan diarahkan ke parameter setting. Pada parameter setting terdapat menu Demo, Soccer, Vision dan Camera. Untuk mengubah Nilai maupun index melalui parameter, cukup lakukan dengan menggeser track bar, kolom display disamping kanan track bar akan menunjukan nilai yang anda geser tadi.

### Cara membuat Motion
> Untuk membuat motion atau gerakan baru pada robot, pertama-tama buka terminal kemudian masukan perintah "roslaunch op3_action_editor op3_action_editor.launch" dan jalankan.

### Melihat motion yang sudah ada
> Untuk melihat motion yang sudah ada, masukan perintah "list" dan jalankan. List yang ditampilkan akan terbagi dalam 3 halaman, tekan n (Next) untuk melihat halaman selanjutnya, b (Previous) untuk melihat halaman sebelumnya dan q (Quit) untuk menutup halaman motion dan kembali ke terminal.

### Masuk ke id motion
> Karena gerakan robot berdasarkan servo, maka setiap id pada servo mewakili setiap motion yang terdapat pada robot. Untuk melihat maupun megedit motion yang sudah ada dapat dilakukan dengan memasukan perintah "motion" pada terminal, kemudian jalankan. Misalnya ingin menjalankan motion 122, maka pada terminal tulis saja "page 122". Setelah itu anda akan diarahkan ke halaman dari motion 122, untuk mengubah gerak servo (yang terdapat pada baris paling kiri) gunakan tombol "[" dan "]".

### Mematikan servo
> Jika pada robot Op2 mematikan servo dilakukan dengan button "light off" maka pada robot Op3 mematikan servo dapat langsung dilakukan dari terminal dengan mamasukkan perintah "off "id" lalu masukan id. misalnya inging mematikan id 6 maka perintah yang kan ditulis adalah : off "id" "6". Jika ingin mematikan semua servo maka dapat dilakukan dengan memasukan perintah "off" sebaliknya jika ingin menyalakan kembali dapat memasukan perintah "on".

### Mengubah index motion
> untuk mengubah indeks atau nilai motion buka file op_demo.h kemudian ubah nilai pada "Class OPDemo" sesuain nilai yang diinginkan. Setelah mengedit jangan lupa untuk menyimpan program.

### Set Nilai Servo 
> Menetapkan nilai sebagai acuan gerak pada masing-masing servo, masukan perintah "set" pada terminal kemudian jalankan. Nilai servo akan diatur pada baris stp 7 (baris paling kiri)

### Menyimpan motion yang telah dibuat
> Untuk menyimpan motion pada robot Op3 cukup dilakukan dengan memasukan perintah "save" pada terminal kemudian jalankan.

### Melihat Full Step
> Jikan motion telah disimpan dan ingin melihat bagaimana motion diterapan pada robot, buka page motion yang telah dibuat kemudian pada terminal masukan perintah "play" dan jalankan. Untuk menjalankan motion step by step dapat dilakukan dengan memasukan perintah "g "step" pada terminal, contohnya : g "1" maka robot akan melakukan motion step 1.
