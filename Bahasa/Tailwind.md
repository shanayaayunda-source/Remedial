Nama: Shanaya Maudy Ayunda  
Kelas: 3C  
NIM: 1251170085  

# Tailwindcss Tata Letak Top, Right, Bottom, Left, dan Z-Index

**A. Top / Right / Bottom / Left**   
1. Pengertian  
   Merupakan fungsi utilitas untuk mengatur atau penempatan elemen yang menggunakan pengaturan posisi (*Positioned elements*). Fungsi ini mengatur letak suatu elemen pada halaman website. Tailwind CSS menyediakan class khusus agar kita tidak perlu menuliskan CSS secara manual satu per satu.  
2. Usage (Penggunaan)  
   Gunakan utilitas {top\|right\|bottom\|left\|insert}-0 untuk menempatkan elemen yang memiliki posisi absolut (*absolute positioning*) pada salah satu sisi elemen induk terdekat yang memiliki pengaturan posisi. Class ini digunakan untuk menentukan posisi sebuah elemen berdasarkan sisi elemen induknya. Selain mengatur posisi menggunakan top, right, bottom, dan left, kita juga bisa mengatur jarak elemen menggunakan padding, yaitu jarak antara isi elemen dengan batas bagian dalam elemen dan margin mengatur jarak antara suatu elemen dengan elemen lainnya.  
3. Responsive  
   Untuk mengatur posisi elemen hanya pada ukuran layar tertentu, tambahkan awalan {screen}: pada class pengaturan posisi yang sudah tersedia. Responsive adalah kemampuan tampilan website untuk menyesuaikan ukuran layar perangkat, misalnya komputer, tablet, dan HP.   
4. Bagian Customizing (Penyesuaian)  
   Secara default, Tailwind menyediakan utilitas top, right, bottom, left, dan inset dengan berbagai pilihan ukuran jarak bawaan, seperti auto, full, serta beberapa nilai pecahan. . Namun, pengembang juga bisa mengubah atau menambahkan ukuran tersebut sesuai kebutuhan melalui file konfigurasi tailwind.config.js.   
5. Negative Values (Nilai Negatif)  
   Jika ingin menambahkan class posisi bernilai negatif, tambahkan tanda minus (-) pada bagian awal nama class di file konfigurasi.  Nilai negatif digunakan untuk menggeser elemen ke arah luar dari batas posisi normalnya.   
6. Variants (Variasi)  
   Secara default, Tailwind hanya menghasilkan variasi responsif untuk utilitas top, right, bottom, left, dan inset. Namun, dapat juga mengatur variasi tambahan melalui bagian variants pada file tailwind.config.js, misalnya untuk mengaktifkan variasi hover dan focus.  
7. Disabling (Menonaktifkan)  
   Jika tidak ingin menggunakan utilitas top, right, bottom, left, dan inset dalam proyek, maka dapat menonaktifkannya dengan mengatur properti inset menjadi false pada bagian corePlugins di file konfigurasi.  

**B. Z-Index**  
   Utilitas z-{index} dipakai ubtuk mengatur urutan tumpukan (stack order / posisi 3D) elemen di layar tanpa terikat urutan tampilnya di kode.  
1. Daftar Kelas Bawaan   

| Class | Properties |
| :---- | :---- |
| z-0 | z-Index: 0; |
| z-10 | z-Index: 10; |
| z-20 | z-Index: 20; |
| z-30 | z-Index: 30; |
| z-40 | z-Index: 40; |
| z-50 | z-Index: 50; |
| z-auto | z-Index: auto; |

