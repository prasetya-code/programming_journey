# Cheatsheet Rust Lengkap

Panduan ringkas namun detail untuk bahasa Rust, lengkap dengan contoh penerapan. Cocok untuk pemula hingga menengah.

## 2. Dasar: Variabel & Konstanta

```rust
fn main() {
    let x = 5;               // immutable (default)
    let mut y = 10;          // mutable
    y += 1;

    let z: i32 = 42;         // anotasi tipe eksplisit
    const MAX_USER: u32 = 100;   // konstanta, tipe wajib, huruf kapital
    static NAMA_APP: &str = "Demo"; // static global

    let x = x * 2;           // shadowing: variabel baru dengan nama sama
    let x = x.to_string();   // shadowing boleh mengganti tipe

    println!("{x} {y} {z} {MAX_USER} {NAMA_APP}");
}
```

## 3. Tipe Data

| Kategori              | Tipe                          | Keterangan                        |
|-----------------------|-------------------------------|-----------------------------------|
| Integer bertanda      | `i8 i16 i32 i64 i128 isize`   | default `i32`                     |
| Integer tak bertanda  | `u8 u16 u32 u64 u128 usize`   | `usize` untuk indeks              |
| Float                 | `f32 f64`                     | default `f64`                     |
| Boolean               | `bool`                        | `true` / `false`                  |
| Karakter              | `char`                        | Unicode, 4 byte, kutip tunggal    |
| String                | `String`, `&str`              | owned vs borrowed                 |
| Tuple                 | `(i32, f64, char)`            | ukuran tetap, tipe campur         |
| Array                 | `[i32; 5]`                    | ukuran tetap, di stack            |
| Slice                 | `&[i32]`                      | referensi ke sebagian urutan      |
| Unit                  | `()`                          | nilai kosong                      |

```rust
let angka = 1_000_000;        // pemisah underscore
let hex = 0xff;  let bin = 0b1010;  let byte = b'A';
let f = 3.14_f32;
let huruf = 'R';

// Tuple
let t = (1, 2.5, 'a');
let (a, b, c) = t;            // destructuring
println!("{}", t.0);

// Array & slice
let arr = [1, 2, 3, 4, 5];
let nol = [0; 10];            // sepuluh angka 0
let bagian = &arr[1..4];      // [2, 3, 4]

// Konversi
let a = 300_i32 as u8;        // cast (hati-hati overflow)
let n: i32 = "42".parse().unwrap();
let m = u8::try_from(200_i32).unwrap();
let s: String = 42.to_string();
```

Operator aritmetika: `+ - * / %`, perbandingan: `== != < > <= >=`, logika: `&& || !`, bitwise: `& | ^ << >>`.

Operasi aman overflow: `checked_add`, `wrapping_add`, `saturating_add`, `overflowing_add`.

## 4. String

```rust
let s1: &str = "halo";                 // string literal (borrowed)
let mut s2 = String::from("halo");     // owned, dapat diubah
s2.push_str(" dunia");
s2.push('!');

let gabung = format!("{s1}-{s2}");
let panjang = s2.len();                // byte, bukan jumlah karakter
let jumlah_char = s2.chars().count();

s2.contains("dunia");  s2.starts_with("ha");  s2.replace("halo", "hai");
s2.to_uppercase();     s2.trim();             s2.split(' ').collect::<Vec<_>>();

for c in "abc".chars() { println!("{c}"); }
let irisan = &s2[0..4];                // slicing berbasis byte
```

Format output:

```rust
println!("{}", 5);              // default
println!("{:?}", vec![1, 2]);   // Debug
println!("{:#?}", vec![1, 2]);  // Debug cantik
println!("{:5}|{:<5}|{:^5}|{:>5}", 1, 2, 3, 4); // lebar & rata
println!("{:05}", 42);          // 00042
println!("{:.2}", 3.14159);     // 3.14
println!("{:x} {:b} {:e}", 255, 5, 1500.0);
println!("{nama} umur {umur}", nama = "Budi", umur = 20);
eprintln!("ke stderr");
```

