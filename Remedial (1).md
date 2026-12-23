Nama: Shanaya Maudy Ayunda  
Kelas: 3C  
NIM: 1251170085

## A. Dart Loop Maps
1. Pengertian  
   Terdapat loop atau perulangan dalam Dart melalui sebuah map yang mengunakan perulangan for-in. Map memiliki 3 bagian yang bisa dipakai pada perulangan, yaitu pertama, keys yang dipakai untuk mengambil semua kunci yang ada di dalam map. Kedua, values yang berguna untuk mnegmabil semua nilai yang ada di dalam map. Ketiga, entries yang dipakai untuk mengambil pasangan antara key dan value sekaligus. Perulangan pada Map akan selalu mengikuti urutan data saat pertama kali ditambahkan.  
2. Loop Through the Keys (Perulangan meluai kunci-kunci)  
   Bagian ini adalah perulangan untuk mengambil semua key dari sebuah map.   
Contohnya:
<img width="1045" height="543" alt="Screenshot 2026-12-20 084610" src="https://github.com/user-attachments/assets/6076afc4-b34c-4627-a5fc-c187cf982f75" />

void main() {  
      var capitals \= {  
         'Norway': 'Oslo',  
         'Sweden': 'Stockholm',  
         'Denmark': 'Copenhagen',  
      };  
      for (var country in capitals.keys)  { 
         String city \= capitals\[country\]\!;  
         print('\$city is in \$country');  
         }  
   }
Hasil: 
   Norway Sweden  Denmark

   Dapat juga pakai kunci (key) untuk mencari nilainya (value) di dalam perulangan (loop). Tanda \! memberi tahu Dart bahwa nilai tersebut tidak null (kosong), dan hal ini aman dilakukan di sini karena kunci tersebut berasal dari map itu sendiri.

   

| Contoh | Hasil |
| :---- | :---- |
| void main() { var capitals \= { 'Norway': 'Oslo', 'Sweden': 'Stockholm', 'Denmark': 'Copenhagen', }; for (var country in capitals.keys) { String city \= capitals\[country\]\!; print('\$city is in \$country'); } } | Oslo is in Norway Stockholm is in Sweden Copenhagen is in Denmark  |

3. Loop Throuh the Values (Perulangan melalui Nilai-Nilai)  
   Lakukan perulangan untuk ambil semua value yang ada dalam map hanya jika perlu nilainya saja tidak butuh keynya.  
   

| Contoh | Hasil |
| :---- | :---- |
| void main() {  var scores \= {'Tom': 85, 'Anna': 92, 'Linus': 78};  var total \= 0;  for (var score in scores.values) {  total \+= score;  } print('Total: \$total'); }  | Total: 225 |

4. Loop Through the Entries  
   Dalam map, satu entry adlah pasangan antara satu key dan satu value.  
   

| Contoh | Hasil |
| :---- | :---- |
| void main() {  var scores \= {'Tom': 85, 'Anna': 92, 'Linus': 78};  for (var entry in scores.entries) {  print('\${entry.key} got \${entry.value} points'); } }  | Tom got 85 points Anna got 92 points Linus got 78 points   |

   Ini bisa jadi pilihan yang terbaik jika kita butuh key dan value, kita juga bisa pakai if di dalam perulangan.

     

| Contoh | Hasil |
| :---- | :---- |
| void main() {  var stock \= {'apples': 12, 'pears': 0, 'kiwis': 5};  for (var entry in stock.entries) {  if (entry.value \== 0\) {  print('\${entry.key} are sold out');  }  }  }  | pears are sold out  |

   

