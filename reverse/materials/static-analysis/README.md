# Static Analysis with GHIDRA

>[!NOTE]
>pastikan sudah familiar dengan sintaks bahasa C.
>
>source code tidak dibagikan , jadi tidak bisa curang! haha

## tujuan nya
memahami sintaks validasi di program yang di kompilasi dari bahasa C untuk bypass login.

## Daftar isi

## Static Analysis
jadi apa itu Static Analysis? 

sesuai namanya , jika di bahasa indonesiakan artinya adalah analisis statis. teknik menganalisis suatu file biner/ program tanpa menjalankannya untuk mendapatkan informasi
seperti : perilaku di balik layar, informasi sensitif, fungsi tersembunyi dan lain lain. kita sudah melakukannya pada file `hello` di awal. dan ini adalah versi hello level 2 
nya haha

kenapa kita harus melakukan Static Analysis saat sedang melakukan Reverse engineering ?

dalam konteks melakukan eksploitasi / menyerang sesuatu, informasi adalah emas. tiap informasi yang kita dapatkan sama dengan 1 langkah menuju exploit berhasil.

<p align="center"><img width="678" height="313" alt="image" src="https://github.com/user-attachments/assets/7d0ce081-1ce5-4511-bea8-70e3c95d7429" />
</p>

hem terlihat sepele ya? bagaimana jika dibuat detail sesuai dengan data asli?
<p align="center"><img width="799" height="315" alt="image" src="https://github.com/user-attachments/assets/fb4c19f5-3191-4534-9790-4ec6cb91d10d" />
</p>

sebelum memulai analisis , kita minimal harus memahami beberapa fungsi standart input output bahasa C 

___
fungsi input:
- gets() : menerima input tanpa batas hingga newline (\n)
- fgets() : menerima input dengan batasan byte x 
- read() : membaca sesuatu hingga byte x

fungsi Output:
- printf() : mencetak sesuatu dengan format tertentu
- puts() : mencetak sesuatu 

fungsi Compare (biasanya digunakan untuk validasi):
- strcmp() : membandingkan nilai dari dua string . mengembalikan nilai boolean. 

pola validasi:
- If else + strcmp
- case
- for i + if else (biasanya muncul pada validasi per byte)
___

contoh (potongan kode mungkin ngga valid, hanya contoh):
```C
valid = strcmp(input,"secr4t_p4ssw0rd");
if (valid) {
  printf(flag);
}
``` 

pertama coba download file [ini](hello-login) dan coba jalankan di linux!

<p align="center"><img width="323" height="122" alt="image" src="https://github.com/user-attachments/assets/d1ae0b4b-4624-4e1f-8e31-abc0d1226864" />
</p>

nah saat di jalankan program ini mencetak beberapa string, lalu meminta password, karena aku tidak tahu passwordnya , input random langsung di tolak dan program berhenti
itu disebut perilaku permukaan (`surface behavior`). 

nah karena input ku sempat di tolak, ada kemungkinan bahwa program memiliki sistem validasi yang mengizinkan input tertentu 
untuk melakukan login.

setidaknya itu yang bisa ku ketahui dari menganalisis perilaku permukaannya, tetap saja kita tidak tau apa passwordnya. disinilah `static analysis` akan membantu.

import file itu ke ghidra lalu periksa daftar fungsi nya di **Symbol Tree**
<p align="center"><img width="932" height="574" alt="image" src="https://github.com/user-attachments/assets/9fe46f61-b7e8-4968-ac6d-09499c5c7f95" />
</p>
seperti sebelumnya, abaikan dulu semua fitur dan tombol tombol nya, cukup fokus pada jendela di kanan dan kiri, pertama periksa jendela Symbol Tree dan klik function untuk 
melihat daftar fungsi yang berhasil di baca oleh Ghidra. pergi ke main function untuk melihat kode utama program !

dan yap , kodenya terlihat sangat kompleks bukan? tapi tenang saja , seperti sebelumnya. dimana ada login disitu ada if else. tidak selalu benar tapi biasanya begitu haha. 
perhatikan if else kedua. terlihat fungsi main memanggil fungsi lain yang mencurigakan.

`check_password()`? kemungkinan validasi utama dilakukan di fungsi ini , karena kembalian fungsi nya berupa boolean dan menjadi indikator berhasil login atau tidak!.

<p align="center"><img width="959" height="348" alt="image" src="https://github.com/user-attachments/assets/760c267d-3f88-40cc-9031-b800b2aad810" />
</p>
dan! ya! input di bandingkan dengan sebuah string menggunakan fungsi strcmp. string tersebut merupakan flag!. tapi tujuan utama kita tidak hanya flag. tapi juga login. mari 
coba buktikan apakah password itu valid.

flag & password: `THPCTF{Leak_password_success!}`

<p align="center"><img width="395" height="133" alt="image" src="https://github.com/user-attachments/assets/6af8aad6-6d76-472e-94cd-bd62ccaca23c" />
</p>

welldone, static analysis to bypass login berhasil!
