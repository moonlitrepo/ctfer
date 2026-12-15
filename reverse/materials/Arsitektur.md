# Arsitektur 
jadi, apa itu arsitektur? sederhananya arsitektur adalah `bahasa instruksi mesin` yang dipahami
oleh `processor` / `cpu` perangkat.

jadi , arsitektur itu ada banyak. namun tidak semua yang perlu di pelajari. pada materi ini arsitektur yang di singgung adalah
- x86 (32 dan 64 bit)
- ARM (32 dan 64 bit)

**Kenapa ada lebih dari satu arsitektur?**
program itu berjalan langsung di processor , dan ada instruksi yang sederhana hingga kompleks. processor selalu ingin instruksi yang efisien. maka dibuatlah berbagai arsitektur yang hemat daya (ARM), atau fokus dalam performa(x86).

kedua kelebihan itu sulit didapatkan dalam satu arsitektur!

## apa perbedaannya
selain kemampuan nya, perbedaan utama tentu dalam sintaks bahasa Assembly nya. penamaan Register, serta peraturan internal nya dalam pengolahan data. ini penting dipelajari untuk melakukan reverse engineering tingkat Assembly nanti.

## Info umum
Program itu adalah beberapa data biner 0 dan 1 yang membentuk instruksi kepada perangkat kita (laptop,pc,dll) untuk melakukan sesuatu. dan seiring berjalannya waktu program itu juga mengalami peningkatan (update)

kode untuk bahan kompilasi:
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


Identifikasi arsitektur suatu file biner bisa dilakukan dengan menggunakan perintah linux : `file`
```
file <nama-file-biner>
```

## x86
arsitektur ini PALING banyak di temui di dunia reverse engineering tingkat mudah hingga sulit. karena mudah di buat ia jadi arsitektur favorit para pembuat challenge kategori ini. jadi penting untuk memahami setidaknya dasar dasar nya.
