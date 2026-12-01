# picoCTF2023-timer.md

## deskripsi
You will find the flag after analysing this apk Download [here]()

## Information Gathering
setelah mengunduh file terlampir, analisis di awali dengan memeriksa metadata file untuk verifikasi.
```
┌[rotalactf]-[LAPTOP-6QMID52F]-(timer-apk)
└> file timer.apk
timer.apk: Android package (APK), with zipflinger virtual entry, with APK Signing Block
```
terverifikasi bahwa file `timer.apk` ini adalah sebuah file `Android package`. 

Android package sendiri memiliki struktur yang mirip dengan zip sehingga bisa di ekstrak dengan _command_ `unzip`. langkah awal eksploitasi bisa di awali dengan
membongkar file ini dan mencari string flag jika ada. 


## langkah eksploitasi: ekstrak file
Untuk mengekstrak nya aku menggunakan sintaks `unzip -d timer_extracted` dimana flag `-d` adalah tanda bahwa hasil ekstrak akan diletakkan di folder baru bernama `timer_extracted`. ini ku lakukan karena biasanya isian file apk cukup banyak dan penempatan hasil ekstrak di dalam folder dilakukan agar file tidak berceceran dimana mana.


```
┌[rotalactf]-[LAPTOP-6QMID52F]-(timer-apk)
└> unzip timer.apk -d extracted
Archive:  timer.apk
  inflating: extracted/META-INF/com/android/build/gradle/app-metadata.properties
  inflating: extracted/classes3.dex
  inflating: extracted/classes2.dex
  inflating: extracted/AndroidManifest.xml
......................
```

total file dari apk tadi adalah `8` file:
```
AndroidManifest.xml  META-INF  classes.dex  classes2.dex  classes3.dex  kotlin  res  resources.arsc
```
untuk pencarian cepat aku coba lakukan grep format flag untuk memeriksa apakah ada flag yang tertulis hardcoded di apk ini. sintaks yang digunakan adalah
`grep -rwi <formatflag>`
flag `-rwi` adalah tanda untuk mencari string secara rekursif perkata dan mengabaikan case
```
┌[rotalactf]-[LAPTOP-6QMID52F]-(timer-apk)
└> grep -rwi picoctf
grep: extracted/classes3.dex: binary file matches
```
ditemukan ada string picoctf di `extracted/classes3.dex`. aku akan melakukan strings grep lagi untuk memastikan

<p align="center"><img width="374" height="47" alt="image" src="https://github.com/user-attachments/assets/bd315265-2bcd-42e0-b742-9883b94936b8" /></p>

flag berhasil didapatkan
flag : `picoCTF{t1m3r_r3v3rs3d_succ355fully_17496}`

## kesimpulan
file apk pada dasarnya memiliki struktur zip. cukup kompleks untuk dijelaskan namun sifat ini membuat apk memang dapat di ekstrak dengan unzip. maka penting untuk selalu 
memeriksa string di hasil ekstrak terlebih dahulu sebelum menggunakan tools analisis lain. kebetulan pada chall timer ini flag sudah tersedia secara hardcoded sehingga
strings dapat mendeteksinya.
