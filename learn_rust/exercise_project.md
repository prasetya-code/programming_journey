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