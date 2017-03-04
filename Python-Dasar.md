# Python Dasar

Python merupakan bahasa pemrograman modern, mudah dipelajari, dan bersifat Object-Oriented Programming (OOP). Python memiliki berbagai tipe data yang yang sangat berdaya guna, dan struktur kontrol yang mudah digunakan. Python merupakan bahasa pemrogram yang bersifat **INTERPRETER**, dimana perintah dapat dieksekusi untuk setiap baris yang diberikan. Jika kita panggil python melalui "command prompt" maka akan muncul sebuah simbol "prompt" khas python yaitu `>>>`.

```
>>> print("Algorithms and Data Structures")
Algorithms and Data Structures
>>>
```

`print`  adalah sebuah fungsi (_built in function_) yang dapat digunakan untuk menampilkan data string pada layar console.

## Berbagai tipe data dalam Python

Sebuah data dalam pyhton berupa object dalam paradigma OOP. Sebuah object merupakan instance (realisasi) dari sebuah class, sebuah class memiliki state (keadaan/properti)  dan proses yang dapat dilakukan pada data (perilaku), proses ini kadang disebut sebagai fungsi atau prosedure atau method.
```
>>> X = 5
>>> X.bit_length()
3
```
`X` adalah sebuah object tipe integer dengan state (value = 5 ) dan `bit_length` adalah sebuah fungsi atau method yang dimiliki oleh object tersebut untuk mengetahui jumlah bit yang digunakan untuk menyimpan angka integer tersebut. 

***
### Tipe  data ATOMIK bawaan (built-in) 

Python memiliki DUA class data numerik yang digunakan untuk mengimplementasikan tipe data INTEGER (bilangan bulat)  dan FLOATING POINT (bilangan pecahan). Dalam python disebut dengan nama int dan float.  Operasi aritmatika standar, seperti + (tambah), - (kurang), * (kali), / (bagi), dan ** (pangkat) dapat diterapkan pada jenis data ini. Operasi penting lainya adalah operasi modulo (%) dan pembagian angka integer (//) (biasanya diterapkan pada angka float).  Khusus pada tipe float, operasi  pembagian dengan '/' menghasilkan angka floating point (pecahan) sedangkan operasi pembagian dengan (//) akan menghasilkan angka integer.

Untuk merubah sebuah string menjadi sebuah angka integer dapat digunakan fungsi  int(s, base). Dimana s adalah string yang akan diubah menjadi angka, sedangkan base adalah basis bilangan yang digunakan untuk merubah string menjadi angka. Contoh:

***
### Tipe data COLLECTION

**Ordered **
  
List, String, Tuple

**UnOrdered**

Set, Dictionary

