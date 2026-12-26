Nama: Shanaya Maudy Ayunda  
Kelas: 3C  
NIM: 1251170085

# CSS Position dan CSS Z-Index

**A. CSS Static dan Relative Position**

   Properti position di CSS dipakai untuk mengatur letak elemen di halamn web, termasuk nimpa alur normal dokumen kalau perlu. Nilai utamanya ada static, relative, fixed, absoloute, dan sticky dan posisinya diatur pakai top, right, bottom, dan left.  

1. Position: static (Bawaan): Semua elemen HTML pakai nilai ini secara standar dimana elemen ikut alur normal halaman dan tidak terpengaruh oleh  top, bottom, left, maupun right.  

2. Position: relative :  Elemen tetap mengacu pada posisi aslinya di alur dokumen, tetapi bisa digeser makai top, right, bottom, atau left misalnya left: 3px menggeser ke kanan. Konten yang lain tidak bakal mengisi ruang kosong bekas posisi  aslinya.   

**B. CSS Fixed and Absolute Position**

1. position: fied : Mengacu pada viewprt (area layar yang terlihat) jadi elemen tetap diam di tempat meski halaman di gulir dan tidak meninggalkan ruang kosong di alur dokumen. Contohnya kotak di pojok kanan bawah (bottom: 0; right: 0;).  

2. Position: absolute : Mnegacu pada elemn leluhur terdekat yang punya position selain static : jika tidak ada, acuannya adalah body dokumen dan ikut bergerak saat digulir atau discroll. Elemen ini keluar dari alur normal dokumen dan bisa numpuk elemen lain (sering dipakai buat naru teks di atas gambar).  

**C. CSS Sticky Position**

   position: sticky memadukan relative dan fixed: awalnya ikut mengalir normal, lalu “menempel” saat mencapai batas scroll tertentu. Agar berfungsi, minimal satu properti arah ( top, right, bottom, atau left) harus diisi.  
   Contoh penggunaan umumnya: header navigasi, sidebar, atau judul tabel yang tetap terlihat saat di-scroll.

| Fitur  | position: sticky  | position: fixed |
| :---- | :---- | :---- |
| Perilaku awal | Seperti relative | Selalu menempel ke viewport |
| Ruang di dokumen  | Menempati ruang di awal | Tidak menempati ruang  |
| Saat di-scroll | Menempati setelah melewati batas | Selalu tetap |
| Batas wadah | Mengikuti batas induk (parent)  | Tidak, selalu rela viewport |

   Ringkasan Properti Terkait

- Position : menentukan jenis penempatan elemen  
- top, right, bottom. left : mengatur tepi atau jarak kotak yang diposisikan.  
- clip : memotong  elemen yang berposisi
  
**D. CSS Z-Index**

   Properti z-index mengatur urutan tumpukan (stack order) elemen, yaitu menentukan elemen mana yang berada di depan atau di belakang saat tumpang tindih. Nilainya bisa positif maupun negatif, semakin besar angkanya, semakin di depan posisinya.  
- z-index hanya berlaku pada elemen yang punya position selain static (relatice, absolute, fixed, sticky) serta flex item (anak langsung dari elemen display: flex)  
- Jika beberapa elemen tumpang tindih tanpa z-index, urutan tampilannya mengikuti urutan penulisan di kode HTML.  

Contoh 1: Gambar di Belakang Teks   
Memberi z-index: -1 yang berposisi absolute membuat gambar turun ke belakang teks  

Contoh 2: Mengatur Urutan Kotak  
Didalam container (position: relative) terdapat tiga kotak dengan urutan tumpukan dari paling depan ke paling belakang:  
- . gray-box (z-index: 3)- paling depan  
- . green-box (z-index: 2)- di tengah  
- . black-box (z-index: 1)- paling belakang

**E. Contoh Penerapan**

**A. CSS Position**

**1. Position Static**

Contoh untuk mengatur elemen agar mengikuti urutan normal halaman web

**Source Code**

```html
<!DOCTYPE html>
<html>
<head>
<style>
.static {
  position: static;
  border: 3px solid green;
  padding: 10px
} 
</style>
</head>
<body>

<h2>Contoh Position Static</h2>

<div class="static">
  Ini adalah kotak dengan posisi static.
</div>

<p>Elemen mengikuti urutan normal halaman.</p>

</body>
</html>
```
**Penjelasan:** Kotak akan muncul sesuai urutan HTML karena di posisi ini tidak terpengaruh oleh properti top,right, bottom, dan left.

**2. Position Relative**

Contoh untuk menggeser elemen dari posisi aslinya tanpa menghilangkan ruang awalnya.

**Source Code**

```html
<!DOCTYPE html>
<html>
<head>
<style>
.relative {
  position: relative;
  left:40px;
  border: 3px solid blue;
  padding:10px;
  widtg:250px;
}
</style>
</head>
<body>

<h2>Contoh Position Relative</h2>

<div class="relative"c>
  Kotak ini menggeser ke kanan 40px.
</div>

<p>Ini adalah paragraf berikutnya.</p>

</body>
</html>
```
**Penjelasan:** Ruang kosong akan dipertahankan tapi kotak bergeser 40 piksel ke kanan dari posisi awalnya

**3. Position Absolute**

Contoh untuk meenmpatkan elemen pada posisi tertentu berdasarkan elemn induk yang memilki posisi selain static.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
<style>
.container {
  position: relative;
  width:350px;
  heigt: 200px;
  border: 3px solid green;
}

.absolute {
  position: absolute;
  top: 50px;
  right: 20 px;
  background-color: lightblue;
  padding: 15px;
}
</style>
</head>
<body>

<h2>Contoh Position Absolute</h2>