## 5. Fungsi & Control Flow

```rust
fn tambah(a: i32, b: i32) -> i32 {
    a + b                     // tanpa titik koma = nilai kembalian
}

fn main() {
    let hasil = tambah(2, 3);

    // if adalah ekspresi
    let label = if hasil > 4 { "besar" } else { "kecil" };

    // loop dengan nilai kembalian
    let mut n = 0;
    let akhir = loop {
        n += 1;
        if n == 10 { break n * 2; }
    };

    // while
    while n > 0 { n -= 3; }

    // for
    for i in 0..5 { print!("{i} "); }        // 0..4
    for i in 0..=5 { print!("{i} "); }       // 0..5
    for (i, v) in [10, 20].iter().enumerate() { println!("{i}:{v}"); }
    for i in (0..5).rev().step_by(2) { print!("{i} "); }

    // label loop
    'luar: for i in 0..5 {
        for j in 0..5 {
            if i * j == 6 { break 'luar; }
        }
    }

    // if let & while let & let else
    let opsi = Some(3);
    if let Some(v) = opsi { println!("{v}"); }
    let Some(v) = opsi else { return; };
    println!("{label} {akhir} {v}");
}
```

## 6. Ownership, Borrowing & Lifetime

**Tiga aturan ownership:** (1) setiap nilai punya satu owner, (2) hanya satu owner pada satu waktu, (3) nilai dibuang (drop) saat owner keluar scope.

```rust
let a = String::from("hi");
let b = a;                    // MOVE: a tidak valid lagi
// println!("{a}");           // error!
let c = b.clone();            // salin dalam (deep copy)

let x = 5; let y = x;         // tipe Copy (i32, bool, char, f64): disalin otomatis
```

**Borrowing** (referensi):

```rust
fn panjang(s: &String) -> usize { s.len() }        // pinjam read-only
fn tambah_seru(s: &mut String) { s.push('!'); }    // pinjam mutable

let mut s = String::from("halo");
let r1 = &s; let r2 = &s;     // banyak &T boleh
println!("{r1} {r2}");
let r3 = &mut s;              // hanya satu &mut, tidak boleh bersamaan dengan &T
tambah_seru(r3);
```

Aturan: **banyak `&T` ATAU satu `&mut T`**, tidak keduanya pada saat yang sama. Referensi tidak boleh hidup lebih lama dari datanya.

**Lifetime:**

```rust
fn terpanjang<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

struct Kutipan<'a> { teks: &'a str }   // struct yang meminjam data

let statis: &'static str = "hidup selama program";
```

## 7. Struct

```rust
#[derive(Debug, Clone, PartialEq, Default)]
struct User {
    nama: String,
    umur: u32,
    aktif: bool,
}

impl User {
    const MIN_UMUR: u32 = 17;              // associated const

    fn baru(nama: &str, umur: u32) -> Self {   // associated function (konstruktor)
        Self { nama: nama.to_string(), umur, aktif: true }
    }
    fn dewasa(&self) -> bool { self.umur >= Self::MIN_UMUR }   // method
    fn ulang_tahun(&mut self) { self.umur += 1; }              // method mutable
    fn into_nama(self) -> String { self.nama }                 // mengambil ownership
}

let mut u = User::baru("Sari", 20);
u.ulang_tahun();
let u2 = User { nama: "Dedi".into(), ..u.clone() };   // struct update syntax
let d = User::default();
println!("{:?} {}", u2, d.dewasa());

struct Titik(f64, f64);        // tuple struct
struct Penanda;                // unit struct
```

## 8. Enum & Pattern Matching

