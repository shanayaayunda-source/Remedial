Nama: Shanaya Maudy Ayunda  
Kelas: 3C  
NIM: 1251170085

# DART Loop Maps, Dart Collection If and For, dan Dart Spread Operator

## A. Dart Loop Maps 
1. Pengertian  
   Terdapat loop atau perulangan dalam Dart melalui sebuah map yang mengunakan perulangan for-in. Map memiliki 3 bagian yang bisa dipakai pada perulangan, yaitu pertama, keys yang dipakai untuk mengambil semua kunci yang ada di dalam map. Kedua, values yang berguna untuk mengambil semua nilai yang ada di dalam map. Ketiga, entries yang dipakai untuk mengambil pasangan antara key dan value sekaligus. Perulangan pada Map akan selalu mengikuti urutan data saat pertama kali ditambahkan.  
2. Loop Through the Keys (Perulangan meluai kunci-kunci)  
   Bagian ini adalah perulangan untuk mengambil semua key dari sebuah map. Pakai .keys jika ingin ambil tiap kunci dan opsional mencari nilainyapakai map [key]! karena tanda ! memberi tahu Dart kalau nilainya tidak null untuk kunci yang memang ada di Map tersebut.   
3. Loop Through the Values (Perulangan melalui Nilai-Nilai)  
   Gunakan .values jika perlu nilainya aja, misalnya ingin menjumlakan skor (85 + 92 + 78 = 225)  
4. Loop Through the Entries  
   Dalam map, satu entry adalah pasangan antara satu key dan satu value. Ini bisa jadi pilihan yang terbaik jika kita butuh key dan value, kita juga bisa pakai if di dalam perulangan misalnya untuk mengecek stok yang habis.  
