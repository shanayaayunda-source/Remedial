Nama: Shanaya Maudy Ayunda  
Kelas: 3C  
NIM: 1251170085

# SQL UNION dan SQL UNION ALL

## SQL UNION dan UNION ALL
### Contoh Basis Data  
Contoh beberapa dari tabel "Customers": 

| CustomerID | CustomerName | ContactName | Adress | City | PostalCode | Country |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Alfreds Futterkiste  | Maria Anders  | Obere Str. 57  | Berlin  | 12209  | Germany |
| 2 | Ana Trujillo Emparedados y helado  | Ana Trujillo  | Avda. de la Constitución 2222  | México D.F.  | 05021 | Mexico |
| 3 | Antonio Moreno Taquería  | Antonio Moreno  | Mataderos 2312  | México D.F.  | 05023 | Mexico |

Dan pilihan dari tabel "Suppliers"

| SupplierID | SupplierName | ContactName | Address | City | PostalCode | Country |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Exotic Liquid  | Charlotte Coope  | 49 Gilbert St  | London  | EC1 4SD  | UK  |
| 2 | New Orleans Cajun Delights  | Shelley Burke  | P.O. Box 78934  | New Orlean  | 70117  | USA  |
| 3 | Grandma Kelly’s Homestead | Regina Murphy | 707 Oxford Rd. | Ann Arbor | 48104 | USA |

## A SQL UNION Operator
1. Pengertian SQL UNION  
   UNION adalah perintah pada SQL yang digunakan untuk menggabungkan hasil dari dua atau lebih perintah SELECT menjadi satu hasil data. Structured Query Language atau disingkat SQL merupakan bahasa yang dipakai untuk mengelola dan mengambil data dari database. Union itu membuat baris data yang sama secara otomatis akan dihilangkan sehingga baris yang ditampilkan hnaya muncul sekali.  
2. Syarat UNION  
   Pertama, jumlah kolom harus sama setiap perintah SELECT harus mengambil jumlah kolom yang sama. Kedua, tipe data kolom yang posisinya berpasangan  harus serupa, .misalnya teks dengan teks dan angka dengan angka. Ketiga urutan kolom harus sama, karena posisi kolom yang digabungkan akan mengikuti urutan pada query.  
3. Sintaks atau Penulisan UNION:
```sql
    SELECT column_name FROM table1
    UNION
    SELECT column_name FROM table2; 
```
   Dari sintaks tersebut prosesnya yaitu, ambil data dari kolom yang dipilih pada tabel pertama, Lalu gabungkan dengan data dari tabel kedua selanjutnya hilangkan baris yang sama atau yang duplikat.

5. Contoh SQL UNION  
   SQL berikut menghasilkan daftar negara yang unik (berbeda) dari tabel "Customers" maupun tabel "Suppliers".

   SELECT Country FROM Customers   
   UNION   
   SELECT Country FROM Suppliers ORDER BY Country; 

	Tabel hasilnya:

| Country |
| :---- |
| Germany |
| UK |
| USA |
| Mexico |

Hasilnya akan berurutan karena ada perintah ORDER by Country. Jika beberapa customers atau suppliers berasal dari negara yang sama, setiap negara hanya akan dicantumkan satu kali, karena UNION hanya memilih nilai-nilai yang unik (berbeda). Gunakan UNION ALL jika ingin menyertakan nilai-nilai duplikat juga.

5. Union dengan WHERE   
   Where adalah perintah untuk menyaring data tertentu yang bisa dipakai dengan UNION. Contohnya
```sql
   SELECT City, Country FROM Customers   
   WHERE Country='Germany' UNION  
   SELECT City, Country FROM Suppliers   
   WHERE Country='Germany' ORDER BY City
```
   Perintah ini dipakai untuk mengambil daftar nama kota dan negara dari dua tabel sekaligus, yaitu tabel customers dan tabel suppliers, khusus yang berasal dari negara Jerman. Setelah data dari kedua tabel itu terkumpul, perintah UNION akan menggabungkannya dan otomatis membuang data yang kembar agar tidak tercatat dua kali. Terakhir, semua hasilnya akan diurutkan sesuai abjad berdasarkan nama kotanya.   
6. Union dengan AS (Alias)  
   AS dipakai untuk memberikan nama sementara pada kolom atau tabel. Nama sementara ini disebut alias. Contohnya
