# Persiapan instalasi

1. Buat sertifikat dari CA Simaya-dev
1. Clone simaya dari lumbung `github.com/mdamt/simaya` dari cabang `l` 
1. Membuat kode instalasi, dengan menjalankan
```
$ uuidgen
```
   Catat hasil keluaran di atas dan masukkan dalam berkas `installation-id.txt`

4. Buat admin dengan skrip `tools/init-admin.js`
1. Nyalakan simaya dengan perintah:
```
DB=<NAMA-DB> PORT=<BOLEH-5000> INSTALL=local PUSHMODE=none INSTALL_ID="<KODE-INSTALASI-DI-ATAS>" /usr/bin/node app
```
6. Buat struktur instansi dan pengguna baru

# Proses pembuatan Titik

1. [Admin Titik] Membuat permintaan sertifikat
1. [Admin siMAYA] menerbitkan sertifikat
1. [Admin Titik] memasang sertifikat dan melakukan instalasi titik siMAYA-L
1. [Admin Titik] Membuat permintaan penghubungan siMAYA-L
```
Masuk ke admin utama di sistem lokal -> Konsol Admin -> simaya-L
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

# Sertifikat
Sertifikat merupakan berkas sertifikat x509 yang valid yang diterbitkan oleh Admin siMAYA. Verifikasi dapat dilakukan dengan cara:
```
openssl x509 -noout -in /lokasi/unggah/berkas.crt -issuer -subject -dates -fingerprint
```
contoh keluaran:
```
issuer= /C=ID/ST=DKI Jakarta/O=Subdit ALK EGOV KOMINFO/CN=egov.kominfo.go.id/emailAddress=cert@egov.kominfo.go.id
subject= /C=ID/ST=Papua Barat/O=Dinas Kominfo Papua Barat/CN=papuabaratprov.go.id/emailAddress=admin@papuabaratprov.go.id
notBefore=Aug 27 01:33:59 2014 GMT
notAfter=Aug 27 01:33:59 2015 GMT
SHA1 Fingerprint=BB:FE:77:1E:FA:EC:90:E3:AB:8B:77:4A:44:96:E9:78:14:D7:96:33
```

Berikut adalah informasi yang harus diverifikasi oleh server, jika ada informasi yang tidak sesuai sertifikat yang diunggah harus ditolak
## Informasi penerbit
CA/Penerbit (`issuer`) harus sesuai dengan informasi penerbit yang tersimpan dalam setting siMAYA (`certificateIssuer`).

## Titik
Informasi titik (`subject`) disimpan dalam basis data `node` dan dijadikan sebagai kunci utama. Tidak boleh ada lebih dari satu titik dengan `subject` yang sama.

## Tanda tangan
Tanda tangan disimpan dalam basis data `node` di bawah dan digunakan sebagai kunci sekunder. Sebuah titik boleh memiliki lebih dari satu sertifikat asalkan hanya satu yang digunakan sebagai sertifikat aktif.

## Masa berlaku
Sertifikat yang diunggah harus dalam keadaan berlaku sesuai tanggal yang tertera dalam sertifikat. Pada versi pertama kita tidak melihat informasi pencabutan sertifikat (`revocation`)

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
* `subject`: Isi informasi `subject` dalam sertifikat
* `fingerprint`: Kode unik sertifikat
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