2. Penggunaan dan Pengaturan lanjutan  
- Responsif: Tambahin awalan breakpoint seperti md:z-50 agar z-50 aktif mulai ukuran layar menengah ke atas  
- Kustomisasi skala: Ubah, tambah, atau hapus nilai bawaan melalui bagian theme.zIndex di tailwind.config.js   
- Nilai negatif: Kasih tanda minus di awal kunci konfigurasinya misal ‘-10’ jadi Tailwind menghasilkan kelas \-z-10.  
- Varian: Secara bawaan hanya responsive, focus-within, dan focus yang dibuat; varian lain seperti hover dan active bisa ditambhkan lewat variants.extend.zIndex.  
- Menonaktifkan: Atur corePlugins.zIndex jadi false jika fitur ini tidak dipakai.

**C. Contoh**

**1. Mengatur Posisi Elemen dengan TOP dan Left**

Contohnya dipakai ketika meletakkan sebuah kotak di bagian kiri atas elemen induknya

**Source Code**

```html
<div class="relative bg-gray-200 h-40">
  <div class="absoloute top-0 left-0 bg-blue-500 text-white p-4">
      Kotak pertama
  </div>
<div>
```

**Penjelasan:** Class relative digunakan di elemen induk sebagai acuan posisi. Lain dengan hal absoloute membuat kotak dapat diatur posisinya secara khusus. Class top-0 nempatin kotak di sisi atas dan left-0 di sisi kiri

**2. Mengatur Posisi Elemen dengan Inset**

Digunakan untuk membuat sebuah kotak memenuhi area elemen induknya

**Source Code**

```html
<div class="relative bg-gray-200 h-40">
  <div class="absoloute inset-0 left-0 bg-green-500 text-white p-4">
      Kotak memenuhi area
  </div>
<div>
```

**Penjelasan:** Kotak bakal menuhin seluruh area elemen induknya ketika class inset-0 diatur buat posisi elemen dari empat sisi sekaligus yaitu di top,right,bottom dan left dengan nilai 0.


**3. Mengatur Posisi Secara Responsive**

Contohnya buat mengubah posisi kotak berdasarkan ukuran layar.

**Source Code**

```html
<div class="relative bg-gray-200 h-40">
  <div class="absoloute top-0 left-0 md:top-10 bg-purple-500 text-white p-4">
      Kotak responsive
  </div>
<div>
```

**Penjelasan:** Class top-0 dan left-0 membuat kotak di bagian kiri atas di ukuran layar biasa. Sedangkan md:top-10 dan md:left-10 bakal ngubah posiisnya saat layar mencapai ukuran medium atau lebih besar. Awalan md: itu breakpoint untuk pengaturan responsive.

**4. Menggunakan Negative Values**

Contoh untuk menggeser kotak ke arah luar dari batas elemn induknya

**Source Code**

```html
<div class="relative bg-gray-200 h-40">
  <div class="absoloute -top-0 left-4 bg-red-500 text-white p-4">
      Kotak bergeser
  </div>
<div>
```

**Penjelasan:** Disini -top-4 itu nilai negatif yang bikin kotak bergeser ke arah atas melewati batas posisi awalnya nah kalau left-4 untuk ngatur jarak kotak dari sisi elemen induk.

**5. Mengatur Urutan Elemen dengan Z-Index**

Contih untuk menentukan kotak mana yang tampil di depan ketika beberapa elemen saling numpuk

**Source Code**

```html
<div class="relative h-40 bg-gray-200">
  <div class="absoloute top-4 left-4 z-10 bg-blue-500 text-white p-4">
      Kotak 1
  </div>

<div class="absoloute top-8 left-12 z-20 bg-green-500 text-white p-4">
      Kotak 2
  </div>

<div class="absoloute top-12 left-20 z-30 bg-red-500 text-white p-4">
      Kotak 3
  </div>
```

**Penjelasan:** Class z-10,z-20, dan z-30 digunakan untuk mengatur urutan tumpukan elemen. Jadi semakin besar nilai z-index bakal semakin tinggi juga prioritas elemen untuk tampil di depan elemen lain dalam hal penumpukan yang sama. Jdi di contoh ini kotak 3 punya nilai paling besar jadi berada di lapisan paling depan.


