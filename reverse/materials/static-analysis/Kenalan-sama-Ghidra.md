# Kenalan sama Ghidra

mau pakai alasan apapun , kita tetap harus memahami fitur fitur yang tersedia di ghidra. mungkin untuk awal awal hanya mengandalkan jendela decompile dan Symbol Tree sudah cukup.
tapi seiring bertambahnya tingkat kesulitan reverse, fitur fitur tersebut tidak bisa di abaikan!.

## tampilan saat membuka file 
<p><img width="959" height="599" alt="image" src="https://github.com/user-attachments/assets/0acfc98a-b804-4aa5-ab56-0b81f085c730" />
</p>

pertama mulai dari kiri atas
### Program Trees
<p align="center"><img width="146" height="244" alt="image" src="https://github.com/user-attachments/assets/ebcf40a2-eba6-4ed0-810e-600465986e39" />
</p>
berisi _section_ / bagian bagian keseluruhan program. singkatnya program itu memiliki _section_ seperti .rodata, .data , .text, dan banyak lagi. tiap section menyimpan hal yang berbeda. misal _section_ .text menyimpan informasi instruksi kode yang akan di eksekusi program. section lain seperti .data digunakan untuk menyimpan variabel yang valuenya bisa
berubah ubah selama runtime  

kamu bisa menggunakan jendela Program Trees untuk mencari value suatu pointer atau variabel di .rodata, biasanya berisi flag, atau flag terenkripsi dalam bentuk bytes.


### Symbol Tree
<p align="center"><img width="190" height="242" alt="image" src="https://github.com/user-attachments/assets/62052420-99d5-4523-bbae-04c849862d21" />
</p>
ini lah yang paling sering digunakan! . pada jendela Symbol tree terdapat satu pilihan bernama Function. yang akan menampilkan seluruh fungsi yang ada di program ini. bahkan fungsi yang tidak di panggil atau tidak memiliki nama sekalipun akan tetap terdaftar di pilihan ini!

selain Function, kamu juga bisa melihat isi folder lain di import , export, class, label dan namespaces. tidak semua perlu digunakan saat menganalisis sebuah file biner. tapi jika diperlukan mereka akan jadi tempat yang bisa memberikan informasi berguna.

### Listing
<p align="center"><img width="530" height="527" alt="image" src="https://github.com/user-attachments/assets/c000dddb-7bbe-4789-9fa8-3d19e3355f3e" />
</p>
fungsi utama jendela Listing ini adalah menampilkan kode _Assembly_ dari program yang  di analisis oleh _ghidra_. kode assembly adalah bahasa pemrograman yang sangat dekat dengan mesin. cukup sulit mempelajarinya di awal jadi untuk sekarang bisa di abaikan. 

tapi jendela ini memiliki banyak fitur selain menampilkan assembly!.

Jendela Listing memiliki fitur XREF (Cross-Reference), yaitu fitur melacak dimana suatu strings, fungsi atau variabel serta pointer digunakan. umumnya data seperti tadi disimpan di .rodata karena bersifat konstan , lalu alamat mereka di gunakan oleh program .text jika perlu

<p align="center"><img width="712" height="521" alt="image" src="https://github.com/user-attachments/assets/9a17e287-67de-4fb7-8baa-f5e11b2fb79b" />
</p>

perhatikan, aku membuka section .rodata dan pada section tersebut banyak strings yang tersimpan. bahkan flag. lalu lihat di kotak merah. terdapat teks XREF dan 4 alamat memori dari instruksi yang menggunakan string ini. Selama runtime program . mudahnya begitu.  

>[!NOTE]
>ketika membuka section dari jendela program trees, isi section tersebut akan ditampilkan di jendela listing. coba saja

selain itu, jendela ini bisa digunakan untuk membelokkan alur program secara paksa (patching) , mengambil data per byte. dan masih banyak lagi.



### decompile main
<p align="center"><img width="547" height="364" alt="image" src="https://github.com/user-attachments/assets/98c7be46-ea85-4a9a-9af8-34e73cefbe3d" />
</p>
ini adalah jendela yang cukup sederhana dibanding kan yang lain. jendela ini memiliki fungsi utama menampilkan source code hasil decompiler ghidra. 

perhatikan bahwa di code hasil decompiler , warna teksnya berbeda beda tergantung definisinya.
misal ungu adalah warna untuk sebuah fungsi. atau kuning adalah warna variabel atau pointer yang kemungkinan nilainya berubah ubah. dan seterusnya. 


>[!NOTE]
>kode di jendela decompile tidak bisa di edit ya.


