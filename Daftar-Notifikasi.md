# Keterangan
* `sender`: Penandatangan surat (Isian "atas nama")
* `originator`: Orang yang mengetikkan surat
* `currentReviewer`: Pemeriksa surat saat ini

![](http://oi59.tinypic.com/xblh1d.jpg)

Notifikasi dikirim oleh "Pengirim" dan ditujukan kepada "Penerima". "Teks" muncul dalam dialog notifikasi di layar.

# Tindakan
##Surat
* Mengirim surat (Kode notifikasi: `letter-sent`)
  * Untuk penandatangan surat (Kode penerima notifikasi `sender`)
    * Pengirim: "TU"
    * Penerima: `sender`
    * Teks: "Surat Anda sudah dikirim"
  * Untuk TU penerima surat (`recipient`)
    * Pengirim: "TU"
    * Penerima: "TU penerima"
    * Teks: "Ada surat yang perlu diterima"
* Menolak surat (`letter-rejected`)
  * Untuk pengirim (`sender`, `originator`, `administrationSender`)
    * Pengirim: "TU penerima"
    * Penerima: `originator` + `sender` + "TU pengirim"
    * Teks: "Surat Anda ditolak"
* Menerima surat  (`letter-received`)
  * Untuk penerima (`recipient`)
    * Pengirim: "TU penerima"
    * Penerima: "Penerima surat"
    * Teks: "Ada surat baru dari <Pengirim Surat>"
  * Untuk pengirim (`sender`)
    * Pengirim: "TU penerima"
    * Penerima: `sender`
    * Teks: "Surat untuk <Penerima> sudah diterima"
* Menolak surat dalam pemeriksaan (`letter-review-declined`)
  * Untuk pembuat surat (`reviewers`)
    * Pengirim: `currentReviewer`
    * Penerima: `originator` + pemeriksa sebelumnya jika ada
    * Teks: "Surat Anda ditolak dalam pemeriksaan"
* Membuat surat (`letter-outgoing`)
  * Untuk pemeriksa surat (`firstReviewer`)
    * Pengirim: `originator`
    * Penerima: pemeriksa surat pertama
    * Teks: "Ada surat yang perlu diperiksa"
* Menyetujui surat dalam pemeriksaan (`letter-review-approved`)
  * Untuk pembuat surat (`originator`)
    * Pengirim: `currentReviewer`
    * Penerima: `originator`
    * Teks: "Surat Anda lolos dalam tahapan pemeriksaan"
  * Untuk pemeriksa surat berikutnya (`nextReviewer`)
    * Pengirim: `currentReviewer`
    * Penerima: pemeriksa berikutnya
    * Teks: "Ada surat yang perlu diperiksa"
* Menyetujui surat dalam pemeriksaan akhir (`letter-review-finally-approved`)
  * Untuk pembuat surat dan pemeriksa surat (`originator`, `reviewers`)
    * Pengirim: `sender`
    * Penerima: `originator` + semua pemeriksa surat yang bukan `sender`
    * Teks: "Surat Anda disetujui dan siap dikirim"
  * Untuk TU pengirim (`administration-sender`)
    * Pengirim: `sender`
    * Penerima: "TU pengirim"
    * Teks: "Ada surat yang perlu diperiksa"

##Disposisi
* Mengirim disposisi
    * Untuk pengirim disposisi
        * Pengirim: penulis disposisi
        * Penerima: penerima disposisi
        * Teks: "Disposisi Anda sudah dikirim"
    * Untuk penerima disposisi
        * Pengirim: penulis disposisi
        * Penerima: penerima disposisi
        * Teks: "Ada disposisi baru yang perlu dibaca"
* Menerima dan membaca disposisi
    * Untuk penerima disposisi
        * Pengirim: penulis disposisi
        * Penerima: penerima disposisi
        * Teks: "Ada disposisi baru yang perlu dibaca"
    * Untuk pengirim disposisi
        * Pengirim: penulis disposisi
        * Penerima: penerima disposisi
        * Teks: "Disposisi Anda sudah dibaca"
* Menolak disposisi
    * Untuk pengirim
        * Pengirim: penulis disposisi
        * Penerima: penerima disposisi
        * Teks: "Disposisi Anda ditolak"

##Buku Alamat
* Menambahkan kontak
    * Untuk pengirim kontak
        * Pengirim: pengguna yang menambahkan kontak
        * Penerima: pengguna yang kontaknya ditambahkan
        * Teks: "Kontak anda telah ditambahkan"
    * Untuk penerima kontak
        * Pengirim: pengguna yang menambahkan kontak
        * Penerima: pengguna yang kontaknya ditambahkan
        * Teks: "Ada yang ingin menambahkan Anda ke daftar kontak"
* Menolak tambah kontak
    * Untuk pengirim kontak
        * Pengirim: pengguna yang menambahkan kontak
        * Penerima: pengguna yang kontaknya ditambahkan
        * Teks: "Kontak anda ditolak untuk ditambahkan"

##Lini Masa
* Status anda dikomentari
* Status anda disukai