```sql
   SELECT 'Customer' AS Type, ContactName, City, Country   
   FROM Customers UNION   
   SELECT 'Supplier', ContactName, City, Country   
   FROM Suppliers 
```
   Perintah tersebut digunakan untuk menggabungkan daftar nama, kota, dan negara dari dua tabel berbeda, yaitu tabel Customers dan Suppliers yang menjadi satu daftar panjang ke bawah. Karena keduanya disatukan, ditambahkan kolom label buatan bernama Type supaya kamu tetap bisa membedakan mana yang berasal dari pelanggan dengan tulisan Customer' dan mana yang dari pemasok dengan tulisan 'Supplier'. Penggunaan kata kunci UNION juga secara otomatis membuang baris yang datanya kembar persis, sehingga hasil akhirnya bersih dan tidak ada duplikat.

## B. SQL UNION ALL Operator

1. Pengertian SQL UNION All  
   Merupakan perintah SQL yang dipakai untuk menggabungkan hasil dari dua atau lebih perintah SELECT dengan tetap mempertahankan semua baris, termasuk data yang duplikat.  
2. Syarat Penggunaan UNION ALL  
   Pertama jumlah kolom pada setiap SELECT harus sama, kedua tipe data kolom harus serupa, ketiga urutan kolom harus sama.  
3. Sintaks atau penulisan UNION ALL
```sql
   	SELECT column_name(s) FROM table1 
   	UNION ALL  
   	SELECT column_name(s) FROM table2; 
```
   Cara kerjanya Pertama, database mengambil data dari tabel pertama, lalu melanjutkan pengambilan data dari tabel kedua. Setelah itu, kedua hasil tersebut digabungkan menjadi satu daftar. Semua baris data tetap ditampilkan secara utuh, termasuk data yang memiliki nilai sama.  
5. UNION ALL dengan WHERE  
   Fungsinya adalah menyaring data terlebih dahulu sebelum menggabungkannya. Contohnya.

   SELECT City, Country FROM Customers  
   WHERE Country='Germany'  
   UNION ALL  
   SELECT City, Country FROM Suppliers  
   WHERE Country='Germany'  
   ORDER BY City;

   Di sini kita menambahkan WHERE untuk menampilkan semua kota di Jerman dari tabel 'Customers' maupun 'Suppliers'. Perintah tersebut berfungsi untuk mengambil dan menggabungkan daftar kota di Jerman dari dua tabel berbeda. Pertama, sistem mengambil kolom City dan Country dari tabel Customers dengan penyaringan khusus untuk negara Jerman (Germany). Selanjutnya, operator UNION ALL digunakan untuk menggabungkan data tersebut dengan hasil pengambilan kolom yang sama pada tabel Suppliers yang juga khusus berasal dari negara Jerman. Terakhir, seluruh data gabungan tersebut diurutkan berdasarkan nama kota (City) agar lebih rapi dan mudah dibaca. 

## C. Contoh penggunaan SQL UNION dan UNION ALL 
Database Industri_Buku  
Tabel Penerbit

| PenerbitID | NamaPenerbit | NamaKontak | Alamat | Kota | KodePos | Negara |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Pustaka Ilmu | Andi Wijaya | Jl. Merdeka No. 10 | Jakarta | 10110 | Indonesia |
| 2 | Cahaya Aksara | Sinta Dewi | Jl. Asia Afrika No. 5 | Bandung | 40111 | Indonesia |
| 3 | Bintang Literasi | Rudi Hartono | Orchad Road No. 5 | Singapura | 23881 | Singapura |
| 5 | Nusa Media | Dina Putri | Bukit Bintang No. 3 | Kuala Lumpur | 55100 | Malaysia |
| 5 | Pelia Pustala | Fajar Nugraha | Sukhumvit Road No. 12 | Bangkok | 10330 | Thailand |

Tabel Distributor

| DistributorID | NamaDistributor | NamaKontak | Alamat | Kota | KodePos | Negara |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Mitra Buku | Budi Santoso | Jl.Diponegoro No.4 | Jakarta | 10110 | Indonesia |
| 2 | Distribusi Cerdas | Rina Amelia | Petailing Street No. 7 | Kuala Lumpur | 50000 | Malaysia |
| 3 | Sarana Pustaka | Dedi Kurniawan | Orchad Road No. 15 | Singapura | 238801 | Singapura |
| 4 | Literasi Mandiri | Maya Sari | Jl. MalioboroNo. 6 | Yogyakarta | 55213 | Indonesia |
| 5 | Karya Distribusi | Rizal Pratama | Rama IV Road No. 20 | Bangkok | 10500 | Thailand |

**1. UNION menggabungkan Daftar Negara** 

Sintaks SQL
```sql
   SELECT Negara FROM Penerbit  
   UNION  
   SELECT Negara FROM Distributor;
```
   Hasil

| Negara |
| :---- |
| Indonesia |
| Singapura |
| Malaysia |
| Malaysia |