<div class="container"c>
  Kotak Induk

  <div class="absolute"
    Kotak Absolute
  </div>
</div>

</body>
</html>
```

**Penjelasan:** Disini kotak absolute ditempatkan 50 piksel dari bagian atas dan 20 piksel dari bagian kanan kotak induk. Elemen absolute keluar dari alur normal dokumen jadi dapat menumpuk elemen lain.

**4. Position Fixed**

Contoh untuk mengatur elemen agar mengikuti urutan normal halaman web

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
<style>
.fixed {
  position: fixed;
  bottom: 10px;
  right: 10px;
  background-collor: lightgreen;
  border: 2px solid green;
  padding: 15 px;
}
</style>
</head>
<body>

<h2>Contoh Position Fixed</h2>

<p>Gulir halaman ke bawah untuk melihat hasilnya.</p>

<div style="height 1000px;">
  Konten halaman web
</div>

<div class=fixed">
  Tombol Tetap
</div>
  
</body>
</html>
```

**Penjelasan:** Kotak akan tetap berada di pojok kanan bawah layar walaupun halaman discroll. Posisi fixed mengacu pada area layar yang kelihatan.

**5. Position Sticky**

Contoh membuat elemen menempel pada posisi tertentu ketika halaman discroll melewati batas yang ditentukan.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
<style>
.sticky {
  position: sticky;
  top: 0;
  background-collor: lightgreen;
  padding: 15 px;
  border: 2px solid green;
}

.content {
  height: 1000px;
}
</style>
</head>
<body>

<h2>Contoh Position sticky</h2>

<div class="sticky">
  Menu Navigasi
</div>

<div class="content">
  <p>Gulir halaman untuk melihat efek sticky.</p>
  <p>Menu navigasi akan menempel di bagian atas.<p>
</div>
  
</body>
</html>
```
**Penjelasan:** Pada mulanya menu mengikuti alur halaman seperti relative tapi ketika halman digulir hingga mencapai bagian atas menu akan menempel karena menggunakan top:0.

**B. CSS Z-Index**

**1. Z-Index Positif**

Contoh untuk membuat elemen berada di depan elemen lainnya.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
<style>
.static {
    position: static;
    border: 3px solid green;
    padding: 10px;
}
</style>
</head>
<body>

<h2>Contoh Position Static</h2>

<div class="static">
    Ini adalah kotak dengan posisi static.
</div>

<p>Elemen mengikuti urutan normal halaman.</p>

</body>
</html>
```

**Penjelasan:** Kotak 2 bakal tampil di depan kotak 1 karena ada nilai z-index:2 sedangkan kotak 1 punya nilai z-inde: 1.

**2. Z-Index Negatif**

Contoh menempatkan elemen di belakang elemen lainnya.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
<style>
.relative {
    position: relative;
    left: 40px;
    border: 3px solid blue;
    padding: 10px;
    width: 250px;
}
</style>
</head>
<body>

<h2>Contoh Position Relative</h2>

<div class="relative">
    Kotak ini bergeser ke kanan 40px.
</div>

<p>Ini adalah paragraf berikutnya.</p>

</body>
</html>
```

**Penjelasan:** Kotak yang warnanya pink menggunakan z-index: -1 jadi dotaruh di belakang teks.

**3. Mengatur 3 Kotak dengan Z-Index**

Contoh untuk mengatur tiga elemen yang saling bertumpuk

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
<style>
.container {
    position: relative;
    width: 350px;
    height: 200px;
    border: 3px solid green;
}

.absolute {
    position: absolute;
    top: 50px;
    right: 20px;
    background-color: lightblue;
    padding: 15px;
}
</style>
</head>
<body>

<h2>Contoh Position Absolute</h2>

<div class="container">
    Kotak Induk

    <div class="absolute">
        Kotak Absolute
    </div>
</div>

</body>
</html>
```
**Penjelasan:** Kotak 3 tampil paling depan karena memiliki nilai z-index: 3. Kotak 2 ada ditenagh dan kotak 1 paling belakang.

**4. Z-Index pada Gmabar dan Teks**

Contoh untuk menampilkan teks di atas gambar seperti tulisan pada banner website.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
<style>
.fixed {
    position: fixed;
    bottom: 10px;
    right: 10px;
    background-color: lightgreen;
    border: 2px solid green;
    padding: 15px;
}
</style>
</head>
<body>

<h2>Contoh Position Fixed</h2>

<p>Gulir halaman ke bawah untuk melihat hasilnya.</p>

<div style="height: 1000px;">
    Konten halaman web.
</div>

<div class="fixed">
    Tombol Tetap
</div>

</body>
</html>
```

**Penjelasan:** Teks bakal tampil di depan kotak gambar karena memiliki nilai z-index: 2, sedangkan gambar punta nilai z-index: 1.

**5. Z-Index Tanpa Nilai**

Contoh untuk melihat urutan elemen yang bertumpuk tanpa pakai properti z-index

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
<style>
.container {
  position: relative;
}

.box1 {
  position: absolute;
  background-color: lightblue;
  width: 150px;
  height: 100px;
  top: 50;
  left: 50 px;
}

.box2 {
  position: absolute;
  background-color: lightgreen;
  width: 150px;
  height: 100px;
  top: 80;
  left: 100 px;
}
</style>
</head>
<body>

<h2>Contoh Tanpa Z-Index</h2>

<div class="container">
  <div class="box1>Kotak 1</div>
  <div class="box1>Kotak 2</div>
</div>

</body>
</html>
```


**Penjelasan:** Karena kedua kotak tidak menngnakan z-idex jadi urutan tampilnya mengikuti urutan eleen dalam HTML. Kotak 2 akan tampil di depan karena ditulis setelah kotak 1