```rust
enum Bentuk {
    Lingkaran(f64),
    Persegi { sisi: f64 },
    Kosong,
}

fn luas(b: &Bentuk) -> f64 {
    match b {
        Bentuk::Lingkaran(r) => std::f64::consts::PI * r * r,
        Bentuk::Persegi { sisi } => sisi * sisi,
        Bentuk::Kosong => 0.0,
    }
}

// Pola match lanjutan
let n = 7;
match n {
    0 => println!("nol"),
    1 | 2 => println!("satu atau dua"),
    3..=9 => println!("3 sampai 9"),
    x if x % 2 == 0 => println!("genap {x}"),
    _ => println!("lainnya"),
}

let p = (3, -3);
match p {
    (x, y) if x == -y => println!("berlawanan"),
    (x, _) => println!("x = {x}"),
}

let nilai = 15;
match nilai { v @ 10..=20 => println!("dalam rentang: {v}"), _ => {} }

if matches!(Bentuk::Kosong, Bentuk::Kosong) { println!("kosong"); }
```

## 9. Option & Result (Error Handling)

```rust
// Option<T>: Some(T) atau None
let o: Option<i32> = Some(5);
o.unwrap_or(0);  o.map(|v| v * 2);  o.and_then(|v| v.checked_add(1));
o.is_some();     o.ok_or("kosong");  o.unwrap_or_default();

// Result<T, E>: Ok(T) atau Err(E)
use std::num::ParseIntError;

fn ke_angka(s: &str) -> Result<i32, ParseIntError> {
    let n: i32 = s.trim().parse()?;        // ? meneruskan error ke pemanggil
    Ok(n * 2)
}

match ke_angka("21") {
    Ok(v) => println!("{v}"),
    Err(e) => println!("gagal: {e}"),
}
```

Metode berguna: `unwrap()` (panic jika gagal), `expect("pesan")`, `unwrap_or`, `unwrap_or_else`, `map_err`, `ok()`, `is_ok()`, `is_err()`.

**Custom error:**

```rust
use std::fmt;

#[derive(Debug)]
enum AppError { Parse(std::num::ParseIntError), Negatif(i32) }

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::Parse(e) => write!(f, "parse error: {e}"),
            AppError::Negatif(n) => write!(f, "angka negatif: {n}"),
        }
    }
}
impl std::error::Error for AppError {}
impl From<std::num::ParseIntError> for AppError {
    fn from(e: std::num::ParseIntError) -> Self { AppError::Parse(e) }
}

fn proses(s: &str) -> Result<i32, AppError> {
    let n: i32 = s.parse()?;               // otomatis dikonversi lewat From
    if n < 0 { return Err(AppError::Negatif(n)); }
    Ok(n)
}

// Cara praktis: Box<dyn Error> (atau crate anyhow / thiserror)
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let n = proses("10")?;
    println!("{n}");
    Ok(())
}
```

## 10. Koleksi

```rust
use std::collections::{HashMap, HashSet, BTreeMap, VecDeque};

// Vec
let mut v = vec![3, 1, 2];
v.push(4);  v.pop();  v.insert(0, 9);  v.remove(1);
v.sort();   v.reverse(); v.dedup();   v.len();  v.is_empty();
v.contains(&3);  v.iter().sum::<i32>();  v.first();  v.get(10); // get -> Option
v.extend([7, 8]);  v.retain(|x| x % 2 == 0);  v.truncate(2);
let potongan = &v[..];

// HashMap
let mut skor: HashMap<String, i32> = HashMap::new();
skor.insert("andi".to_string(), 90);
skor.entry("budi".to_string()).or_insert(70);
*skor.entry("andi".to_string()).or_insert(0) += 5;   // update
if let Some(s) = skor.get("andi") { println!("{s}"); }
for (k, v) in &skor { println!("{k}: {v}"); }
skor.remove("budi");  skor.contains_key("andi");

// HashSet
let mut s: HashSet<i32> = [1, 2, 3].into_iter().collect();
s.insert(4);
let lain: HashSet<i32> = [3, 4, 5].into();
let irisan: Vec<_> = s.intersection(&lain).collect();

// BTreeMap (terurut), VecDeque (antrian dua arah)
let mut bt = BTreeMap::new(); bt.insert(2, "b"); bt.insert(1, "a");
let mut dq = VecDeque::new(); dq.push_back(1); dq.push_front(0);
```

## 11. Generics & Trait