Penjelasan:  
Perintah ini digunakan untuk menggabungkan data negara dari tabel Penerbit dan Distributor. Karena menggunakan UNION, data negara yang sama hanya ditampilkan satu kali. Contohnya, Indonesia yang terdapat pada kedua tabel tidak akan ditampilkan berulang kali. 

**2. UNION dengan ORDER BY**
   
   Sintaks SQL
```sql
   SELECT Kota FROM Penerbit  
   UNION  
   SELECT Kota FROM Distributor  
   ORDER BY Kota;
```
   Hasil

| Kota |
| :---- |
| Bandung |
| Bangkok |
| Jakarta |
| Kuala Lumpur |
| Singapura |
| Yogyakarta |

Penjelasan:  
Perintah ini dipakai buat menggabungkan daftar kota dari tabel Penerbit dan Distributor. Penggunaan UNION membuat kota yang sama hanya muncul satu kali. Sementara itu, ORDER BY Kota digunakan untuk mengurutkan hasil berdasarkan nama kota secara alfabetis.  

**3. UNION dengan WHERE**
   
   Sintaks SQL
```sql
   SELECT NamaPenerbit AS NamaPerusahaan, Kota, Negara  
   FROM Penerbit  
   WHERE Negara = 'Indonesia'  
   UNION  
   SELECT NamaDistributor, Kota, Negara  
   FROM Distributor  
   WHERE Negara = 'Indonesia';
```
Hasil

| NamaPerusahaan | Kota | Negara |
| :---- | :---- | :---- |
| Pustaka Ilmu | Jakarta | Indonesia |
| Cahaya Aksara | Bandung | Indonesia |
| Mitra Buku | Jakarta | Indonesia |
| Literasi Mandiri | Yogyakarta | Indonesia |

		

Penjelasan:  
Contoh ini memakai WHERE untuk nyaring data perusahaan yang berada di Indonesia. Setelah data disaring dari kedua tabel, hasilnya digabungkan menggunakan UNION. Jadi, hanya perusahaan yang berasal dari Indonesia yang ditampilkan. 

**4. UNION dengan AS (Alias)**  
   
   Sintaks SQL
``` sql
   SELECT   
   'Penerbit' AS Jenis,  
   NamaPenerbit AS NamaPerusahaan,  
   Kota,  
   Negara,  
   FROM Penerbit  
   UNION  
   SELECT   
   'Distributor',   
   Kota,   
   Negara  
   FROM Distributor;
```
   Hasil: 

| Jenis | NamaPerusahaan | Kota | Negara |
| :---- | :---- | :---- | :---- |
| Penerbit | Pustaka Ilmu | Jakarta | Indonesia |
| Penerbit | Cahaya Aksara | Bandung | Indonesia |
| Penerbit | Bintang Literasi | Singapura | Singapura |
| Penerbit | Nusa Media | Kuala Lumpur | Malaysia |
| Penerbit | Pelita Pustaka | Bangkok  | Thailand |
| Distributor | Mitra Buku | Jakarta | Indonesia |
| Distributor | Distribusi Cerdas | Kuala Lumpur | Malaysia |
| Distributor | Sarana Pustaka | Singapura | Singapura |
| Distributor | Literasi Mandiri | Yogyakarta | Indonesia |
| Distributor | Karya Distribusi | Bangkok | Thailand |
  

Penjelasan:  
Contoh ini menggunakan AS untuk memberikan nama sementara pada kolom. Kolom Jenis dipakai untuk menunjukkan asal data, yaitu Penerbit atau Distributor. Sementara itu, NamaPerusahaan digunakan sebagai nama kolom sementara yang menampung nama perusahaan dari kedua tabel jadi data dari kedua tabel dapat digabungkan sekaligus dibedakan berdasarkan jenis perusahaannya.

**5. UNION ALL untuk Menggabungkan Daftar Negara**
  
   Sintaks SQL
``` sql
   SELECT Negara FROM Penerbit  
   UNION ALL  
   SELECT Negara FROM Distributor;
```
   Hasil

| Negara |
| :---- |
| Indonesia |
| Indonesia |
| Singapura |
| Malaysia |
| Thailand |
| Indonesia |
| Malaysia |
| Singapura |
| Indonesia |
| Thailand |

Penjelasan:  
Nama-nama negara seperti Indonesia, Singapura, Malaysia, dan Thailan tetap ditampilkannya sesuai dengan jumlahnya karena perintah diatas diapaki untuk gabungin seluruh data negaa dari tabel Penerbit dan Distributor. Bedanya UNION dengan UNION ALL kalau UNION ALL tidak menghilangkan data yang sama. 

