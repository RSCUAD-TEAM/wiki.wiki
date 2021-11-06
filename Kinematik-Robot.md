## Pembangkitan Gerakan
> Robot saat ini memiliki 2 metode untuk membangkitkan Gerakan, yaitu secara Parametrik dengan metode Invers Kinematics dan secara manual dengan metode record and play. 

### Pembangkitan gerakan secara Parametrik 
> Dalam metode Invers Kinematics pembangkitan Gerakan dilakukan dengan analisis dari koordinat sudut pada servo yang digunakan dengan batasan area kerja dari jangkauan robot. Metode ini memiliki trial dan error yang dilakukan secara berulang hingga mencapai tujuan pergerakan yang tepat.

### Pembangkitan gerakan secara Manual
> Cara manual yang dimaksud adalah pembangkitan gerakan dengan metode record and play. Dalam metode record and play pembangkitan gerakan robot didasarkan pada servo yang ada. Setiap servo memiliki inisialisasi berupa penomoran pada id-nya. Gerakan pada robot dibuat dengan mematikan servo sesuai id-nya melalui software RoboPlus, kemudian anggota tim yang melakukan riset akan menggerakan robot secara manual, menyesuaikan semirip mungkin dengan posisi manusia, dan Gerakan akan disimpan kemudian dibangkitkan step by step dengan pengaturan waktu serta jeda yang bisa disesuaikan.