# Droids3

## Deskripsi
Reverse Engineering  
Hard  
by Jason  

picoCTF 2019  
Find the pass, get the flag. Check out this file  

## Analisis awal
<p align="center"><img width="634" height="49" alt="image" src="https://github.com/user-attachments/assets/de684b05-d98c-47bd-8f01-a4c20a520477" /></p>

file yang diberikan merupakan `Android Package Kit` , sebuah program khusus untuk _android_ sehingga untuk menjalankannya di _windows_ / _linux_ , dibutuhkan _emulator_. _emulator_
yang aku gunakan adalah `LDPlayer`. Aplikasi di _install_ ke _LDPlayer_ untuk mencari tahu perilaku permukaan dari aplikasi tersebut. 

<p align="center"><img width="803" height="239" alt="image" src="https://github.com/user-attachments/assets/6337a174-231d-4900-b609-22b382376f74" /></p>

aplikasi memiliki kolom _input_ dan sebuah tombol. saat tombol di tekan, teks di bawahnya berubah menjadi _don't wanna_. Terdapat catatan di atas yaitu _make this apk your own_,
buat apk ini jadi milikmu sendiri , setidaknya itu yang ingin di sampaikan _developer_. tapi apa artinya? 

belum banyak informasi yang bisa di dapatkan dari sini. jadi analisis ku lanjutkan menggunakan tools _decompiler apk_ , `JADX-GUI`.

## analisis lanjutan
menggunakan `JADX-GUI` aku membuka file `AndroidManifest.xml` untuk melacak fungsi _main_ dari aplikasi ini. lalu aku berhasil menemukan `MainActivity` dari apk ini.

```java
package com.hellocmu.picoctf;

import android.content.Context;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

/* JADX INFO: loaded from: classes.dex */
public class MainActivity extends AppCompatActivity {
    Button button;
    Context ctx;
    TextView text_bottom;
    EditText text_input;
    TextView text_top;

    @Override // androidx.appcompat.app.AppCompatActivity, androidx.fragment.app.FragmentActivity, androidx.core.app.ComponentActivity, android.app.Activity
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        this.text_top = (TextView) findViewById(R.id.text_top);
        this.text_bottom = (TextView) findViewById(R.id.text_bottom);
        this.text_input = (EditText) findViewById(R.id.text_input);
        this.ctx = getApplicationContext();
        System.loadLibrary("hellojni");
        this.text_top.setText(R.string.hint);
    }

    public void buttonClick(View view) {
        String content = this.text_input.getText().toString();
        this.text_bottom.setText(FlagstaffHill.getFlag(content, this.ctx));
    }
}
```
aku langsung tertarik dengan fungsi `buttonClick()` karena ia memanggil _class_ `FlagstaffHill` dengan _method_ `getflag()`. 

analisis ku lanjutkan dengan membuka _class_ `FlagstaffHill` tadi.

```java
package com.hellocmu.picoctf;

import android.content.Context;

/* JADX INFO: loaded from: classes.dex */
public class FlagstaffHill {
    public static native String cilantro(String r0);

    public FlagstaffHill() {
    }

    public static String nope(String input) {
        return "don't wanna";
    }

    public static String yep(String input) {
        return cilantro(input);
    }

    public static String getFlag(String input, Context ctx) {
        String flag = nope(input);
        return flag;
    }
}
```

ternyata inilah bagian program di aplikasi yang membuat ia selalu mencetak teks _don't wanna_ apapun input yang diberikan. 

ada dua fungsi , pertama `nope()` yang mengembalikan teks _don't wanna_ dan `yep()` yang mengembalikan _input string_ dari fungsi _lib eksternal_. kemungkinan _yep_ adalah fungsi yang 
mencetak _flag_. namun pada alur program normal fungsi tersebut tidak di eksekusi. pada fungsi `getflag` , _string flag_ sama dengan return fungsi _nope_. aku harus merubah nya 
menjadi _yep_ agar program mencetak _flagnya_. 

teknik merubah alur program ini disebut _patching_. dan untuk melakukan _patching_ pada program _apk_. diperlukan tools seperti _apktool_, _zipalign_, dan _apksigner_.

rencana:
- melakukan _patching_ kode pada _class_ `FlagstaffHill` , merubah fungsi `nope` menjadi `yep`
- melakukan _build_ ulang aplikasi dan _menginstall_ nya lagi ke _emulator_.

  
## exploit
pertama apk di _decode_ dengan _apktools_, aku menggunakan tambahan _flag_ `-r` agar hanya kode _smali_ nya saja yang ter-_decode_. karena _patching_ bisa dilakukan melalui pengeditan 
kode _smali_ nya.
```bash
apktool d -r three.apk -o three_decoded
```

```
┌[rotalactf]-[LAPTOP-6QMID52F]-(droids3)
└> apktool d -r three.apk -o three_decoded
I: Using Apktool 2.7.0-dirty on three.apk
I: Copying raw resources...
I: Baksmaling classes.dex...
I: Copying assets and libs...
I: Copying unknown files...
I: Copying original files...
┌[rotalactf]-[LAPTOP-6QMID52F]-(droids3)
└> ls
three.apk  three_decoded
```
bagus, selanjutnya aku menggunakan teks _editor_ untuk mulai mengedit _file smali_ yang ada di folder `three_decoded` tersebut.

<p align="center"><img width="824" height="243" alt="image" src="https://github.com/user-attachments/assets/3e2ebd18-7cf5-4c70-b987-539747789f6d" /></p>

terlihat ketika fungsi `getflag` di eksekusi ia mencetak _nope_ alih alih _yep_, jadi kata _nope_ tersebut ku edit menjadi _yep_.

<p align="center"><img width="872" height="242" alt="image" src="https://github.com/user-attachments/assets/31106ac8-7947-48ea-b99b-b3c723ada645" /></p>

_patching_ selesai. sekarang tinggal melakukan _build_ ulang. untuk _rebuild apk_ tidak semudah itu, setelah di _build_ menggunakan _apktool_, _apk_ perlu di sejajarkan _byte_-nya 
menggunakan _zipalign_ baru akhirnya di tandatangani dengan _apksigner_. kebetulan aku memiliki _tools zsh_ yang otomatis menandatangani apk dengan mudah.

```bash
apktool b three_decoded -o three_build
```
```bash
zipalign -f -p -v 4 three_build three_aligned
```
```bash
apksigner sign --ks debug.keystore --ks-pass pass:android --key-pass pass:android --out three_signed.apk three_aligned
```
untuk _apksigner_ , aku membuat _alias_ menggunakan _zsh_ dan _key / signature filenya_ sudah ku siapkan sendiri di sebuah _folder_.
```
signapk() {
    apksigner sign --ks ~/.android/debug.keystore --ks-pass pass:android --key-pass pass:android --out "${1%.apk}_signed.ap>
}
```
maka untuk menandatangani file apk ini aku hanya perlu menjalankan :
```
signapk three_aligned
```

dan file akhirnya adalah `three_aligned_signed.apk`. sebelum melakukan _instalasi_ lagi pada _ldplayer_, pastikan aplikasi lama sudah ter-_uninstall_

<p align="center"><img width="815" height="247" alt="image" src="https://github.com/user-attachments/assets/3e89c726-f934-4b6c-b247-c44b335afd2a" /></p>
_welldone_!

flag: `academy{tis.but.a.scratch}`
