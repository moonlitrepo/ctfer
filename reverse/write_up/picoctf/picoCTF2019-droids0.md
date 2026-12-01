# Droids0

## deskripsi
Where do droid logs go. Check out this [file]().

## Information Gathering
analisis di awali dengan pemeriksaan metadata dan pencarian cepat string format flag. file terlampir : `zero.apk`
```
└> file zero.apk
zero.apk: Android package (APK), with AndroidManifest.xml, with APK Signing Block
```
terverifikasi merupakan file `Android package` . untuk melakukan pencarian string file tersebut perlu di ekstrak terlebih dahulu. 

string picoctf terdeteksi ada di :
```
grep: classes.dex: binary file matches
grep: resources.arsc: binary file matches
grep: META-INF/DROIDS.RSA: binary file matches
```
dan string academy :
```
grep: classes.dex: binary file matches
```
namun setelah pencarian menggunakan strings, tidak ada flag yang ditemukan. bisa disimpulkan bahwa flag tidak tertulis secara hardcoded di source program apk ini.


untuk mencari informasi lebih lanjut , aku coba jalankan apknya menggunakan emulator android bernama `ldplayer9`.

<p align="center"><img width="845" height="503" alt="image" src="https://github.com/user-attachments/assets/f4844efb-11eb-46af-ad1d-d5bb6a336b38" /></p>

menurut tampilan dan perilaku permukaan aplikasi ini, aku berasumsi bahwa aplikasi mungkin memiliki semacam key/ password rahasia yang bisa menampilkan flag atau semacamnya.
sedikit clue diberikan : `where else can output go?[PICO]`

untuk sekarang aku belum bisa menemukan dimana output lain tersedia. 

karena aku tidak menemukan hal lain saat menjalankan apknya, aku memilih untuk melihat source code nya menggunakan tools `jadx-gui`.

<p align="center"> <img width="809" height="296" alt="image" src="https://github.com/user-attachments/assets/bcbf4ebf-585a-456c-b434-f853740b98b3" /> </p>

setelah membaca sekilas , `MainActivity` memanggil fungsi `FlagstaffHill.getFlag()` . dan fungsi tersebut mencetak log dengan string 'PICO' di tambah hasil return fungsi 
native code bernama `paprika()`

untuk memeriksa log aku perlu menggunakan adb shell yang terkoneksi ke sebuah sistem operasi android / emulator seperti ldplayer. untuk melakukan setupnya cukup sederhana 
karena aku menggunakan wsl jadi cukup hanya membuat alias adb=path/kealamat/ldplayer/adb.exe .
```bash
adb: aliased to /mnt/d/LDPlayer/LDPlayer9/adb.exe
```
setelah itu jalankan adb shell dan logcat untuk mengawasi tiap log dari emulator ldplayer

> [!NOTE]
> pastikan saat menjalankan adb shell ,adb sudah terinstall dan sudah mendeteksi ada emulator di perangkat yang sama.
> deteksi emulator bisa dilakukan dengan menjalankan ldplayer dan jalankan perintah: adb devices.

```bash
adb devices
```
```bash
adb shell
```
```bash
su
```
setelah logo shell `$` berubah menjadi `#`. jalankan logcat dengan grep string PICO. kenapa? karena sudah diketahui bahwa log akan keluar bersama string `PICO`.

```bash
logcat | grep PICO
```

setelah menjalankan logcat, tidak ada log yang langsung keluar, jelas karena logcat adalah sebuah log. tidak akan ada log sampai aku melakukan sesuatu di ldplayer. 
jadi untuk memancing log aku coba menekan tombol `HELLO, I AM A BUTTON` berkali kali. saat kembali ke tab wsl, flag sudah sebanyak aku menekan tombol.

```
:/ # logcat | grep PICO
12-01 11:13:03.155  3830  3830 I PICO    : academy{a.moose.once.bit.my.sister}
12-01 11:19:19.903  3830  3830 I PICO    : academy{a.moose.once.bit.my.sister}
12-01 11:19:20.062  3830  3830 I PICO    : academy{a.moose.once.bit.my.sister}
12-01 11:19:20.213  3830  3830 I PICO    : academy{a.moose.once.bit.my.sister}
```

flag: `academy{a.moose.once.bit.my.sister}`

ternyata jawaban dari clue `where else can output go?[PICO]` adalah `log` yang merupakan salah satu output dari challenge ini. menurut hasil pencarian di internet ini
merupakan `CWE-532: Insertion of Sensitive Information into Log File`, atau merupakan kesalahan umum dalam desain aplikasi yang menyebabkan sebuah aplikasi membocorkan 
informasi sensitif ke dalam log file. dalam kasus challenge `Droids0` ini, flag merupakan informasi sensitif dan developer meletakkannya pada log. sehingga informasi tersebut
bocor via log .
