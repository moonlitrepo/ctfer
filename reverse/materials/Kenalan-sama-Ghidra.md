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


### Symbol Tree
<p align="center"><img width="190" height="242" alt="image" src="https://github.com/user-attachments/assets/62052420-99d5-4523-bbae-04c849862d21" />
</p>
ini lah yang paling sering digunakan! . pada jendela Symbol tree terdapat satu pilihan bernama Function. yang akan menampilkan seluruh fungsi yang ada di program ini. bahkan fungsi yang tidak di panggil atau tidak memiliki nama sekalipun akan tetap terdaftar di pilihan ini!

### listing
<p align="center"><img width="530" height="527" alt="image" src="https://github.com/user-attachments/assets/c000dddb-7bbe-4789-9fa8-3d19e3355f3e" />
</p>
jendela ini akan sangat berguna untuk membantu analisis kedepannya. banyak fitur yang tersedia di jendela ini seperti mencari strings dan fungsi apapun via xref.  mencari instruksi spesifik. melakukan patching (membelokkan alur program secara paksa), mengambil data per byte, menyalin data baik per byte, per word, dan lain lain. 

OH iya fungsi utama dari jendela listing adalah menampilkan kode Assembly dari program! Assembly termasuk salah satu bahasa pemrograman tersulit di dunia lo. tapi tenang saja sebenarnya tidak sesulit itu, hanya saja butuh banyak fundamental yang harus dipahami sebelum mulai mempelajari assembly. dan kabar baiknya pada static analysis jarang 
mengandalkan assembly karena membaca code decompiler jauh lebih cepat dan efisien!

dan inilah jendela yang menampilkan hasil decompiler
### decompile main
<p align="center"><img width="547" height="364" alt="image" src="https://github.com/user-attachments/assets/98c7be46-ea85-4a9a-9af8-34e73cefbe3d" />
</p>
ini adalah jendela yang cukup sederhana dibanding kan yang lain. jendela ini memiliki fungsi utama menampilkan source code hasil decompiler ghidra.   


>[!NOTE]
>kode di jendela decompile tidak bisa di edit ya.


