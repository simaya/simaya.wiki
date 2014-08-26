# Proses pembuatan Titik

1. [Admin Titik] Membuat permintaan sertifikat
1. [Admin siMAYA] menerbitkan sertifikat
1. [Admin Titik] memasang sertifikat dan melakukan instalasi titik siMAYA-L
1. [Admin Titik] Membuat permintaan penghubungan siMAYA-L
```
Masuk ke admin lokal -> Konsol Admin -> simaya-L
Server S: simaya.layanan.go.id
Sertifikat: [Unggah]
[Sambungkan] <- Klik
"permintaan sambungan dikirim"
```
1. [Admin siMAYA] menyetujui permintaan penghubungan
```
admin-> simaya-L -> Permintaan sambungan
1. Kabupaten Sukamaju
2. Kabupaten Malala

"Klik 1"

Admin: Rahmat Sudrajat
Sertifikat : ab:cd:ef:12:34:56 [lihat]
[Setujui sambngan] <- "klik"

```
1. siMAYA-L terhubung dengan siMAYA

# Data di siMAYA-L

## localNode
* `_id`: id titik
* `name`: Nama titik (misal: "siMAYA-L Kabupaten Netapubak Selatan")
* `administrator`: Nama admin titik berupa nama pengguna admin yang valid (misal: "admin.netapubak.selatankab")
* `cert`: Isi sertifikat dalam bentuk teks
* `requestDate`: Tanggal permintaan terhubung

# Data di siMAYA

## nodes

* `_id`: id titik
* `name`: Nama titik (misal: "siMAYA-L Kabupaten Netapubak Selatan")
* `administrator`: Nama admin titik berupa nama pengguna admin yang valid (misal: "admin.netapubak.selatankab")
* `publicCert`: Isi sertifikat publik dalam bentuk teks
* `date`: Tanggal node terhubung
* `state`: `requested`, `connected`, `disabled`

## nodeRequests

* `id`: id titik 
* `name`: Nama titik (misal: "siMAYA-L Kabupaten Netapubak Selatan")
* `administrator`: Nama admin titik berupa nama pengguna admin yang valid (misal: "admin.netapubak.selatankab")
* `date`: Tanggal permintaan dibuat

## connectionLog

* `id`: id titik
* `date`: tanggal mulai koneksi
* `connectionId`: Id koneksi