5. The ForEach() Method  
   Dalam map juga terdapat metode forEach((key,value {…}) yang jalanin fungsi sekali untuk tiap pasangan. Namun, kode Dart biasanya lebih milih for-in pada .entries karena mendukung break dan continue.

 ## B. Dart Collection if and for 

1. Pengertian Collection If dan For  
   Di dalam Dart ada fitur yang dimana kita bisa gunakan if dan for secara langsung di dalam kumpulan data seperti List, Set, dan Map yang disebutnya Collection iIf dan Collection For. Nah, dalam program terdapat literal attau nilai yang ditulis secara langsung di dalam kode program. Contohnya \[1,2,3\] atau {‘a’ : 1} dengan pakai Collection if dan Collection For, kita bisa buat atau mengisi kumpulan data dalam satu langkah tanpa harus memanggil add() berkali-kali.   
2. Collection if   
   Taruf if di depan item supaya item itu hanya masuk jika kondisinya true (tanpa kurung kurawal di sekitar itemnya). Bagian ini bisa dipakai saat kondisi jika true maka item ikut masuk, jika false item akan dilewati dan dengan else bisa memilih salah satu dari dua item.  
3. Collection for  
   Menaru perulangan for di dalam literal untuk menghasilkan item di setiap putaran.Ini dapat dipakai untuk mengolah isi list, misalnya mengalikan tiap angka dengan 2, mencampur item biasa dengan for misalnya menggabungkan 'milk', daftar buah dalam huruf kapital, lalu 'bread' (\[milks, APPLE, BANANA, bread]). Lalu loop hitung klasik misalnya for (var i = 1; i <= 5; i++) i * i menghasilkan [1,4,9,16,25]  
4. Menggabungkan for dan if   
   Bisa taruh if di dalam for untuk menyaring item mana saja yang dipertahankan. Misalnya dari daftar nilai {45,82,67,91,38}, hanya nilai >= 50 yang diambil (82,67,91).  
5. Set dan  Map  
   Fitur ini juga berlaku di Set dan Map, dimana set otomatis menjaga elemen unik misalnya mengambil huruf pertama dari daftar kata jadi {d,j,k} dan Map menggunakan pasangan key: value, baik dengan for (misalnya memetakan nama ke panjang hurufnya) ataupun if (misalnya nambahkan ‘email’ hanya jika showEmail bernilai true).

## C.  Dart Spread Operator 

1. Pengertian  
   Spread operator adalah tanda tiga titik (...) yang mengambil semua isi dari sebuah koleksi lalu memasukkannya satu per satu ke dalam literal List, Set, atau Map yang baru. Jika tanpa (…) seluruh koleksi akan masuk sebagai elemen bersarang   
2. Join List (Menggabungkan dan Menyalin List)  
   Ini dapat menggabungkan list dimana menyatukan isi beberapa list tanpa mengubah list aslinya dan menyalin list dimana membuat salinan baru sehingga perubahan pada copy tidak memengaruhi original  
3. Set dan Map  
   Set disini menggabungkan item dan tetap otomatis mengahpus duplikat dan Map menyalin semua pasangan key:value; jika ada kunci yang sama, nilai yang terakhir muncul akan menimpa nilai sebelumnya.  
4. Null-Aware Spread(...?)  
   Koleksi yang bernilai null tidak bisa di spread langsung dengan … karena akan menimbulkan error kompilasi. Maka pakai …? agar item ditambahkan jika tidak null, dan diabaikan (tidak menambah apapun) jika null.  
5. Kombinasi dengan if  
   Spread operator bisa dipadukan dengan collection if untuk memasukkan banyak item sekaligus saat syarat terpenuhi.    
   
## D. Contoh Program Dart

**1. Perulangan Map pakai .keys**

Menampilkan semua nama mahasiswa yang menjadi key dalam sebuah Map

**Source code**
``` dart
void main() {
  var mahasiswa = {
    'Andi': 'Ilmu Perpustakaan',
    'Siti': 'Ilmu Komunikasi',
    'Budi': 'Sistem Informasi'
  };

  for (var nama in mahasiswa.keys) {
    print(nama);
  }
}
```
**Output**
   Andi
   Siti
   Budi

**Penjelasan:** .keys digunakan untuk ngambil semua kunci yang ada di dalam Map. Karena perulangan menggunakan for-in, program bakal mengambil dan menampilkan setiap nama mahasiswa satu per satu.

**2. Perulangan Map pakai .values**

Menghitung total nilai dari beberapa mahasiswa

**Source Code**
``` dart
void main() {
  var nilai = {
    'Andi': 85,
    'Siti': 90,
    'Budi': 80
  };

  var total = 0;

  for (var angka in nilai.values) {
    total += angka;
  }

  print('Total nilai: $total');
  ```
  **Output**
Total nilai: 255

**Penjelasan:** Disini program akan mengambil semua nilai yang terdapat di dalam Map. Kemudian, perulangan for-in menjumlahkan setiap nilai menggunakan total += angka. Hasil akhirnya total nilai dari ketiga mahasiswa, yaitu 255.

**3. Collection if untuk Menampilkan Menu**

Menampilkan Menu dari status login pengguna

**Source Code**
``` dart
void main() {
  var sudahLogin = true;

  var menu = [
    'Beranda',
    'Katalog Buku',
    if (sudahLogin) 'Profil Saya'
  ];

  print(menu);
}
  ```
  **Output** : \[Beranda, Katalog Buku, Profil Saya] 

**Penjelasan:** Pada contoh ini, if digunakan langsung di dalam List. Menu Profil Saya hanya akan ditambahkan apabila kondisi sudahLogin bernilai true. Jika nilainya false, menu tersebut tidak akan dimasukkan ke dalam List.

**4. Collection For untuk Mengolah Data**

Contoh ini digunakan untuk membuat daftar harga buku setelah ditambahkan pajak sebesar 10%.

**Source Code**
``` dart
void main() {
  var hargaBuku = [10000, 20000, 30000];

  var hargaSetelahPajak = [
    for (var harga in hargaBuku)
      (harga * 1.1).round()
  ];

  print(hargaSetelahPajak);
}
  ```
  **Output** : \[11000, 22000. 33000] 

**Penjelasan:** Disini for digunakan langsung di dalam List untuk mengolah setiap harga buku. Setiap harga dikalikan dengan 1,1 sehingga menghasilkan harga yang sudah ditambahkan pajak 10%. Hasil perhitungan kemudian dimasukkan ke dalam List baru.

**5. Spread Operator untuk Menggabungkan List**

Contoh digunakan untuk menggabungkan dua daftar buku menjadi satu daftar baru.

**Source Code**
``` dart
void main() {
  var bukuFiksi = ['Laskar Pelangi', 'Bumi'];
  var bukuNonFiksi = ['Sejarah Indonesia', 'Biografi'];

  var semuaBuku = [
    ...bukuFiksi,
    ...bukuNonFiksi
  ];

  print(semuaBuku);
}
  ```
  **Output** : \[Langkar Pelangi, Bumi, Sejarah Indonesia, Biografi] 

**Penjelasan:** Disini spread operator (...) digunakan untuk mengambil seluruh isi dari dua List, kemudian dimasukin satu per satu ke dalam List baru bernama semuaBuku. Dengan cara ini, kedua daftar buku dapat digabungkan tanpa mengubah List aslinya.
