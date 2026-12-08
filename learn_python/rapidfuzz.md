# Cara Kerja Python RapidFuzz



**Python RapidFuzz bekerja dengan menghitung tingkat kemiripan (skor 0–100) antara dua string menggunakan algoritma jarak edit (*edit distance*) yang dieksekusi secara langsung di atas kode C++ berkecepatan tinggi.** Pustaka ini membandingkan teks secara perkiraan (*fuzzy matching*) sehingga tetap mampu mengenali kesamaan meskipun terdapat *typo*, perbedaan urutan kata, atau karakter yang hilang.



## 1. Mesin Utama: Perhitungan Jarak Edit (C++)

Di balik layar, RapidFuzz tidak menjalankan perulangan murni di Python yang lambat, melainkan melempar pemrosesan ke **ekstensi C++** menggunakan algoritma seperti *Levenshtein*, *Indel*, atau *Jaro-Winkler*.



- **Cara menghitung:** Algoritma menghitung jumlah operasi minimum (penyisipan, penghapusan, atau penggantian karakter) yang dibutuhkan untuk mengubah String A menjadi String B.

- **Normalisasi skor:** Jumlah perubahan tersebut kemudian dikonversi menjadi persentase kemiripan antara **0** (sama sekali berbeda) hingga **100** (identik persis).

- **Optimasi memori & *bit-parallelism*:** RapidFuzz memanfaatkan operasi tingkat bit (*bit-parallel*) pada CPU untuk membandingkan banyak karakter sekaligus, membuatnya ribuan kali lebih cepat dibandingkan pustaka bawaan Python seperti `difflib`.



## 2. Tahapan Pemrosesan Teks (`rapidfuzz.fuzz`)

Sebelum atau saat menghitung skor, modul `fuzz` menerapkan strategi pembersihan dan pemecahan teks agar pencocokan lebih fleksibel:



- **Prapemrosesan (`default_process`):** Mengubah semua huruf menjadi huruf kecil (*lowercase*), menghapus tanda baca, dan merapikan spasi berlebih secara opsional.

- **Tokenisasi & Pengurutan (`token_sort_ratio`):** Memecah kalimat menjadi kata-kata (token) lalu mengurutkannya sesuai abjad sebelum dibandingkan. Ini membuat `"Budi Santoso"` dan `"Santoso Budi"` mendapat skor 100.

- **Himpunan Kata (`token_set_ratio`):** Memisahkan kata yang sama dan kata yang berbeda di antara dua string, lalu membandingkan irisannya. Sangat efektif jika salah satu string jauh lebih panjang (misalnya `"PT Maju Jaya"` vs `"PT Maju Jaya Abadi Tbk"`).

- **Pencocokan Substring (`partial_ratio`):** Mencari potongan teks terpendek di dalam teks terpanjang untuk menemukan kecocokan sebagian.



## 3. Pencarian Skala Besar (`rapidfuzz.process`)

Saat mencocokkan satu kata kunci dengan ribuan data di dalam *list* atau *DataFrame*:



- **Penyaringan Awal (`score_cutoff`):** Jika Anda menetapkan batas skor minimal (misalnya `score_cutoff=80`), RapidFuzz akan langsung menghentikan perhitungan di tengah jalan (*early exit*) begitu menyadari dua string mustahil mencapai skor 80.

- **Matriks Paralel (`cdist`):** Menghitung kemiripan antara dua daftar besar sekaligus secara paralel di tingkat C++, memungkinkan pencocokan jutaan kombinasi dalam hitungan milidetik.



## Contoh Alur Kerja dalam Kode



```python

from rapidfuzz import fuzz, process, utils



# 1. Perbandingan langsung dua teks

skor = fuzz.token_sort_ratio("Laptop Asus ROG", "Asus ROG Laptop", processor=utils.default_process)

# Hasil: 100.0



# 2. Mencari kecocokan terbaik dari daftar pilihan

daftar_produk = ["iPhone 15 Pro", "Samsung Galaxy S24", "Xiaomi 14"]

hasil = process.extractOne("ipone 15 pro", daftar_produk, score_cutoff=70)

# Hasil: ('iPhone 15 Pro', 96.0, 0) -> (teks_cocok, skor, indeks)

```



