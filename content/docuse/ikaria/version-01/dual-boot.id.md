---
date: 2026-12-24T09:00:00+07:00
title: "Dual Boot Instalasi"
sorts: 2
heros:
    lead_bold: Learn by Doing,
    lead_base: Not Just Watching
    feat:
        darks: guides-light.png
        light: guides-light.png
    action_1:
        name: Konten
        icon: ph-rocket-launch
        link: https://test.com
    action_2:
        name: Pengelola
        icon: ph-users
        link: https://test.com 
    init: init 5
    peel: Baca dan diskusikan
    desc: Panduan praktis yang mudah diikuti, mulai dari pengaturan dasar hingga tips   penggunaan harian di Radova Linux.
owner: gibran-zizzami
description: "Panduan instalasi Linux Radova Dual Boot."
---

## Persiapan
Langkah awal untuk menginstall Linux Radova, anda harus mematikan dulu bitlocker pada Windows anda. Langkah pertama, Klik menu Start (ikon Windows) lalu pilih Settings (ikon roda gigi), atau tekan kombinasi tombol Windows + I di keyboard.
![bitlocker 1](bitlocker-1.png)

Lalu, anda masuk ke menu Privasi dan keamanan. Pada panel sebelah kiri, klik Privacy & security
![bitlocker 2](bitlocker-2.png)

Lalu, anda cari menu Device Encryption. Scroll ke bawah di bagian Security, lalu klik Device encryption.
![bitlocker 3](bitlocker-3.png)

Ubah posisi tombol sakelar (toggle) pada Device encryption dari On menjadi Off
![bitlocker 4](bitlocker-4.png)

