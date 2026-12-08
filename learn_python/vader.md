# Cara Kerja VADER di NLP



**VADER** (*Valence Aware Dictionary and sEntiment Reasoner*) bekerja menggunakan pendekatan **berbasis leksikon (kamus) dan aturan sintaksis** untuk mengukur polaritas (positif/negatif) serta intensitas emosi dalam teks, khususnya teks pendek dari media sosial. 



Berbeda dengan model *machine learning* tradisional yang harus dilatih terlebih dahulu menggunakan data berlabel, VADER sudah memiliki kamus bawaan dan aturan heuristik yang siap pakai.



## 1. Kamus Sentimen (Sentiment Lexicon)

VADER memiliki daftar ribuan fitur leksikal (kata, bahasa gaul/*slang*, akronim, emotikon, dan emoji) yang sudah diberi skor valensi oleh penilai manusia dalam rentang **-4** (sangat negatif) hingga **+4** (sangat positif), dengan **0** sebagai netral.

* **Contoh skor dasar:** Kata seperti *"love"* atau *"amazing"* memiliki skor positif tinggi, sementara *"hate"* atau *"terrible"* memiliki skor negatif tinggi.

* **Dukungan simbol:** Emoji seperti 😊 atau singkatan seperti *"LOL"* sudah terdaftar langsung dengan bobot sentimennya masing-masing.



## 2. Lima Aturan Heuristik (Sintaksis & Konteks)

Untuk menangkap nuansa bahasa sehari-hari, VADER tidak hanya menjumlahkan skor kata, tetapi juga menyesuaikan bobotnya berdasarkan lima aturan tata bahasa:

- **Tanda baca (*Punctuation*):** Penggunaan tanda seru (contoh: *"Bagus!!!"*) akan meningkatkan intensitas sentimen tanpa mengubah arah polaritasnya.

- **Huruf kapital (*Capitalization*):** Kata yang ditulis dengan huruf besar semua (contoh: *"Produk ini LUAR BIASA"*) dianggap memiliki penekanan emosi yang lebih kuat dibandingkan huruf kecil.

- **Kata penguat/pelemah (*Degree Modifiers*):** Kata keterangan seperti *"sangat"* (*very*) atau *"benar-benar"* (*really*) akan menaikkan skor kata sifat di sebelahnya, sedangkan kata seperti *"agak"* (*kind of*) akan menurunkannya.

- **Kata penghubung kontras (*Conjunctions*):** Kehadiran kata *"tapi"* (*but*) menggeser fokus sentimen; bagian kalimat setelah kata *"tapi"* akan diberi bobot yang jauh lebih dominan dibandingkan bagian sebelumnya.

- **Negasi (*Negation*):** VADER memeriksa hingga tiga kata sebelum kata bersentimen untuk mendeteksi pembalik makna (seperti *"tidak"* atau *"bukan"*), lalu membalikkan polaritas skornya (misalnya *"tidak buruk"* berubah menjadi sedikit positif).



## 3. Perhitungan Skor Akhir (Output)

Saat menganalisis sebuah kalimat melalui fungsi seperti `polarity_scores` di pustaka Python [NLTK](https://nltk.org) atau `vaderSentiment`, VADER menghasilkan empat metrik utama:



| Metrik | Rentang Nilai | Fungsi |

| :--- | :--- | :--- |

| **`pos` (Positif)** | `0` hingga `1` | Proporsi teks yang mengandung sentimen positif. |

| **`neu` (Netral)** | `0` hingga `1` | Proporsi teks yang bersifat netral. |

| **`neg` (Negatif)** | `0` hingga `1` | Proporsi teks yang mengandung sentimen negatif. |

| **`compound`** | `-1` hingga `+1` | Skor gabungan yang telah dinormalisasi untuk menentukan sentimen keseluruhan. |



**Cara membaca skor `compound`:**

- **Positif:** `compound >= 0.05`

- **Netral:** `-0.05 < compound < 0.05`

- **Negatif:** `compound <= -0.05`



## 4. Kelebihan dan Keterbatasan

- **Kelebihan:** Sangat cepat, ringan, tidak membutuhkan data latih, dan bekerja optimal pada data media sosial tanpa perlu *preprocessing* berat (seperti menghapus tanda baca atau huruf kapital, karena justru dibutuhkan oleh aturan VADER).

- **Keterbatasan:** Kamus bawaannya dirancang khusus untuk **bahasa Inggris** (untuk teks bahasa Indonesia, teks biasanya perlu diterjemahkan dulu atau kamusnya dimodifikasi), serta kurang akurat dalam mendeteksi sarkasme yang kompleks.



