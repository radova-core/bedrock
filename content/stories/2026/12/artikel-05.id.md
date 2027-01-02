---
date: 2026-12-25T01:00:00+07:00
feat: 
  file: "cover.jpg"
  desc: "cover.jpg"
  capt: "caption data"
meta:
  file: "network-banner.webp"
  desc: "Radova Network & Firewall Workshop Banner"
  capt: "Networking basics with Radova"
draft: false
title: "Cara Menggunakan Noctalia Plugins"
issue:
  - "noctalia"
  - "plugins"
terms: "dekstop"
owner: "rakha-herlambang"
description: "Panduan praktis untuk mencari, memasang, mengaktifkan, hingga mengelola pembaruan plugin di Noctalia, baik melalui menu pengaturan maupun perintah terminal, agar pengalaman memakai Radova OS tetap rapi dan aman."
---

# Cara Menggunakan Noctalia Plugins

Setelah sebelumnya saya membahas konsep dasar plugin di Noctalia, kali ini saya ingin berbagi pengalaman tentang cara menggunakannya sehari-hari. Prosesnya ternyata tidak serumit yang dibayangkan. Sebagian besar pengaturan bisa dilakukan melalui menu yang tersedia di desktop, sehingga kita tidak perlu menghafal banyak perintah teknis.

## Mencari Plugin yang Cocok

Sebelum memasang plugin, saya biasanya mencari tahu terlebih dahulu fitur apa saja yang tersedia. Ada dua cara mudah untuk melakukannya:

* Melalui menu **Pengaturan → Plugin → Toko Plugin** di desktop.
* Mengunjungi situs resmi Noctalia melalui [noctalia.dev/plugins](https://noctalia.dev/plugins).

Di toko plugin bawaan, kita bisa menemukan berbagai pilihan plugin yang tersedia. Daftarnya dapat dijelajahi melalui tab **Trending** untuk melihat plugin yang sedang populer. Selain itu, kita juga bisa mengurutkannya berdasarkan nama atau waktu penambahan terbaru.

Jika menemukan plugin yang menarik, kita bisa memberikan rekomendasi dengan menekan tombol jempol ke atas. Menariknya, proses ini bisa dilakukan tanpa harus membuat akun.

## Memasang dan Mengaktifkan Plugin

Ada satu hal yang perlu diperhatikan saat menggunakan Noctalia: plugin yang sudah terpasang belum tentu langsung aktif. Kita tetap perlu mengaktifkannya terlebih dahulu agar fitur tersebut bisa digunakan.

Untuk memasang dan mengaktifkan plugin melalui tampilan grafis, langkahnya cukup sederhana:

1. Buka menu **Pengaturan → Plugin**.
2. Cari plugin yang ingin digunakan, kemudian aktifkan tombol di samping namanya. Noctalia akan mengunduh dan mengaktifkan plugin tersebut.
3. Jika suatu saat tidak lagi membutuhkannya, kita cukup menonaktifkan tombol yang sama.

Beberapa plugin juga menyediakan pengaturan tambahan. Jika tersedia, akan muncul ikon roda gigi di samping nama plugin. Kita bisa mengklik ikon tersebut untuk menyesuaikan pengaturannya sesuai kebutuhan. Misalnya, pada plugin perekam layar, kita dapat mengatur kualitas rekaman dan folder penyimpanannya.

Selain menggunakan sumber plugin bawaan, Noctalia juga memungkinkan kita menambahkan sumber lain. Caranya dengan menekan tombol **Tambah Sumber**, kemudian memasukkan alamat repositori Git atau lokasi folder plugin yang tersedia di komputer.

## Mengatur Plugin Lewat Terminal

Bagi pengguna yang lebih nyaman menggunakan terminal, Noctalia juga menyediakan beberapa perintah untuk mengelola plugin. Cara ini cukup praktis karena kita bisa melakukan berbagai pengaturan tanpa harus membuka menu desktop.

Untuk melihat daftar plugin beserta statusnya, gunakan perintah berikut:

```bash
noctalia msg plugins list
```

Jika ingin mengaktifkan atau menonaktifkan plugin tertentu, kita bisa menggunakan perintah berikut. Sebagai contoh, untuk plugin perekam layar:

```bash
noctalia msg plugins enable noctalia/screen_recorder
noctalia msg plugins disable noctalia/screen_recorder
```

Sementara itu, untuk memperbarui plugin dari sumber resmi, gunakan perintah:

```bash
noctalia msg plugins update official
```

Dengan perintah tersebut, kita bisa memperbarui plugin tanpa harus melakukan restart desktop secara manual.

## Pembaruan dan Kecocokan Plugin

Salah satu hal yang cukup menarik adalah mekanisme pembaruan plugin di Noctalia. Kita tidak perlu selalu memeriksa pembaruan satu per satu karena Noctalia secara bawaan akan memeriksa dan memperbarui sumber plugin di latar belakang saat komputer dinyalakan dan setiap enam jam sekali.

Noctalia juga memperhatikan kecocokan plugin dengan versi desktop yang sedang digunakan. Jika terdapat plugin yang belum kompatibel, sistem akan memberikan tanda peringatan. Dengan begitu, kita bisa mengetahui adanya masalah kompatibilitas tanpa harus memaksakan penggunaan plugin yang berpotensi mengganggu kestabilan sistem.

## Pengalaman Menggunakan Noctalia Plugins

Setiap pengguna tentu memiliki kebutuhan yang berbeda dalam mengatur tampilan dan fitur tambahan pada desktop. Dari pengalaman saya menggunakan **Radova OS**, pengelolaan plugin melalui Noctalia terasa cukup praktis karena proses pencarian, pemasangan, pengaktifan, hingga pembaruannya bisa dilakukan melalui satu tempat.

Bagi saya, fitur ini memberikan kebebasan untuk menyesuaikan desktop sesuai kebutuhan tanpa harus menambahkan terlalu banyak fitur yang sebenarnya tidak digunakan. Bahkan bagi pengguna baru, cara pengelolaannya cukup mudah dipahami karena tersedia pilihan melalui tampilan grafis maupun terminal.