Setelah anda mematikan bitlocker, langkah selanjutnya adalah mendownload iso Radova Linux agar bisa dibooting melalui flashdisk. Unduh file ISO Radova Linux melalui situs resminya, yaitu [radova](https://radova.org/) Klik tombol Download untuk memulai proses pengunduhan file ISO.
![link download](link-download.jpeg)

Setelah file ISO berhasil diunduh, kamu perlu memasukkannya ke dalam flashdisk agar dapat digunakan untuk menginstal Radova Linux. Untuk melakukannya, unduh aplikasi Rufus melalui situs resminya: [Download Rufus](https://rufus.ie/en/), kemudian klik download
![rufus 1](rufus-1.png)

Setelah berhasil membuka halaman unduhan Rufus, cari file dengan nama rufus-4.16.exe, kemudian klik untuk mengunduhnya. Tunggu hingga proses pengunduhan selesai sebelum melanjutkan ke tahap berikutnya.
![rufus 2](rufus-2.png)

Jika proses pengunduhan sudah selesai, buka aplikasi Rufus. Tampilan aplikasi akan terlihat seperti gambar di bawah ini. Kemudian, klik tombol SELECT untuk memilih file ISO.
![rufus 3](rufus-3.png)

Selanjutnya, cari lokasi penyimpanan file ISO Linux Radova di komputer kamu. Pilih file ISO tersebut, kemudian klik Open untuk memasukkannya ke dalam aplikasi Rufus.
![rufus 4](rufus-4.png)

Setelah file ISO berhasil dipilih, perhatikan bagian Partition Scheme. Pada bagian tersebut, pilih opsi GPT sebagai skema partisi yang akan digunakan. Pastikan pilihan ini sesuai dengan kebutuhan perangkat yang menggunakan sistem UEFI.
![rufus 5](rufus-5.png)

Sebelum memulai proses pembuatan bootable USB, periksa kembali seluruh pengaturan yang tersedia pada aplikasi Rufus. Pastikan file ISO dan skema partisi sudah sesuai dengan petunjuk pada gambar. Jika semuanya sudah benar, klik tombol START untuk memulai proses pembuatan bootable USB.
![rufus 6](rufus-6.png)

Setelah menekan tombol START, Rufus akan menampilkan pilihan mode penulisan file ISO. Pada tahap ini, pilih opsi paling atas, yaitu Write in ISO Image mode (Recommended), kemudian klik OK. Opsi ini akan menghapus isi file flashdisk anda dan membuat flashdisk menjadi media instalasi Linux Radova.
![rufus 7](rufus-7.png)

Berikutnya, Rufus akan menampilkan pemberitahuan bahwa seluruh data yang tersimpan di dalam flashdisk akan dihapus selama proses pembuatan bootable USB. Pastikan tidak ada file penting yang masih tersimpan di dalamnya. Jika sudah yakin, klik OK untuk melanjutkan.
![rufus 8](rufus-8.png)

Tahapan selanjutnya adalah membuat free space atau lokasi penyimpanan. Tahapan ini akan membuat ruang penyimpanan yang akan digunakan untuk instalasi Linux Radova. Ketik "Disk Management" di menu start dan pilih opsi "Create and format hard disk partitions".
![disk management](ketik-disk-management.jpg)

tampilan saat sudah masuk ke disk management seperti gambar di bawah.
![tampilan awal](tampilan-awal-disk-management.jpg)

Selanjutnya, tentukan partisi yang memiliki ruang kosong cukup besar untuk digunakan sebagai lokasi instalasi Linux Radova. Klik kanan pada partisi tersebut, kemudian pilih opsi Shrink Volume. Fitur ini berfungsi untuk mengurangi kapasitas partisi Windows dan menghasilkan ruang kosong yang nantinya dapat digunakan oleh sistem operasi lain.
![shrink volume](shrink-volume.jpg)

akan muncul tampilan seperti ini
![tampilan shrink volume](tampilan-shrink-volume.jpg)

Lalu anda isi jumlah partisi atau penyimpanan yang anda inginkan pada bagian "enter the amount of space to shrink in MB", total minimum partisi atau penyimpanan Linux Radova ini adalah 20GB. Total partisi atau penyimpanan ini yang nanti akan anda gunakan untuk Linux Radova anda.
![contoh total partisi](contoh-total-partisi.jpg)

Hasil dari shrink volume anda akan muncul seperti ini. Bagian unallocated itu adalah hasil dari shrink yang anda buat
![selesai shrink volume](tampilan-selesai-shrink-volume.jpg)

## Langkah pertama
Setelah proses pembuatan bootable USB selesai, hubungkan flashdisk ke komputer atau laptop yang akan dipasangi Linux Radova. Selanjutnya, nyalakan atau mulai ulang perangkat dan masuk ke menu boot. Pilih flashdisk sebagai media untuk menjalankan sistem operasi.
![tampilan awal](tampilan-awal.jpg)

Ini adalah tampilan saat sudah masuk ke instalasi seperti gambar di bawah ini
![tampilan saat masuk](tampilan-saat-masuk-ke-instalasi.jpg)

## Langkah kedua
Setelah berhasil masuk ke lingkungan instalasi, kamu akan melihat tampilan terminal yang digunakan untuk menjalankan perintah. Pada bagian ini, ketik perintah radova-install, kemudian tekan Enter pada keyboard untuk memulai proses instalasi Linux Radova.
![ketik radova install](ketik-radova-install.jpg)

## Langkah ketiga
Setelah menjalankan perintah radova-install, kamu akan diminta memilih lokasi penyimpanan yang akan digunakan untuk memasang Linux Radova. Pilih partisi atau ruang penyimpanan Unallocated yang sudah kamu buat sebelumnya melalui Disk Management. Pastikan kamu memilih ruang penyimpanan yang benar agar instalasi tidak mengganggu partisi Windows atau data lainnya.
![pemilihan free space](pemilihan-free-space-dual-boot.jpeg)

## Langkah keempat
Setelah menentukan lokasi penyimpanan, tahap berikutnya adalah membuat username untuk akun pengguna Linux Radova. Username ini akan digunakan sebagai identitas akun ketika kamu masuk dan menggunakan sistem operasi.
![input username](input-username.jpg)

contoh penginputannya seperti ini
![contoh input username](contoh-input-username.jpg)

## Langkah kelima
Setelah memasukkan username, kamu akan diminta membuat password atau kata sandi untuk akun Linux Radova. Masukkan password yang ingin digunakan, kemudian tekan Enter. Tidak perlu khawatir jika karakter password tidak terlihat saat diketik. Hal tersebut merupakan kondisi normal, bukan kesalahan atau error pada sistem.
![input password](input-password.jpg)

## Langkah keenam 
Setelah berhasil membuat password, kamu akan diminta untuk menentukan hostname. Hostname merupakan nama yang digunakan sebagai identitas komputer ketika terhubung dengan jaringan maupun ketika menjalankan berbagai layanan sistem.
![input hostname](input-hostname.jpg)

contoh mengisi hostname seperti berikut
![contoh input hostname](contoh-input-hostname.jpg)

## Langkah ketujuh
Tahap berikutnya adalah menentukan layout keyboard yang akan digunakan pada Linux Radova. Layout keyboard berfungsi untuk menyesuaikan susunan tombol dengan jenis keyboard yang kamu gunakan.Pada bagian ini, cari layout keyboard yang sesuai dengan perangkatmu. Kamu dapat menggulir daftar pilihan ke bawah untuk menemukan opsi yang diinginkan. Jika menggunakan keyboard standar dengan susunan tombol QWERTY, pilih layout yang sesuai dengan standar tersebut.
![pemilihan country](pemilihan-country.jpg)

## Langkah ke delapan
Setelah menentukan layout keyboard, kamu akan diminta memilih region atau wilayah tempat tinggal. Pengaturan ini digunakan untuk menyesuaikan konfigurasi sistem berdasarkan wilayah geografis pengguna. Scroll daftar pilihan yang tersedia hingga menemukan negara atau wilayah yang sesuai. Pilih region yang ingin digunakan untuk Linux Radova.
![pemilihan region](pemilihan-region.jpg)

## Langkah ke sembilan
Selanjutnya, pilih kota yang sesuai dengan lokasi tempat tinggalmu. Pengaturan kota ini berkaitan dengan penyesuaian zona waktu pada sistem operasi. Cari nama kota yang sesuai melalui daftar yang tersedia, kemudian pilih kota tersebut untuk melanjutkan proses instalasi.
![pemilihan kota](pemilihan-kota.jpg)

## Langkah ke sepuluh
Setelah semua data terisi, akan muncul hasil data yang anda isi. Anda memvalidasi hasil isian data anda, jika ada data yang tidak sesuai anda bisa mengetik "no", jika sudah sesuai anda ketik "yes" sesuai instruksi pada gambar berikut
![konfirmasi data](konfirmasi-data.jpg)

lalu setelah itu, anda bisa menunggu proses instalasi sampai selesai. Jika proses instalasi sudah selesai, tampilannya akan seperti berikut
![tampilan selesai install](tampilan-jika-sudah-selesai-install.jpg)

Ternyata semudah itu. Ayo lakukan sendiri dan mulai gunakan Linux Radova sebagai sistem operasi anda

