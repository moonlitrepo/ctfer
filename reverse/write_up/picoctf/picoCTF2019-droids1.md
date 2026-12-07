# Droids1

## information gathering
pencarian informasi dilakukan dengan pemeriksaan metadata untuk memastikan format file yang diberikan


command:
```bash
file one.apk
```
result:
```
one.apk: Android package (APK), with AndroidManifest.xml, with APK Signing Block
```

dipastikan file ini merupakan `APK` . investigasi dilanjutkan dengan mencari tahu perilaku permukaan dari apk tersebut.

aku menggunakan emulator `LDPlayer` untuk menjalankan apk nya.

<p align="center"> <img width="806" height="383" alt="image" src="https://github.com/user-attachments/assets/54c96a38-3d75-4d3a-8528-a1221795ce1c" /> </p>

tertulis _brute force not required_ dengan satu kolom input berupa teks , serta satu tombol yang ku asumsikan sebagai submit password. setelah memasukkan string random seperti
`test` , aplikasi menjawab dengan teks `NOPE`

observasi: 
- aplikasi memiliki validasi yang memeriksa input pengguna.
- input pengguna mungkin di bandingkan dengan sesuatu.

untuk memastikan dua poin tersebut, aku lakukan dekompilasi menggunakan `JADX-GUI`.

pada fungsi main aku fokus pada fungsi `buttonClick`:
```java

    public void buttonClick(View view) {
        String content = this.text_input.getText().toString();
        this.text_bottom.setText(FlagstaffHill.getFlag(content, this.ctx));
    }

```
ketika tombol di klik, aplikasi memanggil suatu class lain (`FlagstaffHill.getFlag()`). setelah di teliti ternyata benar , class tersebut membandingkan input pengguna
dengan sebuah variabel bernama password

```java
    public static String getFlag(String input, Context ctx) {
        String password = ctx.getString(R.string.password);
        if (input.equals(password) == true) goto L5;
        return "NOPE";
    L5:
        return fenugreek(input);
    }

```

lebih tepatnya pada baris ini lah password di inisiasi:
```java
String password = ctx.getString(R.string.password);
```
itu artinya string password tersedia dalam bentuk string di aplikasi ini.

aku coba periksa apakah tersedia di `strings.xml` . string umumnya tersimpan di file xml tersebut.

path: `Resources/resources.arsc/res/values/strings.xml`

<p align = "center"><img width="221" height="267" alt="image" src="https://github.com/user-attachments/assets/1038265b-fcd0-47ce-b2fa-9f9193df7838" />
</p>
lalu cari variabel bernama password

<p align="center"><img width="678" height="500" alt="image" src="https://github.com/user-attachments/assets/2e5ca122-076e-40a2-b316-243218588df1" />
</p>

dan berhasil ditemukan , sebuah variabel _string_ bernama **password** dengan value `opossum`.

## percobaan eksploitasi
password : `opossum`

<p align="center"><img width="797" height="230" alt="image" src="https://github.com/user-attachments/assets/20746e6e-4164-4b58-8d9c-024804e9ecd5" />
</p>

welldone, password benar dan lolos validasi.

flag: **academy{pining.for.the.fjords}**

flag ini menggunakan validasi sederhana dengan membandingkan input pengguna dengan string yang tersedia secara _hardcoded_ di aplikasi.
walau tidak langsung terlihat di hasil dekompilasi , namun informasi sensitif seperti password tadi masih bisa di leak dengan memeriksa value nama variabel validator
di file strings.xml aplikasi. penting untuk menggunakan obfuskasi atau enkripsi satu arah dari pada validasi string plaintext.
