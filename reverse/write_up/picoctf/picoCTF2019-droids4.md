# Droids4

## Deskripsi
Reverse Engineering  
Hard  
by Jason  

picoCTF 2019  
Reverse the pass, patch the file, get the flag. Check out this file  


## Analisis Awal
```
file four.apk
```
hasil identifikasi file ini merupakan _Android Package Kit_, `Android package (APK), with AndroidManifest.xml, with APK Signing Block` 

karena _apk_ tidak bisa di jalankan di _windows_ dan _linux_, aku menggunakan _emulator_ `LDPlayer`

<p align="center"><img width="804" height="277" alt="image" src="https://github.com/user-attachments/assets/47533f72-ab16-4722-9e5e-d9a70f65ae5d" /></p>

sama seperti seri _droids_ sebelumnya, fitur yang tersedia adalah kolom input dan tombol. Sayangnya tidak banyak informasi yang bisa didapatkan melalui perilaku permukaan aplikasi. Analisis ku lanjutkan dengan mendecompile apk menggunakan `JADX-GUI`.

Setelah melacak _main activity_ dari file _AndroidManifest.xml_ , aku menemukan _class_ `FlagstaffHill` yang memiliki _method_ `getflag`.

Berikut kode hasil dekompilasi nya.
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

### Observasi

**Kode program:**

di awal class, ada fungsi _native_ yaitu `cardamom()`. Fungsi ini mengembalikan value berupa _string_ . Lalu beberapa kode panjang yang membentuk sebuah string yang tak lain adalah password dari aplikasi.

Terlihat juga bahwa kode ini melakukan pengaburan kode (_obfuscation_). Sehingga password yang digunakan untuk validasi tidak bisa dibaca secara langsung. 


**Alur Program:**  

Setelah pengguna memasukkan string dan menekan tombol, aplikasi akan melakukan validasi. jika password salah , program akan mencetak teks "NOPE" sedangkan jika benar, program hanya mencetak string "call it".

asumsi ku, penyerang harus mencari tahu string password asli dari kode yang sudah di samarkan tadi, dan melakukan patching agar program mencetak string di cardamom().

obfuskasi tersebut bisa di balik menggunakan _python_.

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

password asli nya adalah `alphabetsoup`. untuk memverifikasi password di masukkan ke aplikasi:

<p align="center"><img width="671" height="257" alt="image" src="https://github.com/user-attachments/assets/92798efb-df07-4ba6-b02c-a08f1e78ec7e" /></p>
dan benar, password itu lolos validasi sehingga progam mencetak string "call it" di kondisi equal/ true. 

langkah selanjutnya adalah membuat aplikasi mencetak _string_ dari kembalian fungsi `cardamom()` tadi. untuk melakukannya dibutuhkan teknik mengubah/menulis ulang kode untuk mengubah alur asli program . teknik ini disebut _Patching_

_Patching_ aplikasi _android_ bisa dilakukan dengan memodifikasi kode _smali_ (mirip bahasa _assembly_). 

## Exploit
file kode _smali_ file _APK_ bisa di akses dengan mendecode nya menggunakan _Tool_ `apktool`.
```
apktool d -r four.apk -o four_decoded
```
kembalian dari _tool_ ini adalah folder.

selanjutnnya untuk mengedit kode _Smali_ aku menggunakan teks editor _VSCodium_.
<p align="center"><img width="916" height="504" alt="image" src="https://github.com/user-attachments/assets/b7f3911a-bf2e-4b15-bd12-3b5c6c618193" /></p>
pergi ke bagian kondisi if equalz . dan kode asli yang mencetak string "call it" perlu diubah menjadi komentar dengan menambahkan pagar di depan nya agar tidak di eksekusi oleh aplikasi.

berikut kode _Smali_ untuk pemanggilan fungsi dan mengembalikan kembalian dari fungsi tersebut
```smali
    invoke-static {p0}, Lcom/hellocmu/picoctf/FlagstaffHill;->cardamom(Ljava/lang/String;)Ljava/lang/String;
    move-result-object v0
    return-object v0
```
lalu tambahkan 3 baris tersebut yang memanggil fungsi pencetak flag.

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
>[!NOTE]
>signapk merupakan _alias_ dari tool _apksigner_ 

_apksigner_ :
```
apksigner sign --ks debug.keystore --ks-pass pass:android --key-pass pass:android --out three_signed.apk three_aligned
```


setelah aplikasi di tanda tangani, _uninstall_ aplikasi lama di _LDPlayer_, dan _install_ versi _patched_ nya.

<p align="center"><img width="807" height="255" alt="image" src="https://github.com/user-attachments/assets/8b8efc74-42e2-4b43-8119-15bbce14ba5b" /></p>

_welldone_

flag: `academy{not.particularly.silly}`