```rust
// Generic function dengan trait bound
fn terbesar<T: PartialOrd + Copy>(data: &[T]) -> T {
    let mut max = data[0];
    for &x in data { if x > max { max = x; } }
    max
}

// Generic struct
struct Kotak<T> { isi: T }
impl<T: std::fmt::Debug> Kotak<T> {
    fn tampil(&self) { println!("{:?}", self.isi); }
}

// Trait
trait Hewan {
    fn nama(&self) -> String;
    fn suara(&self) -> String;
    fn perkenalan(&self) -> String {                  // implementasi default
        format!("{} berkata {}", self.nama(), self.suara())
    }
}

struct Kucing;
struct Anjing;
impl Hewan for Kucing {
    fn nama(&self) -> String { "Kucing".into() }
    fn suara(&self) -> String { "meong".into() }
}
impl Hewan for Anjing {
    fn nama(&self) -> String { "Anjing".into() }
    fn suara(&self) -> String { "guk".into() }
}

// Static dispatch (cepat, dikompilasi per tipe)
fn kenalkan(h: &impl Hewan) { println!("{}", h.perkenalan()); }
fn kenalkan2<T>(h: &T) where T: Hewan { println!("{}", h.perkenalan()); }

// Dynamic dispatch (trait object)
let kebun: Vec<Box<dyn Hewan>> = vec![Box::new(Kucing), Box::new(Anjing)];
for h in &kebun { println!("{}", h.perkenalan()); }

// Return impl Trait
fn buat_kucing() -> impl Hewan { Kucing }
```

**Trait standar yang sering dipakai:** `Debug`, `Display`, `Clone`, `Copy`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Default`, `From`/`Into`, `TryFrom`, `Iterator`, `Drop`, `Deref`, `AsRef`, `FromStr`.

```rust
use std::fmt;
struct Titik { x: i32, y: i32 }
impl fmt::Display for Titik {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result { write!(f, "({}, {})", self.x, self.y) }
}
impl From<(i32, i32)> for Titik {
    fn from(t: (i32, i32)) -> Self { Titik { x: t.0, y: t.1 } }
}
let p: Titik = (1, 2).into();
println!("{p}");

// Operator overloading
use std::ops::Add;
impl Add for Titik {
    type Output = Titik;
    fn add(self, o: Titik) -> Titik { Titik { x: self.x + o.x, y: self.y + o.y } }
}
```

## 12. Closure & Iterator

```rust
let tambah = |a, b| a + b;
let faktor = 3;
let kali = |x| x * faktor;               // menangkap variabel lingkungan
let mut hitung = 0;
let mut inc = || hitung += 1;            // FnMut
inc(); inc();

let teks = String::from("hi");
let pindah = move || println!("{teks}"); // move: closure mengambil ownership

fn terapkan<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 { f(x) }
fn buat_pengali(n: i32) -> impl Fn(i32) -> i32 { move |x| x * n }
fn kotak(n: i32) -> Box<dyn Fn(i32) -> i32> { Box::new(move |x| x + n) }
```

Trait closure: `Fn` (baca saja), `FnMut` (ubah state), `FnOnce` (dipakai sekali).

**Iterator:**

```rust
let data = vec![1, 2, 3, 4, 5, 6];

let kuadrat_genap: Vec<i32> = data.iter()
    .filter(|&&x| x % 2 == 0)
    .map(|x| x * x)
    .collect();                                // [4, 16, 36]

let total: i32 = data.iter().sum();
let gabung = data.iter().fold(0, |acc, x| acc + x);
let ada = data.iter().any(|&x| x > 5);
let semua = data.iter().all(|&x| x > 0);
let cari = data.iter().find(|&&x| x > 3);      // Some(&4)
let posisi = data.iter().position(|&x| x == 3);
let maks = data.iter().max();
let pasangan: Vec<(i32, char)> = data.iter().cloned().zip("abc".chars()).collect();
let potong: Vec<_> = data.iter().skip(1).take(3).collect();
let rata: Vec<_> = vec![vec![1, 2], vec![3]].into_iter().flatten().collect();
let (genap, ganjil): (Vec<i32>, Vec<i32>) = data.iter().partition(|&&x| x % 2 == 0);
for chunk in data.chunks(2) { println!("{chunk:?}"); }
for w in data.windows(3) { println!("{w:?}"); }

