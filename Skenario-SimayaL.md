- Master : Simaya Utama yang menjadi induk
- Lokal : Simaya Lokal yang ditautkan ke Master

###Skenario 1
**Sebuah instansi baru, misalnya instansi_A (belum pernah ada di Master) ingin bergabung sebagai Lokal_A.**

1. Di Master dibuatkan instansi_A (kosong, tanpa struktur) dan sebuah akun localadmin, misalnya admin_A, yang dikaitkan dengan instansi_A.
2. Di Master, dibuatkan kunci sambungan atas nama admin_A.
3. Lokal_A dideploy (dengan installationId), dibuatkan struktur instansi yang lengkap, user-user yang lengkap, berikut jabatannya pada struktur instansi.
4. Di Lokal_A, diajukan sambungan berdasarkan kunci dari admin_A. Disambungkan. Disinkronkan.
5. Seluruh data Master akan dibawa ke Lokal_A dan menimpa apa yang ada di Lokal_A, kecuali : 
   - user yang terkait dengan instansi_A (profile.organization != instansi_A), misal admin_A
   - jabatan yang terkait dengan instansi_A (organization != instansi_A)
   - instansi yang terkait dengan instansi_A (path != instansi_A & origin != installationId), misal, instansi_A yang kosong tanpa struktur
6. Data user, jabatan dan instansi yang terkait dengan instansi_A di Lokal_A akan dibawa ke Master dan menimpa apa yang ada di Master, selain itu diabaikan.
7. Sinkron selesai. Tertib.

###Skenario 2
**Sebuah instansi sudah ada di Master, misal instansi_B. Instansi ini sudah memiliki pengguna, struktur instansi berikut jabatannya dan ingin memisahkan diri sebagai Lokal_B.**

1. Pada basis data Master, koleksi user, jobTitle, dan organization diekspor dengan filter nama instansi_B. Lihat skrip.
2. Di Master, dibuatkan sebuah akun dengan role localadmin, misal admin_B. akun ini dibuat khusus untuk memanajemen sambungan.
3. Di Master, dibuatkan kunci sambungan atas nama admin_B di atas.
4. Lokal_B dideploy dengan installationId. user, jobTitle, dan organization dari Master diimpor ke basis data.
5. Skrip migrate-simaya-l.js dijalankan dengan installationId. Skrip ini akan menandai user, jobTitle, dan organization dengan 'origin:installationId', mengganti username dengan u+installationId:username.
6. Di Lokal_B, diajukan sambungan berdasarkan kunci dari admin_B. Disambungkan. Disinkronkan.
7. Seluruh data Master akan dibawa ke Lokal_B dan menimpa apa yang ada di Lokal_B, kecuali : 
   - user yang terkait dengan instansi_B (profile.organization != instansi_B), misal admin_B
   - jabatan yang terkait dengan instansi_B (organization != instansi_B)
   - instansi yang terkait dengan instansi_B (path != instansi_B & origin != installationId). Seluruh instansi_B di Master diabaikan.
8. Data user, jabatan dan instansi yang terkait dengan instansi_B di Lokal_B akan dibawa ke Master dan menimpa apa yang ada di Master, selain itu diabaikan.
9. Sinkron selesai. Tertib.

####Skrip ekspor
```
mongoexport -d simayamaster --collection user -q "{'profile.organization':{'\$regex':'^Kementerian Hukum dan Hak Asasi Manusia'}}" > user.kumham.json
mongoexport -d simayamaster --collection jobTitle -q "{organization:{'\$regex':'^Kementerian Hukum dan Hak Asasi Manusia'}} > jobtitle.kumham.json
mongoexport -d simayamaster --collection organization -q "{'path':{'\$regex':'^Kementerian Hukum dan Hak Asasi Manusia'}}" > org.kumham.json
```

###Skenario 3
**Sebuah sistem siMAYA milik instansi_C sudah berjalan dan berfungsi selama beberapa waktu, ingin bergabung dengan Master sebagai Lokal_C. sistem siMAYA milik instansi_C ini sudah memiliki pengguna, struktur instansi berikut jabatannya.**

1. Di Master, dibuatkan instansi_C (kosong, tanpa struktur) berikut user localadmin-nya, misal admin_C.
2. Di Master, dibuatkan kunci sambungan atas nama admin_C.
3. Peladen Lokal_C dijalankan ulang dengan installationId.
4. Skrip migrate-simaya-l.js dijalankan dengan installationId. Skrip ini akan menandai user, jobTitle, dan organization dengan 'origin:installationId', mengganti username dengan u+installationId:username.
5. Di Lokal_C, diajukan sambungan berdasarkan kunci dari admin_C. Disambungkan. Disinkronkan.
6. Seluruh data Master akan dibawa ke Lokal_C dan menimpa apa yang ada di Lokal_C, kecuali : 
   - user yang terkait dengan instansi_C (profile.organization != instansi_C), misal admin_C
   - jabatan yang terkait dengan instansi_C (organization != instansi_C)
   - instansi yang terkait dengan instansi_C (path != instansi_B & origin != installationId). Seluruh instansi_C di Master diabaikan.
7. Data user, jabatan dan instansi yang terkait dengan instansi_C di Lokal_C akan dibawa ke Master dan menimpa apa yang ada di Master, selain itu diabaikan.
8. Sinkron selesai. Tertib.



