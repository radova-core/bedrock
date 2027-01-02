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
title: "Mengenal Perintah Dasar Terminal: Panduan Praktis untuk Pengguna Radova OS"
issue:
  - "comand"
  - "linux"
terms: "linux"
owner: "rakha-herlambang"
description: "Panduan praktis untuk pemula tentang perintah-perintah dasar terminal di Linux (termasuk Radova OS), mulai dari berpindah direktori hingga mengelola file sehari-hari dengan cepat dan efisien."
---

# Mengenal Perintah Dasar Terminal: Panduan Praktis untuk Pengguna Radova OS

Saat pertama kali menggunakan Linux, terminal mungkin terlihat seperti sesuatu yang rumit. Layar hitam dengan deretan teks dan perintah sering kali membuat saya berpikir bahwa terminal hanya diperuntukkan bagi pengguna yang sudah berpengalaman. Padahal, terminal justru menjadi salah satu cara paling praktis untuk berinteraksi dengan sistem operasi.

Melalui terminal, saya bisa melakukan berbagai hal, mulai dari melihat isi folder, berpindah direktori, membuat file, hingga menghapus data. Semuanya dapat dilakukan hanya dengan mengetikkan beberapa perintah sederhana.

Menariknya, sebagian besar perintah dasar terminal memiliki cara kerja yang sama di berbagai distribusi Linux. Jadi, ketika sudah terbiasa menggunakannya di **Radova OS**, pengetahuan tersebut juga bisa diterapkan pada distribusi Linux lainnya.

## Berpindah dan Melihat Isi Direktori

Hal pertama yang perlu dipahami ketika menggunakan terminal adalah cara bernavigasi. Jika biasanya saya membuka folder melalui *file manager*, di terminal saya bisa melakukan hal yang sama menggunakan beberapa perintah.

Untuk melihat daftar file dan folder di lokasi saat ini, saya menggunakan:

```bash
ls
```

Jika ingin mengetahui lokasi direktori yang sedang dibuka, saya bisa menggunakan perintah `pwd` (*print working directory*).

```bash
pwd
```

Sementara itu, untuk berpindah ke direktori lain, saya menggunakan perintah `cd` (*change directory*). Misalnya, jika ingin masuk ke folder `Documents`:

```bash
cd Documents
```

Apabila ingin kembali satu tingkat ke direktori sebelumnya, saya cukup menggunakan:

```bash
cd ..
```

Dengan memahami beberapa perintah tersebut, saya sudah bisa menjelajahi direktori tanpa harus bergantung pada *file manager*.

## Mengelola File dan Folder Sehari-hari

Selain untuk berpindah direktori, terminal juga memudahkan saya dalam mengelola file dan folder. Mulai dari membuat folder baru, membuat file, menyalin, memindahkan, hingga menghapusnya.

Untuk membuat folder baru, saya menggunakan perintah `mkdir`.

```bash
mkdir proyek_baru
```

Jika ingin membuat file teks kosong, saya bisa menggunakan `touch`.

```bash
touch catatan.txt
```

Ketika ingin menyalin file ke folder lain, saya menggunakan perintah `cp`.

```bash
cp catatan.txt proyek_baru/
```

Sementara itu, untuk memindahkan file atau mengganti namanya, saya bisa menggunakan perintah `mv`. Contohnya, mengganti nama `catatan.txt` menjadi `catatan_lama.txt`.

```bash
mv catatan.txt catatan_lama.txt
```

Jika ada file yang sudah tidak dibutuhkan, saya bisa menghapusnya menggunakan perintah `rm`.

```bash
rm catatan_lama.txt
```

Namun, saya perlu berhati-hati ketika menggunakan `rm`. Berbeda dengan menghapus file melalui *file manager* yang biasanya masih menyimpannya di tempat sampah (*trash*), perintah ini langsung menghapus file tanpa melalui tempat sampah.

## Membaca Isi File dan Membersihkan Terminal

Terkadang saya hanya ingin melihat isi sebuah file teks tanpa harus membukanya melalui aplikasi editor. Untuk kebutuhan tersebut, saya bisa menggunakan perintah `cat`.

```bash
cat catatan.txt
```

Perintah ini akan menampilkan isi file langsung di terminal. Cara ini cukup praktis untuk membaca file teks sederhana maupun memeriksa isi konfigurasi.

Selain itu, ketika terminal sudah dipenuhi berbagai teks dari perintah sebelumnya, saya bisa membersihkan tampilannya menggunakan perintah `clear`.

```bash
clear
```

Dengan begitu, tampilan terminal kembali bersih dan saya bisa melanjutkan pekerjaan tanpa terganggu oleh riwayat teks yang memenuhi layar.

## Langkah Kecil untuk Bekerja Lebih Efisien

Mengenal terminal di **Radova OS** tidak mengharuskan saya langsung menghafal banyak perintah sekaligus. Saya bisa memulainya dari hal-hal sederhana seperti `ls`, `cd`, `pwd`, serta perintah dasar untuk mengelola file dan folder.

Seiring waktu, penggunaan terminal akan terasa semakin mudah dan alami. Perintah yang awalnya terlihat asing perlahan menjadi bagian dari kebiasaan sehari-hari. Bahkan, untuk beberapa pekerjaan, menggunakan terminal bisa jauh lebih cepat dibandingkan harus membuka banyak menu melalui desktop.

Pada akhirnya, memahami perintah dasar terminal bukan hanya tentang menghafal sintaks, tetapi juga belajar mengenal sistem Linux dengan lebih dekat. Dari langkah-langkah kecil inilah saya mulai membangun kebiasaan menggunakan Linux secara lebih mandiri dan efisien.
