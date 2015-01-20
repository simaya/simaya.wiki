Master : Simaya Utama yang menjadi induk
Lokal : Simaya Lokal yang ditautkan ke Master

### Skenario 1
1. Sebuah instansi baru, (misal,A, belum pernah ada di Master) ingin bergabung sebagai Lokal.
2. Lokal A dideploy (dengan installationId), dibuatkan struktur instansi yang lengkap, user-user yang lengkap, berikut jabatannya pada struktur instansi.
3. Di Master dibuatkan instansi A (kosong, tanpa struktur) dan sebuah akun localadmin (misal, admin.A) yang dikaitkan dengan instansi A.
4. Di Master, dibuatkan kunci sambungan atas nama admin.A
5. Di Lokal A, diajukan sambungan berdasarkan kunci dari admin.A. Disambungkan. Disinkronkan.
6. Seluruh data Master akan dibawa ke Lokal dan menimpa apa yang ada di Lokal, kecuali : 

- user yang terkait dengan instansi A (profile.organization != instansiA), misal admin.A
- jabatan yang terkait dengan instansi A (organization != instansiA)
- instansi yang terkait dengan instansi A (path != instansiA & origin != installationId), misal, instansi A yang kosong tanpa struktur

7. Seluruh data Lokal akan dibawa ke Master dan menimpa apa yang ada di Master, tanpa terkecuali.
8. Sinkron selesai. Tertib.

### Skenario 2
- Sebuah instansi yang sudah ada di Master, misal instansiB. Instansi ini sudah memiliki pengguna, struktur instansi berikut jabatannya. Ingin memisahkan diri sebagai Lokal B.
- Pada basis data Master, koleksi user, jobTitle, dan organization diekspor dengan filter nama instansiB.
contoh : 
```
mongoexport -d simayamaster --collection user -q "{'profile.organization':{'\$regex':'^Kementerian Hukum dan Hak Asasi Manusia'}}" > user.kumham.json
mongoexport -d simayamaster --collection jobTitle -q "{organization:{'\$regex':'^Kementerian Hukum dan Hak Asasi Manusia'}} > jobtitle.kumham.json
mongoexport -d simayamaster --collection organization -q "{'path':{'\$regex':'^Kementerian Hukum dan Hak Asasi Manusia'}}" > org.kumham.json
```
- Lokal B dideploy dengan installationId. user, jobTitle, dan organization dari Master diimpor ke basis data.
- Skrip migrate-simaya-l.js dijalankan. Menandai user, jobTitle, dan organization dengan 'origin:installationId', mengganti username dengan u+installationId:username.
- Di Master, dibuatkan kunci sambungan atas nama admin.B (akun localadmin untuk instansiB)
- Di Lokal B, diajukan sambungan berdasarkan kunci dari admin.B. Disambungkan. Disinkronkan.
- Seluruh data Master akan dibawa ke Lokal dan menimpa apa yang ada di Lokal, kecuali : 
1. user yang terkait dengan instansi B (profile.organization != instansiB), misal admin.B
2. jabatan yang terkait dengan instansi B (organization != instansiB)
3. instansi yang terkait dengan instansi B (path != instansiB & origin != installationId). Seluruh instansi B di Master diabaikan.
- Seluruh data Lokal akan dibawa ke Master dan menimpa apa yang ada di Master, tanpa terkecuali.
- Sinkron selesai. Tertib.