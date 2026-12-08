# Droids2


## deskripsi 
Find the pass, get the flag. Check out this file

## Information Gathering
proses pencarian informasi langsung ku awali dengan mendekompilasi file _apk_ yang diberikan. dekompilasi dilakukan menggunakan `JADX-GUI`.

melalui file `AndroidManifest.xml` aku menemukan main activitynya dengan mudah. pada class main terdapat fungsi yang dijalankan ketika sebuah button di tekan.

```java
   public void buttonClick(View view) {
        String content = this.text_input.getText().toString();
        this.text_bottom.setText(FlagstaffHill.getFlag(content, this.ctx));
    }
```
menariknya, ketika tombol ditekan, aplikasi akan memanggil fungsi **FlagstaffHill.getFlag()**.

getFlag :
```
   public static String getFlag(String input, Context ctx) {
        String[] witches = {"weatherwax", "ogg", "garlick", "nitt", "aching", "dismass"};
        int second = 3 - 3;
        int third = (3 / 3) + second;
        int fourth = (third + third) - second;
        int fifth = 3 + fourth;
        int sixth = (fifth + second) - third;
        String password = "".concat(witches[fifth]).concat(".").concat(witches[third]).concat(".").concat(witches[second]).concat(".").concat(witches[sixth]).concat(".").concat(witches[3]).concat(".").concat(witches[fourth]);
        return input.equals(password) ? sesame(input) : "NOPE";
```

terdapat validasi di fungsi ini, aplikasi akan membandingkan input pengguna dengan beberapa string yang disimpan di variabel **password**. string tersebut terlihat 
terobfuskasi untuk menghindari dapat dibaca secara langsung. 

observasi:
- aplikasi memiliki tombol
- aplikasi menerima input
- input akan di validasi dengan sebuah password ketika tombol di tekan
- string pendiri password masih tertulis secara _hardcoded_

rencana selanjutnya adalah mencoba merakit ulang password tersebut menggunakan _python_

solver:
```python
second = 3 - 3
third = int(3 / 3) + second
fourth = (third + third) - second
fifth = 3 + fourth
sixth = (fifth + second) - third

witches = ["weatherwax", "ogg", "garlick", "nitt", "aching", "dismass"]
index = [fifth,third,second,sixth,3,fourth]
password = ".".join(witches[i] for i in index )

print(password)
```

result:
```
└> python3 solver.py
dismass.ogg.weatherwax.aching.nitt.garlick
```

string password: **dismass.ogg.weatherwax.aching.nitt.garlick**

## flag exfiltrate
untuk mencoba password ini , aku jalankan aplikasi menggunakan `LDPlayer`.

<p align="center"><img width="817" height="195" alt="image" src="https://github.com/user-attachments/assets/8f90a76e-b42c-420e-8fc9-b05100a8621f" /></p>

password berhasil lolos validasi dan aplikasi mengembalikan string flag yang cukup unik. tiap kata di batasi dengan titik. namun itu memang merupakan flag valid nya!

flag: **academy{what.is.your.favourite.colour}**
