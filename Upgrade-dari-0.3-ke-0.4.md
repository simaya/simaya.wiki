# Tahapan

```sh
$ cd simaya-src
$ wget https://github.com/simaya/simaya/archive/master.zip 
$ unzip master.zip
$ rm -rf node_modules
$ npm install -d
$ DB=simayamaster HOST=<jikaperlu> node tools/migrate-first-disposition.js
$ DB=simayamaster HOST=<jikaperlu> node tools/migrate-incoming-agenda.js
$ DB=simayamaster HOST=<jikaperlu> node tools/migrate-receiving-date.js
$ DB=simayamaster HOST=<jikaperlu> node tools/migrate-letter-date.js
$ DB=simayamaster HOST=<jikaperlu> node tools/migrate-letter-date-2.js
$ DB=simayamaster HOST=<jikaperlu> node tools/migrate-simaya-l.js
$ DB=simayamaster HOST=<jikaperlu> node tools/migrate-nip-id.js
$ DB=simayamaster HOST=<jikaperlu> node nodes/worker.js
$ npm start
```

Catatan : 
* migrate-letter-date.js < Migrasi data agar pencarian tanggal bisa dilakukan
* migrate-letter-date-2.js < Catatan tanggal disimpan sebagai string, data lama harus dimigrasi.
* worker.js < Memindahkan induk instansi
* migrate-nip-id.js < Konversi NIP ke string