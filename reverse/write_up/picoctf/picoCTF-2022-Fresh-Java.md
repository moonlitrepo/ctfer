# picoCTF-2022-Fresh-Java

> [!NOTE]
> write up ini tidak sepanjang kelihatannya, yang membuat panjang adalah aku menempel seluruh hasil dekompilasi pada write up ini.

## deskripsi 
Can you get the flag? Reverse engineer this Java program.

## Information Gathering
file yang baru di unduh perlu di cari verifikasi format nya dan metadatanya perlu diperiksa untuk mengatur langkah eksploitasi kedepannya.

file tersebut adalah `KeygenMe.class` .
<p align="center"><img width="453" height="200" alt="image" src="https://github.com/user-attachments/assets/9339b61b-b898-4903-a304-3aa4feab087a" /></p>

Observasi
- file: Program java Versi 65.0
- perilaku permukaan: meminta input key , jika key tidak valid program akan mengembalikan teks `Invalid key`

untuk saat ini tujuan eksploitasi adalah mencoba mencari tahu key asli dari program dengan cara mendecompile nya menggunakan java decompiler.

kebetulan sekali tools decompiler ku `Ghidra` sudah support program java seperti ini.

setelah meng-upload file ke ghidra dan mendekompilasinya, terdapat `dua` fungsi yang terdeteksi oleh ghidra.

- <init>_void()
- main_java.lang.String[]_void()

aku langsung analisis fungsi dengan nama `main_java.lang.String[]_void()` untuk mencari tahu perilaku asli dari file program ini.

kode yang tertulis di fungsi ini langsung menjelaskan semuanya. berikut potongannya

```java
  pPVar1.println("Enter key:");
  objectRef = objectRef_00.nextLine();
  iVar2 = objectRef.length();
  if (iVar2 != 0x22) {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x21);
  if (cVar3 != '}') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x20);
  if (cVar3 != '5') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  ...

```
setelah di perhatikan ternyata validasi dilakukan dengan memeriksa dua aspek, panjang input dan input itu sendiri. 

validasi:
- panjang input harus sama dengan `0x22` (sama dengan 34 dalam desimal)
- string input index ke 0x21 harus sama dengan string '}'
- string input index ke 0x21 harus sama dengan string '5'
- dst

setelah aku baca hingga akhir tenyata key nya merupakan flag itu sendiri .

berikut seluruh hasil dekompilasi fungsi main:
```java

/* Flags:
     ACC_PUBLIC
     ACC_STATIC
   
   public static void main(java.lang.String[])  */

void main_java.lang.String[]_void(String[] param1)

{
  PrintStream pPVar1;
  String objectRef;
  int iVar2;
  char cVar3;
  Scanner objectRef_00;
  
  objectRef_00 = new Scanner(System.in);
  pPVar1 = System.out;
  pPVar1.println("Enter key:");
  objectRef = objectRef_00.nextLine();
  iVar2 = objectRef.length();
  if (iVar2 != 0x22) {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x21);
  if (cVar3 != '}') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x20);
  if (cVar3 != '5') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x1f);
  if (cVar3 != '5') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x1e);
  if (cVar3 != 'c') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x1d);
  if (cVar3 != '8') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x1c);
  if (cVar3 != 'd') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x1b);
  if (cVar3 != 'a') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x1a);
  if (cVar3 != '1') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x19);
  if (cVar3 != 'a') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x18);
  if (cVar3 != '_') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x17);
  if (cVar3 != 'd') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x16);
  if (cVar3 != '3') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x15);
  if (cVar3 != 'r') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x14);
  if (cVar3 != '1') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x13);
  if (cVar3 != 'u') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x12);
  if (cVar3 != 'q') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x11);
  if (cVar3 != '3') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0x10);
  if (cVar3 != 'r') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0xf);
  if (cVar3 != '_') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0xe);
  if (cVar3 != 'g') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0xd);
  if (cVar3 != 'n') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0xc);
  if (cVar3 != '1') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0xb);
  if (cVar3 != 'l') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(10);
  if (cVar3 != '0') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(9);
  if (cVar3 != '0') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(8);
  if (cVar3 != '7') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(7);
  if (cVar3 != '{') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(6);
  if (cVar3 != 'y') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(5);
  if (cVar3 != 'm') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(4);
  if (cVar3 != 'e') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(3);
  if (cVar3 != 'd') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(2);
  if (cVar3 != 'a') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(1);
  if (cVar3 != 'c') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  cVar3 = objectRef.charAt(0);
  if (cVar3 != 'a') {
    pPVar1 = System.out;
    pPVar1.println("Invalid key");
    return;
  }
  pPVar1 = System.out;
  pPVar1.println("Valid key");
  return;
}
```