// collect ke Result
let angka: Result<Vec<i32>, _> = "1,2,x".split(',').map(|s| s.parse::<i32>()).collect();

// Iterator buatan sendiri
struct Hitung(u32);
impl Iterator for Hitung {
    type Item = u32;
    fn next(&mut self) -> Option<u32> {
        if self.0 < 5 { self.0 += 1; Some(self.0) } else { None }
    }
}
```

Tiga bentuk iterasi: `iter()` (`&T`), `iter_mut()` (`&mut T`), `into_iter()` (`T`, mengambil ownership). Iterator bersifat *lazy*: baru berjalan saat ada konsumen seperti `collect`, `sum`, atau `for`.

## 13. Smart Pointer

| Tipe | Kegunaan |
|---|---|
| `Box<T>` | alokasi di heap, tipe rekursif, trait object |
| `Rc<T>` | shared ownership, single-thread |
| `Arc<T>` | shared ownership, aman antar thread |
| `RefCell<T>` | interior mutability (dicek saat runtime), single-thread |
| `Mutex<T>` / `RwLock<T>` | interior mutability antar thread |
| `Cell<T>` | mutability untuk tipe `Copy` |

```rust
use std::rc::Rc;
use std::cell::RefCell;

// Box untuk tipe rekursif
enum Daftar { Cons(i32, Box<Daftar>), Nil }

// Rc + RefCell: data bersama yang bisa diubah
let bersama = Rc::new(RefCell::new(vec![1, 2]));
let a = Rc::clone(&bersama);
a.borrow_mut().push(3);
println!("{:?} rc={}", bersama.borrow(), Rc::strong_count(&bersama));
```

## 14. Concurrency

```rust
use std::sync::{Arc, Mutex, mpsc};
use std::thread;

fn main() {
    // Thread dasar
    let h = thread::spawn(|| { println!("dari thread"); 42 });
    let hasil = h.join().unwrap();

    // Arc + Mutex: counter bersama
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];
    for _ in 0..8 {
        let c = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            let mut g = c.lock().unwrap();
            *g += 1;
        }));
    }
    for h in handles { h.join().unwrap(); }
    println!("{} {}", hasil, *counter.lock().unwrap());   // 42 8

    // Channel (message passing)
    let (tx, rx) = mpsc::channel();
    for id in 0..3 {
        let tx = tx.clone();
        thread::spawn(move || tx.send(format!("worker {id}")).unwrap());
    }
    drop(tx);
    for pesan in rx { println!("{pesan}"); }
}
```

`Send` = aman dipindah antar thread, `Sync` = aman diakses bersama antar thread. Compiler menolak kode yang melanggar ini.

**Async (dengan tokio):**

```rust
// Cargo.toml: tokio = { version = "1", features = ["full"] }
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let (a, b) = tokio::join!(tugas(1), tugas(2));   // jalan bersamaan
    println!("{a} {b}");
}

async fn tugas(n: u64) -> u64 {
    sleep(Duration::from_millis(100 * n)).await;
    n * 10
}
```

## 15. Modul, Crate & Visibilitas

```rust
// src/main.rs
mod geometri {                       // modul inline
    pub mod bentuk {
        pub struct Persegi { pub sisi: f64 }   // field harus pub agar bisa diakses
        impl Persegi { pub fn luas(&self) -> f64 { self.sisi * self.sisi } }
    }
    pub(crate) fn helper() {}        // terlihat di crate saja
}
mod util;                            // memuat src/util.rs atau src/util/mod.rs

use geometri::bentuk::Persegi;
use std::collections::HashMap as Peta;
use std::io::{self, Read, Write};
use std::fmt::*;                     // glob import (hindari di kode produksi)

