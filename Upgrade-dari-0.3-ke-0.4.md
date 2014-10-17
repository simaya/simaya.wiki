# Tahapan

```sh
$ cd simaya-src
$ wget https://github.com/simaya/simaya/archive/master.zip 
$ unzip master.zip
$ rm -rf node_modules
$ npm install -d
$ DB=simayamaster HOST=<jikaperlu> node tools/migrate-letter-date.js
$ DB=simayamaster HOST=<jikaperlu> node tools/migrate-letter-date-2.js
$ npm start
```