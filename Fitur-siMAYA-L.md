Konsep
======

siMAYA-L adalah instalasi siMAYA dalam jaringan lokal suatu instansi dan tidak terhubung ke Internet secara terus-menerus.
Sebuah instalasi siMAYA-L dapat berkirim surat dengan sistem siMAYA dan instalasi siMAYA-L lainnya dengan sistem *batch*.
Semua surat dan disposisi dikumpulkan dalam jaringan lokal dan dikirimkan pada saat siMAYA-L terhubung ke siMAYA.

Arsitektur
==========

siMAYA-L terhubung ke siMAYA secara periodik dalam rentang waktu tertentu. 
Kode siMAYA-L menggunakan kode yang sama dengan siMAYA. Hanya perbedaan konfigurasi dalam sertifikat yang membedakan
apakah suatu instalasi adalah siMAYA-L atau siMAYA.

Otentikasi
==========

siMAYA-L dapat mengakses siMAYA melalui proses verifikasi sertifikat saat melakukan koneksi SSL.
Jika siMAYA-L menggunakan sertifikat yang tidak dikeluarkan oleh CA siMAYA, maka koneksi tidak dapat terlaksana sama sekali.
Setiap titik siMAYA-L diberi identifikasi dengan kode titik dan dikelola dari situs admin siMAYA.
Setiap titik dapat diaktif/non-aktifkan oleh admin siMAYA.

Pertukaran data
===============

Saat siMAYA-L terhubung ke siMAYA, semua data berikut ini disinkronisasi:

* user
* letter
* notification
* organization
* fs
* deputy
* disposition
* calendar

Semua data terkait `username` diberi *namespace* sesuai dengan id siMAYA-L.

Aspek yang diperhatikan
=======================

* Keamanan data
* Efisiensi pertukaran data
* Kecepatan sinkronisasi

Butir pekerjaan
===============

* Pembuatan sertifikat CA
* Tata kelola [titik siMAYA-L](https://github.com/simaya/simaya/wiki/Titik-siMAYA-L)
  * CRUD titik siMAYA-L
  * Pasang/ubah/hapus sertifikat (sertifikat .PEM)
* Koneksi titik siMAYA-L ke siMAYA
  * otentikasi
  * persiapan server
* Tata kelola pemaketan data siap kirim
* Ekstrak data:
  * di siMAYA-L
  * di siMAYA

Diluar skup
===========
* Pengelolaan CA
* Proses penerbitan sertifikat