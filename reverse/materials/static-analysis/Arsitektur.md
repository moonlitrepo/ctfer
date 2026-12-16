# Arsitektur 
jadi, apa itu arsitektur? sederhananya arsitektur adalah `bahasa instruksi mesin` yang dipahami
oleh `processor` / `cpu` perangkat.

sebenarnya arsitektur itu ada banyak. namun tidak semua yang perlu di pelajari. pada materi ini arsitektur yang di singgung adalah:
- x86 (32 dan 64 bit)
- ARM (32 dan 64 bit)

**Kenapa ada lebih dari satu arsitektur?**
program itu berjalan langsung di processor , dan ada instruksi yang sederhana hingga kompleks. processor selalu ingin instruksi yang efisien. maka dibuatlah berbagai arsitektur yang hemat daya (ARM), atau fokus dalam performa(x86).

<p align="center"><img width="726" height="379" alt="image" src="https://github.com/user-attachments/assets/70ee2d3f-857e-400d-8d1e-423848bd2486" />
</p>

kedua kelebihan itu sulit didapatkan dalam satu arsitektur!

## apa perbedaannya
selain kemampuan nya, perbedaan utama tentu dalam sintaks bahasa Assembly nya. penamaan Register, serta peraturan internal nya dalam pengolahan data. ini penting dipelajari untuk melakukan reverse engineering tingkat Assembly nanti.

## Info umum
sebenarnya file biner itu isinya hanya berupa angka biner 0 dan 1, dan angka angka tersebut membentu pola yang dapat dipahami komputer sebagai instruksi. 

kode untuk percobaan, simpan dengan nama hello.c:
```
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
lakukan kompilasi pakai `gcc` 
```
gcc hello.c -o hello-64
```
lalu kompilasi untuk 32 bit
```
gcc -m32 hello.c -o hello-32
```

Identifikasi arsitektur suatu file biner bisa dilakukan dengan menggunakan perintah linux : `file`
```
file <nama-file-biner>
```

## x86
arsitektur ini PALING banyak di temui di dunia reverse engineering tingkat mudah hingga sulit. dan ada dua jenis yang digunakan yaitu 32 bit: `x86-32` dan 64 bit: `x86-64`

coba lakukan identifikasi menggunakan perintah file pada kedua program tadi:

<p align="center"><img width="953" height="184" alt="image" src="https://github.com/user-attachments/assets/4b99847d-a5e5-4cc6-91f9-0a179adce231" />
</p>
perbedaannya terlihat di metadatanya.