fn main() {
    let p = Persegi { sisi: 3.0 };
    println!("{}", p.luas());
}
```

Path: `crate::` (akar), `self::` (modul ini), `super::` (modul induk). Default semua item **private**; gunakan `pub` untuk membuka.

## 16. Testing & Dokumentasi

```rust
/// Menjumlahkan dua angka.
///
/// # Contoh
/// ```
/// assert_eq!(belajar_rust::tambah(2, 3), 5);
/// ```
pub fn tambah(a: i32, b: i32) -> i32 { a + b }

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn tambah_benar() { assert_eq!(tambah(2, 2), 4); }

    #[test]
    #[should_panic(expected = "bagi nol")]
    fn harus_panic() { panic!("bagi nol"); }

    #[test]
    fn dengan_result() -> Result<(), String> {
        if tambah(1, 1) == 2 { Ok(()) } else { Err("salah".into()) }
    }
}
```

```bash
cargo test                 # semua test
cargo test tambah          # filter nama
cargo test -- --nocapture  # tampilkan println
```

Makro assert: `assert!`, `assert_eq!`, `assert_ne!`, `debug_assert!`. Test integrasi diletakkan di folder `tests/`.

## 17. Makro & Atribut yang Sering Dipakai

```rust
println!  print!  eprintln!  format!  write!  writeln!
vec![1, 2]  panic!("msg")  todo!()  unimplemented!()  unreachable!()
assert!  assert_eq!  dbg!(x)  matches!(x, pola)  include_str!("file.txt")

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Default)]
#[allow(dead_code)]   #[inline]   #[must_use]   #[cfg(test)]   #[test]
```

Makro deklaratif sederhana:

```rust
macro_rules! maks {
    ($x:expr) => ($x);
    ($x:expr, $($sisa:expr),+) => {{ let a = $x; let b = maks!($($sisa),+); if a > b { a } else { b } }};
}
println!("{}", maks!(3, 9, 4));   // 9
```

## 18. Unsafe & FFI (Singkat)

```rust
let mut n = 5;
let p = &mut n as *mut i32;
unsafe { *p += 1; }               // dereference raw pointer harus di unsafe

extern "C" { fn abs(x: i32) -> i32; }
let v = unsafe { abs(-3) };
```

Gunakan `unsafe` seminimal mungkin dan bungkus dengan API yang aman.

## 19. Input/Output & File

```rust
use std::io::{self, BufRead};
use std::fs;

let mut baris = String::new();
io::stdin().read_line(&mut baris).expect("gagal baca");

for l in io::stdin().lock().lines() { println!("{}", l.unwrap()); }

fs::write("a.txt", "isi file")?;
let isi = fs::read_to_string("a.txt")?;

let args: Vec<String> = std::env::args().collect();   // argumen CLI
let home = std::env::var("HOME").unwrap_or_default(); // env variable
```

## 20. Contoh Penerapan Proyek: Penghitung Kata (CLI)

Program yang membaca file teks, menghitung frekuensi kata, lalu menampilkan 5 kata teratas. Menggabungkan: error handling, `HashMap`, iterator, struct, dan testing.

```rust
use std::collections::HashMap;
use std::{env, error::Error, fs};

struct Config { path: String, top: usize }

impl Config {
    fn dari_args(args: &[String]) -> Result<Config, String> {
        let path = args.get(1).ok_or("pemakaian: wc_rust <file> [top]")?.clone();
        let top = match args.get(2) {
            Some(s) => s.parse::<usize>().map_err(|e| format!("top tidak valid: {e}"))?,
            None => 5,
        };
        Ok(Config { path, top })
    }
}

fn hitung_kata(teks: &str) -> HashMap<String, usize> {
    let mut peta = HashMap::new();
    for kata in teks
        .split(|c: char| !c.is_alphanumeric())
        .filter(|k| !k.is_empty())
        .map(|k| k.to_lowercase())
    {
        *peta.entry(kata).or_insert(0) += 1;
    }
    peta
}

fn jalankan(cfg: Config) -> Result<(), Box<dyn Error>> {
    let teks = fs::read_to_string(&cfg.path)?;
    let mut daftar: Vec<(String, usize)> = hitung_kata(&teks).into_iter().collect();
    daftar.sort_by(|a, b| b.1.cmp(&a.1).then(a.0.cmp(&b.0)));
    for (kata, n) in daftar.into_iter().take(cfg.top) {
        println!("{kata:<15} {n}");
    }
    Ok(())
}

