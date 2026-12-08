# src/bin/*.rs (Menggunakan Target Biner Bernama)

1. Apapun file .rs yang ada di dalam `src/bin/` **secara otomatis dikenali oleh Cargo sebagai program biner (executable) yang terpisah**.
2. Berikut cara menggunakan target binder: `cargo run --bin eksperimen`


# .cargo/config.toml

alias atau pengaturan khusus proyek agar tidak perlu mengetik perintah panjang berulang di terminal. Berikut file template `config.toml`:
```bash
[alias]
t = "test -- --nocapture"
c = "clippy --all-targets"
f = "fmt --check"

[env]
# Mengatur environment variable saat cargo build / cargo run
APP_ENV = { value = "development", force = false }
# Memuat file .env jika Cargo mendukung (tergantung versi/fitur Cargo)

[build]
# Menambahkan flag ke rustc
rustflags = ["-W", "unused_variables"]
# Jumlah job paralel kompilasi (opsional)
# jobs = 4

[net]
# Mengatur jaringan/unduhan crate
retry = 2
offline = false

[term]
# Gaya tampilan output terminal
verbose = false
color = "auto"

# Contoh konfigurasi spesifik target OS/arsitektur
# [target.x86_64-pc-windows-gnu]
# linker = "x86_64-w64-mingw32-gcc"

# Contoh penggantian sumber registry (mis. mirror atau vendor)
# [source.crates-io]
# replace-with = "vendored-sources"
#
# [source.vendored-sources]
# directory = "vendor"
```


# examples/*.rs

1. Tempat menaruh contoh fitur di proyek, terpisah dari program utama (src/main.rs).
2. Cocok untuk mencoba ide atau cara memakai fungsi, misal sudah ada fungsi di library, maka kodenya:
```rust
// Ganti `nama_proyek` dengan nama `package` di Cargo.toml Anda
use nama_proyek::tambah;

fn main() {
    let hasil = tambah(10, 5);
    println!("Contoh hasil penjumlahan: {}", hasil);
}
```


# build.rs

Hanya berjalan saat (cargo build, cargo run, cargo test), bukan hasil build dijalankan oleh pengguna akhir. Contoh build.rs:
```rust
use std::env;
use std::fs;
use std::path::PathBuf;

fn main() {
    // Beri tahu Cargo kapan build.rs harus dijalankan ulang
    println!("cargo:rerun-if-env-changed=API_URL");
    println!("cargo:rerun-if-env-changed=WAJIB_ADA");

    // 1. Seperti "try / except": ambil env var, jika tidak ada pakai nilai default
    let api_url = match env::var("API_URL") {
        Ok(val) if !val.trim().is_empty() => val,
        Ok(_) => {
            println!("cargo:warning=API_URL kosong, memakai default lokal.");
            "http://localhost:8080".to_string()
        }
        Err(_) => {
            println!("cargo:warning=API_URL belum diset, memakai default lokal.");
            "http://localhost:8080".to_string()
        }
    };

    // 2. Contoh kondisi wajib: jika WAJIB_ADA bernilai "error", hentikan build
    if let Ok(status) = env::var("WAJIB_ADA") {
        if status == "error" {
            panic!("Build dihentikan oleh build.rs karena WAJIB_ADA=error");
        }
    }

    // 3. Menulis file hasil generasi ke direktori output build ($OUT_DIR)
    if let Ok(out_dir) = env::var("OUT_DIR") {
        let dest_path = PathBuf::from(out_dir).join("generated_config.rs");
        let konten = format!("pub const DEFAULT_API_URL: &str = \"{}\";\n", api_url);

        // Penanganan error saat menulis file (pengganti try-catch)
        if let Err(e) = fs::write(&dest_path, konten) {
            panic!("Gagal menulis generated_config.rs: {}", e);
        }
    }
}
```


# testing

## Jika file test berada di dalam **src/lib.rs** maka perlu setting khusus:

```rust
// Implementasi config khusus jika berada di dalam **lib.rs**
#[cfg(test)]
mod tests {
    use super::*;

    // Contoh function yang ingin di testing
    #[test]
    fn testing(){
        let result = add(2, 2);
        assert_eq!(result, 4);
    }
}
```


## Jika file test berada di dalam **/tests**, berikut penerapan kodenya:

```rust
// library.rs
pub fn add(left: i64, right: i64) -> i64 {
    left + right
}
```

beikut penerapan di tests:
```rust
use my_crate::add;

mod common;

#[test]
fn test_add_positif() {
    common::setup();
    assert_eq!(add(2, 3), 5);
}

#[test]
fn test_add_negatif() {
    common::setup();
    assert_eq!(add(-4, 2), -2);
}
```


## NOTE: 

- **`#[cfg(test)] (wajib untuk modul)`**: Atribut (attribute) yang memberi tahu kompiler Rust bahwa blok modul ini hanya dikompilasi dan dijalankan saat Anda melakukan pengujian (menjalankan perintah cargo test), bukan saat membangun aplikasi untuk produksi.

- **`mod tests`**: Membuat modul internal bernama tests untuk menampung fungsi-fungsi pengujian unit.

- **`use super::*;`**: Mengimpor semua elemen dari modul induk (di luar modul tests), sehingga fungsi add dapat diakses secara langsung di dalam pengujian.

- **`#[test] (wajib untuk testing)`**: Atribut yang menandai fungsi di bawahnya sebagai unit test.

- **`assert_eq!(var pengujian, result yang diharapkan);`**: `Makro (ditandai dengan tanda seru !)` pengujian untuk memastikan bahwa variabel sesuai dengan result yang diharapkan. Jika hasilnya tidak sesuai, pengujian akan gagal (fail).