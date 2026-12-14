# README first!

Materials di reverse ini akan membahas beberapa dasar dan fundamental dari teknik `Reverse Engineering`. 

>[!NOTE]
>mungkin pembahasan materi disini akan lebih fokus ke konsep dasar.

## Daftar isi
- [Apa itu Reverse Engineering?](#apa-itu-reverse-engineering?)
- [Program](#program)
- [Decompiling!](#decompiling)


## Apa itu Reverse Engineering?

Reverse engineering  (`rekayasa balik`) adalah teknik **membongkar** suatu sistem atau program tanpa memiliki akses ke _source code_ program tersebut. 

umumnya seseorang akan menulis kode lalu melakukan kompilasi agar kode tersebut berubah menjadi program _executable_ dan dapat di jalankan di sistem operasi. 
namun `Reverse Engineering` melakukan sebaliknya. tidak menulis kode tapi membongkar file program untuk mendapatkan kode tersebut dan memahami bagaimana program tersebut bekerja.
<p align="center"><img width="709" height="334" alt="image" src="https://github.com/user-attachments/assets/834896f1-afda-4260-a8e2-c92fdd0acb00" /></p>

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


## Decompiling!

Untuk mencoba melakukan Reverse engineering kita butuh `TOOLS` yang sering disebut sebagai `Decompiler`. tools ini bisa membongkar suatu program biner seperti `.exe/.elf` 
dan menulis ulang source code sesuai instruksi biner nya!.

Tools yang sangat ku sarankan adalah :
- Ghidra (Recomended) aku pakai ini
- Ida Free

untuk cara instalasi tools bisa cari tutorial di youtube atau gunakan AI untuk membantu mengatasi masalah saat proses instalasi.

setelah ghidra terpasang dan bisa di jalankan dengan baik, sekarang coba download program biner ini  

file : []()

lalu import file tersebut ke ghidra, gunakan _shortcut_ `i` atau klik `file/import file`
<p align="center"><img width="962" height="599" alt="image" src="https://github.com/user-attachments/assets/ad89a837-03ec-414e-931c-f098cdbb4e23" />
</p>

setelah file ter import pastikan nama file tersedia di halaman utama atau di daftar file ghidra. klik kiri dua kali nama file tersebut untuk memulai analisis jika ada menu popup klik `yes` lalu klik `analyze`. Setelahnya, ghidra secara otomatis akan mulai membongkar file tersebut dan menulis ulang source code dari program.

setelah proses analisis selesai, hal pertama yang perlu di periksa adalah `function` , menu nya ada di jendela sebelah kiri bernama `Symbol Tree`. 

kenapa harus memeriksa fungsi? karena untuk mempelajari alur program , kita perlu tahu fungsi utama (`main function`) dari program itu. dan mencari main function bisa di lakukan dengan memeriksa daftar fungsi yang terdeteksi oleh jendela function.

<p align="center"><img width="921" height="361" alt="image" src="https://github.com/user-attachments/assets/fb2c53d1-dc83-4489-93fc-a23d3b9d9474" />
</p>
disini aku berhasil menemukan fungsi utama program , umumnya bernama `main`. alur nya pun terlihat jelas dimana fungsi utama progam ini adalah hanya mencetak string "hello world" saja , dan program di tulis menggunakan bahasa C. tidak ada yang mencurigakan. jika demikian , maka kita perlu memeriksa fungsi fungsi lain. 

Namun perhatikan bahwa ada fungsi dengan nama `flag` , ini tidak alami ada pada program biner. untuk memeriksa fungsi tersebut klik kiri nama fungsinya dan source code akan muncul di jendela decompiler (jendela yang paling kanan).

<p align="center"><img width="954" height="392" alt="image" src="https://github.com/user-attachments/assets/b0e2aa46-5fd7-4893-b673-744ace6d32a0" />
</p>

letsgoo! flag berhasil di temukan : `THPCTF{decompiling_is_fun!}` ternyata program ini memiliki fungsi yang akan mencetak flag, namun fungsi tersebut tidak pernah di panggil di fungsi main / alur program asli. namun berkat teknik reverse engineering kita bisa mengetahui fungsi tersebut dan membaca isinya.

mampu mendekompilasi program biner menggunakan decompiler seperti ghidra adalah skill minimal yang harus dimiliki di awal belajar Reverse engineering. jadi untuk pemanasan lagi coba reverse file ini dengan mendecompile nya menggunakan ghidra seperti cara pertama tadi!

file : []()


Good luck!


