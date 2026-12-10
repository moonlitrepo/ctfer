# Droids4

## deskripsi
Reverse Engineering  
Hard  
by Jason  

picoCTF 2019  
Reverse the pass, patch the file, get the flag. Check out this file  


## analisis awal
```
file four.apk
```
hasil identifikasi file ini merupakan Android Package Kit, `Android package (APK), with AndroidManifest.xml, with APK Signing Block` 

karena apk tidak bisa di jalankan di windows dan linux, aku menggunakan emulator `LDPlayer`

<p align="center"><img width="804" height="277" alt="image" src="https://github.com/user-attachments/assets/47533f72-ab16-4722-9e5e-d9a70f65ae5d" /></p>

sama seperti seri droids sebelumnya,terdapat fitur input teks dan tombol. dan tidak banyak informasi yang bisa didapatkan melalui permukaan aplikasi. analisis ku lanjutkan 
dengan mendecompile apk menggunakan `JADX-GUI`

setelah melacak main activity nya aku menemukan class `FlagstaffHill` yang memiliki method getflag.

```java
package com.hellocmu.picoctf;

import android.content.Context;

/* JADX INFO: loaded from: classes.dex */
public class FlagstaffHill {
    public static native String cardamom(String r0);

    public FlagstaffHill() {
    }

    public static String getFlag(String input, Context ctx) {
        StringBuilder ace = new StringBuilder("aaa");
        StringBuilder jack = new StringBuilder("aaa");
        StringBuilder queen = new StringBuilder("aaa");
        StringBuilder king = new StringBuilder("aaa");
        ace.setCharAt(0, (char) (ace.charAt(0) + 4));
        ace.setCharAt(1, (char) (ace.charAt(1) + 19));
        ace.setCharAt(2, (char) (ace.charAt(2) + 18));
        jack.setCharAt(0, (char) (jack.charAt(0) + 7));
        jack.setCharAt(1, (char) (jack.charAt(1) + 0));
        jack.setCharAt(2, (char) (jack.charAt(2) + 1));
        queen.setCharAt(0, (char) (queen.charAt(0) + 0));
        queen.setCharAt(1, (char) (queen.charAt(1) + 11));
        queen.setCharAt(2, (char) (queen.charAt(2) + 15));
        king.setCharAt(0, (char) (king.charAt(0) + 14));
        king.setCharAt(1, (char) (king.charAt(1) + 20));
        king.setCharAt(2, (char) (king.charAt(2) + 15));
        String password = "".concat(queen.toString()).concat(jack.toString()).concat(ace.toString()).concat(king.toString());
        if (input.equals(password) == false) goto L6;
        return "call it";
    L6:
        return "NOPE";
    }
}
```
di awal class, ada fungsi native yang di inisiasi sebagai string. yaitu `cardamom()` . lalu beberapa kode panjang yang terlihat seperti obfuskasi . hasil nya adalah string
password yang digunakan untuk validasi. 

jika password salah , program akan mencetak teks "NOPE" sedangkan jika benar, program hanya mencetak string "call it"

asumsi ku, penyerang / ctfer harus mencari tahu string password asli dari obfuskasi ini, dan melakukan patching agar program mencetak string di cardamom().

obfuskasi tersebut bisa di balikl menggunakan python

```python
a = 97
ace_key = [4,19,18]
jack_key = [7,0,1]
queen_key = [0,11,15]
king_key = [14,20,15]

group = [queen_key,jack_key,ace_key,king_key]

password = ''

for k in group:
    for i in k:
        password += chr(a+i)
print(password)
```
hasil: `alphabetsoup`

password asli nya adalah `alphabetsoup` 

<p align="center"><img width="671" height="257" alt="image" src="https://github.com/user-attachments/assets/92798efb-df07-4ba6-b02c-a08f1e78ec7e" /></p>
dan benar, password itu lolos validasi sehingga progam mencetak string "call it" di kondisi equal/ true. 

namun yang ingin di dapatkan bukan string call it tapi flag. dan aku asumsikan flag tersebut ada di fungsi lib eksternam `cardamom` tersebut.
untuk memanggil fungsi di smali sintaks minimal yang dibutuhkan adalah 3 baris berikut:

```smali
    invoke-static {p0}, Lcom/hellocmu/picoctf/FlagstaffHill;->cardamom(Ljava/lang/String;)Ljava/lang/String;
    move-result-object v0
    return-object v0
```

untuk melakukan patching , perlu membuka kode smali program. 

```
apktool d -r four.apk -o four_decoded
```
lalu aku menggunakan text editor vscodium untuk mengedit kode smalinya.
<p align="center"><img width="916" height="504" alt="image" src="https://github.com/user-attachments/assets/b7f3911a-bf2e-4b15-bd12-3b5c6c618193" /></p>
pergi ke bagian kondisi if equalz . dan kode asli yang mencetak string "call it" perlu dirubah menjadi komentar dengan menambahkan pagar di depan nya.
selanjutnya tambahkan 3 baris tersebut yang memanggil fungsi pencetak flag.

lakukan build ulang
```
apktool b four_decoded -o four_build.apk
```
```
zipalign -f -p -v 4 four_build.apk four_aligned
```
```
signapk four_aligned
```
note: signapk bukan tool resmi, itu tool zsh dari tool apksigner.

setelah aplikasi di tandatangani, uninstall aplikasi lama di LDPlayer, dan install versi patched nya.

<p align="center"><img width="807" height="255" alt="image" src="https://github.com/user-attachments/assets/8b8efc74-42e2-4b43-8119-15bbce14ba5b" /></p>

welldone

flag: `academy{not.particularly.silly}`
