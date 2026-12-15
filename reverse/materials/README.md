# README first!

Materi di sini akan membahas beberapa fundamental dari teknik `Reverse Engineering`. 

>[!IMPORTANT]
>pengetahuan minimal untuk melakukan reverse engineering:
>pernah membaca/ paham sintaks dasar bahasa pemrograman C. (minimal python)
>
>link belajar bahasa C : [yt: wadyo](https://youtube.com/playlist?list=PL_WqY3fIZzPnSVKBbO6HFz0nNsnrSUl73&si=jsREd_P0Qn6g9jXJ)

## Daftar isi
- [Apa itu Reverse Engineering?](#apa-itu-reverse-engineering?)
- [Program](#program)
- [Compile!](#Compile)
- [Decompile!](#Decompile)


## Apa itu Reverse Engineering?

Pernah dengar istilah `virus`? atau `file.exe`? jika virus dan file.exe tersebut dibuat oleh engineer , maka reverse engineering adalah teknik yang membongkarnya. yap benar 
ini adalah teknik yang digunakan untuk menganalisis suatu virus,file biner, aplikasi dan banyak lagi!. terpakai juga di CTF tentunya.

okkkey back to the main topic

Reverse engineering (`rekayasa balik`) adalah teknik **membongkar** suatu sistem atau program tanpa memiliki akses ke _source code_ program tersebut untuk memahami bagaimana program tersebut bisa bekerja. 

umumnya seseorang akan menulis kode lalu melakukan kompilasi agar kode tersebut berubah menjadi program _executable_ dan dapat di jalankan di sistem operasi. 
namun `Reverse Engineering` melakukan sebaliknya. tidak menulis kode tapi membongkar file program untuk mendapatkan kode tersebut dan memahami bagaimana program tersebut bekerja.
<p align="center"><img width="709" height="334" alt="image" src="https://github.com/user-attachments/assets/834896f1-afda-4260-a8e2-c92fdd0acb00" /></p>

- compiler : adalah sebuah program yang merubah source code (bahasa pemrograman) seperti C, C++ dsb menjadi file biner yang dibaca oleh sistem operasi sebagai instruksi / perintah. alur: (bahasa pemrograman -> compiler -> file biner)

- decompiler : literally kebalikan dari compiler, sebuah program yang membaca dan membongkar file biner dan menulis ulang instruksi nya dalam bentuk source code (bahasa pemrograman). alur: (file biner -> decompiler -> bahasa pemrograman / serupa)


jadi untuk bisa melakukan reverse engineering, kita harus belajar menggunakan `decompiler` itu.


tapi program sendiri itu apa ?

## Program
Program, adalah perangkat lunak yang bisa di jalankan (_executable_) di sistem operasi , dan di buat dari _source code_ terkompilasi. Biasanya program terkompilasi memiliki nama dengan ekstensi / format `.exe` atau `.elf`. 

Di `windows` , program bisa di jalankan dengan **klik kiri 2 kali.**

Sedangkan untuk menjalankan program di `linux` , ketik `./` + `nama_program`, contoh:

```
./file.elf
```
biasanya file _executable_ di linux tidak menampilkan ekstensi nya jadi lebih sering perintahnya begini:
```
./file
```
(tanpa .elf)

contoh di linux:
<p align="center"><img width="272" height="51" alt="image" src="https://github.com/user-attachments/assets/f4198add-d77a-440d-a518-4eac2a259c1d" />
</p>

foto tersebut adalah contoh program file `.elf` , untuk linux. 

tapi apakah bentuknya hanya selalu `.elf` atau `.exe`? tidak juga, program juga berbentuk `.apk , .bin` dan banyak lagi!. 

tapi untuk saat ini pembahasan hanya akan fokus ke program file `.elf` dulu yang cenderung sederhana dan lebih mudah untuk di pelajari sebagai awal mengenal teknik `Reverse Engineering`. 

## Compile
disini peranmu adalah `Engineer` nya!, membangun file biner yang bisa di eksekusi oleh sistem operasi.

sebelum melakukan decompile / membongkar file biner, kita harus terbiasa dulu menggunakan file biner. mari gunakan linux sebagai tempat latihan dan bahasa pemrograman C sebagai source code nya. 

code:
```C
#include <stdio.h>

int main(){
    /*flag: THPCTF{decompiling_is_fun!}*/
    printf("hello world!\n");

    return 0;
}

int flag(){
    printf("THPCTF{decompiling_is_fun!}");
}
 ```


Di WSL mu, buat file bernama `hello.c`, salin kode di atas dan tempel di dalam file `hello.c` mu.

lalu lakukan perintah compile menggunakan gcc :

```
gcc hello.c -o hello
```
itu artinya compile file `hello.c` menjadi file biner dengan nama `hello`

pastikan tidak ada error dan file hello ada di folder kerja sekarang.

lalu coba jalankan file tersebut dengan mengetik `./hello`

## Decompile
kali ini peranmu berubah menjadi `Reverse Engineer` yang akan membongkar file biner milik Engineer.

Untuk mencoba melakukan Reverse engineering kita butuh `TOOLS` yang sering disebut sebagai `Decompiler`. tools ini bisa membongkar suatu program biner seperti `.exe/.elf` 
dan menulis ulang source code sesuai instruksi biner nya!.

Tools yang sangat ku sarankan adalah :
- Ghidra (Recomended) aku pakai ini
- Ida Free

untuk cara instalasi tools bisa cari tutorial di youtube dan gunakan AI untuk membantu mengatasi masalah saat proses instalasi.


>[!NOTE]
>jika ghidra yang digunakan adalah ghidra windows, salin file hello ke folder windows terlebih dahulu. karena ghidra windows biasanya tidak mendeteksi folder wsl.


setelahnya import file tersebut ke ghidra, gunakan _shortcut_ `i` atau klik `file` di kiri atas lalu `import file`
<p align="center"><img width="962" height="599" alt="image" src="https://github.com/user-attachments/assets/ad89a837-03ec-414e-931c-f098cdbb4e23" />
</p>

setelah file ter import pastikan nama file tersedia di halaman utama atau di daftar file ghidra. klik kiri dua kali nama file tersebut untuk memulai analisis jika ada menu popup klik `yes` lalu klik `analyze`. Setelahnya, ghidra secara otomatis akan mulai membongkar file tersebut dan menulis ulang source code dari program.

setelah proses analisis selesai, hal pertama yang perlu di periksa adalah `function` , menu nya ada di jendela sebelah kiri bernama `Symbol Tree`. 

kenapa harus memeriksa fungsi? karena untuk mempelajari alur program , kita perlu tahu fungsi utama (`main function`) dari program itu. dan mencari main function bisa di lakukan dengan memeriksa daftar fungsi yang terdeteksi oleh jendela function.

<p align="center"><img width="921" height="361" alt="image" src="https://github.com/user-attachments/assets/fb2c53d1-dc83-4489-93fc-a23d3b9d9474" />
</p>
tenang saja tidak semua fitur disini harus dipahami sekali jalan, cukup lihat jendela paling kanan dan paling kiri. di paling kanan yang lebar itu adalah jendela `decompiler` , yaitu tempat ghidra menulis ulang source code nya.

lalu di paling kiri ada jendela kecil , lihat yang namanya `Symbol tree` . Ini adalah tempat ghidra meletakkan nama fungsi yang ia ketahui dari program!.

untuk melihat source code coba klik nama `main` di jendela `Symbol tree`. itu akan menyuruh ghidra menampilkan source code dari fungsi main!

umumnya , nama fungsi utama dari suatu file biner adalah `main`. maka apapun yang dilakukan program saat di eksekusi, kodenya ada di main dan turunannya/ fungsi yang di panggil di main

terlihat di jendela decompiler, fungsi main hanya mencetak string "hello world" saja. tidak ada yang mencurigakan. jika demikian , maka kita perlu memeriksa fungsi fungsi lain. 

Namun perhatikan bahwa ada fungsi dengan nama `flag` , ini tidak alami ada pada program biner. untuk memeriksa fungsi tersebut klik kiri nama fungsinya dan source code akan muncul di jendela decompiler (jendela yang paling kanan).

<p align="center"><img width="954" height="392" alt="image" src="https://github.com/user-attachments/assets/b0e2aa46-5fd7-4893-b673-744ace6d32a0" />
</p>

letsgoo! flag berhasil di temukan : `THPCTF{decompiling_is_fun!}` 

tapi kenapa flag ini tidak muncul saat program di jalankan? jawabannya sederhana. flag ada di fungsi flag() dan fungsi itu hanya ada, tidak di panggil. 


mampu mendekompilasi program biner menggunakan decompiler seperti ghidra adalah skill minimal yang harus dimiliki di awal belajar Reverse engineering!

yang baru saja kita praktikan tadi adalah `Static Analysis` menggunakan ghidra! semakin banyak pengetahuan mengenai sintaks bahasa C , melakukan Static analysis akan menjadi semakin mudah! materi selanjutnya [static-analysis](static-analysis)