fn main() {
    let args: Vec<String> = env::args().collect();
    let cfg = Config::dari_args(&args).unwrap_or_else(|e| {
        eprintln!("{e}");
        std::process::exit(1);
    });
    if let Err(e) = jalankan(cfg) {
        eprintln!("error: {e}");
        std::process::exit(1);
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    #[test]
    fn hitung_benar() {
        let h = hitung_kata("Halo halo, dunia!");
        assert_eq!(h["halo"], 2);
        assert_eq!(h["dunia"], 1);
    }
}
```

Jalankan: `cargo run -- catatan.txt 3`

## 21. Contoh Penerapan: Model Domain dengan Trait & Enum (Kasir Sederhana)

```rust
use std::fmt;

#[derive(Debug, Clone, PartialEq)]
enum Metode { Tunai, Kartu { nomor: String }, EWallet(String) }

#[derive(Debug)]
enum ErrorBayar { SaldoKurang { butuh: u64, ada: u64 }, KartuTidakValid }

impl fmt::Display for ErrorBayar {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::SaldoKurang { butuh, ada } => write!(f, "saldo kurang: butuh {butuh}, ada {ada}"),
            Self::KartuTidakValid => write!(f, "kartu tidak valid"),
        }
    }
}

trait Pembayaran {
    fn bayar(&mut self, jumlah: u64) -> Result<u64, ErrorBayar>;
}

struct Dompet { saldo: u64 }
impl Pembayaran for Dompet {
    fn bayar(&mut self, jumlah: u64) -> Result<u64, ErrorBayar> {
        if self.saldo < jumlah {
            return Err(ErrorBayar::SaldoKurang { butuh: jumlah, ada: self.saldo });
        }
        self.saldo -= jumlah;
        Ok(self.saldo)            // sisa saldo
    }
}

fn checkout(p: &mut dyn Pembayaran, total: u64) {
    match p.bayar(total) {
        Ok(sisa) => println!("berhasil, sisa {sisa}"),
        Err(e) => println!("gagal: {e}"),
    }
}

fn main() {
    let mut d = Dompet { saldo: 50_000 };
    checkout(&mut d, 30_000);   // berhasil, sisa 20000
    checkout(&mut d, 30_000);   // gagal: saldo kurang
}
```

## 22. Crate Populer

| Crate                 | Fungsi                                |
|-----------------------|---------------------------------------|
| `serde`, `serde_json` | serialisasi/deserialisasi JSON dll.   |
| `tokio`               | runtime async                         |
| `reqwest`             | HTTP client                           |
| `axum`, `actix-web`   | web framework                         |
| `clap`                | parser argumen CLI                    |
| `anyhow`, `thiserror` | error handling praktis                |
| `rand`                | angka acak                            |
| `regex`               | regular expression                    |
| `chrono`              | tanggal & waktu                       |
| `sqlx`, `diesel`      | database                              |
| `rayon`               | paralelisme data mudah                |
| `tracing`, `log`      | logging                               |

## 23. Tips & Kesalahan Umum

- **Baca pesan error compiler** sampai habis: Rust biasanya memberi saran perbaikan.
- Gunakan `&str` untuk parameter fungsi, bukan `&String`; gunakan `&[T]`, bukan `&Vec<T>`.
- Hindari `unwrap()` di kode produksi; pakai `?`, `match`, atau `expect` dengan pesan jelas.
- Terlalu banyak `clone()` sering tanda desain ownership perlu ditinjau.
- Error `value borrowed after move`: pinjam dengan `&`, `clone()`, atau ubah desain.
- Error `cannot borrow as mutable more than once`: persempit scope referensi.
- Selalu jalankan `cargo fmt` dan `cargo clippy` sebelum commit.
- Gunakan `cargo build --release` untuk benchmark; mode debug jauh lebih lambat.