lalu ambil bagian if nya saja maka jadilah byte flag

```
if (cVar3 != '5') {
if (cVar3 != '5') {
if (cVar3 != 'c') {
if (cVar3 != '8') {
if (cVar3 != 'd') {
if (cVar3 != 'a') {
if (cVar3 != '1') {
if (cVar3 != 'a') {
if (cVar3 != '_') {
if (cVar3 != 'd') {
if (cVar3 != '3') {
if (cVar3 != 'r') {
if (cVar3 != '1') {
if (cVar3 != 'u') {
if (cVar3 != 'q') {
if (cVar3 != '3') {
if (cVar3 != 'r') {
if (cVar3 != '_') {
if (cVar3 != 'g') {
if (cVar3 != 'n') {
if (cVar3 != 'i') {
if (cVar3 != 'l') {
if (cVar3 != '0') {
if (cVar3 != '0') {
if (cVar3 != '7') {
if (cVar3 != '{') {
if (cVar3 != 'y') {
if (cVar3 != 'm') {
if (cVar3 != 'e') {
if (cVar3 != 'd') {
if (cVar3 != 'a') {
if (cVar3 != 'c') {
if (cVar3 != 'a') {
```
jika di urutkan dari bawah maka full string tersebut adalah `academy{700l1ng_r3qu1r3d_a1ad8c55}`

## Tahap Verifikasi
verifikasi panjang:
```
┌[rotalactf]-[LAPTOP-6QMID52F]-(freshjava)
└> python3 -c "print(hex(len('academy{700l1ng_r3qu1r3d_a1ad8c55}')))"
0x22
```
sama persis dengan yang ada di decompiler  : `iVar2 = objectRef.length(); if (iVar2 != 0x22) {`

panjang : valid ✔️

verifikasi string:
dilakukan dengan menjalankan program dan menginput string hasil dari decompiler sebagai key nya.
```bash
┌[rotalactf]-[LAPTOP-6QMID52F]-(freshjava)
└> java KeygenMe
Enter key:
academy{700l1ng_r3qu1r3d_a1ad8c55}
Valid key
```

key : valid ✔️

flag: `academy{700l1ng_r3qu1r3d_a1ad8c55}`

challenge ini cukup berbeda dari yang lain, yang membedakan bukan hanya cara validasinya namun seluruh arsitekturnya juga. karena program ini dibuat menggunakan bahasa **java** untuk mendekompilasi program akhirnya diperlukan decompiler yang support java program. **Ghidra** adalah salah satu decompiler yang support banyak bahasa program. 

validasi unik yang dimiliki program ini cukup merepotkan baik untuk penyerang atau developer itu sendiri. walaupun validasi per byte memang sebenarnya salah satu teknik validasi yang cukup aman namun pengaplikasiannya disini menggunakan cara yang kurang efisien dan berbahaya. karena validasi tidak dilakukan dengan perulangan, hanya blok if yang di ulangi sebanyak panjang key dan di susun secara terbalik , serta potongan string flag yang tidak di enkripsi (tertulis secara plaintext di source code). tanpa enkripsi dan hardcoded, hanya butuh waktu untuk penyerang bisa mengumpulkan data data berbahaya tersebut dari hasil dekompilasi program.

