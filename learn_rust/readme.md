# Check & Installation

1. Pastikan sudah install [`Rust`](https://rust-lang.org/learn/get-started/)
2. Lakukan langkah berikut setelah install `Rust`:
```bash
rustc --version     # compiler Rust
cargo --version     # build system, package manager, test runner, dan pengelola proyek
rustup --version    # pengelola versi toolchain Rust
```

3. setelah melakukan pengecekan versi, lakukan langkah berikut untuk cek inisialisasi `Rust`:
```bash
rustup show                         # Melihat kondisi instalasi dan toolchain aktif
rustup toolchain list               # Melihat seluruh toolchain yang terinstal
rustup toolchain install <versi>    # Install versi toolchain (stable, beta, atau nightly)
rustup default <versi toolchain>    # Memilih default versi toolchain (stable, beta, atau nightly)
rustup update <versi toolchain>     # Update versi toolchain (stable, beta, atau nightly)
```


# Pembuatan project

Perintah cargo new di Rust membedakan antara tipe target yang dibangun dan pengaturan konfigurasi saat inisialisasi:

1. `cargo new <nama> (tanpa flag / --bin)`: Membuat executable / binary dengan `src/main.rs` dan fungsi fn main().
2. `cargo new --lib <nama>`: Membuat library dengan `src/lib.rs` untuk dipakai oleh crate atau proyek lain, tanpa fn main().
3. Flag lainnya:

| Flag / Opsi           | Fungsi Utama                                                                          |
| --------------------- | ------------------------------------------------------------------------------------- |
| `--name <nama>`       | Mengatur nama **package** di `Cargo.toml` agar berbeda dari nama folder.              |
| `--vcs <jenis>`       | Mengatur sistem *version control* (`git`, `hg`, `pijul`, `fossil`, atau `none`).      |
| `--edition <tahun>`   | Menentukan edisi bahasa Rust (`2015`, `2018`, `2021`, `2024`).                        |
| `+<toolchain>`        | Memilih *compiler toolchain* `rustup` (`stable`, `beta`, `nightly`) sebelum `new`.    |
| `--registry <nama>`   | Membatasi publikasi paket hanya ke *registry* tertentu di `Cargo.toml`.               |
| `--quiet` (`-q`)      | Menyembunyikan pesan log normal dan hanya menampilkan *error*.                        |
| `--verbose` (`-v`)    | Menampilkan *output* proses Cargo yang lebih rinci di terminal.                       |

4. Setelah dibuat cargo dibuat, maka lakukan pengecekan ke-2 hal, yakni:
    - `Cargo.toml`: dimana header [package] harus ada: `name, version, dan edition` dan ada juga header [dependencies]
    - lakukan pengecekan cargo dengan perintah `cargo check` guna:
        - Memastikan kode bisa diperiksa compiler.
        - Memastikan konfigurasi Cargo benar.
        - Memastikan tidak ada error awal.

5. lakukan pengecekan component yang ada dengan `rustup component list --installed`, dan berikut list component yang wajib ada:
```bash
# Wajib ada
rustup component add rustfmt            # Merapikan gaya penulisan kode otomatis
rustup component add clippy             # Memberi saran perbaikan kualitas kode & mencari potensi bug
rustup component add rust-analyzer      # Autocomplete, navigasi kode, dan analisis langsung di editor

# Sangat disarankan
cargo install cargo-watch               # Menjalankan ulang program otomatis setiap kali file disimpan
cargo install cargo-nextest             # Menjalankan pengetesan kode (testing) jauh lebih cepat dan rapi
cargo install cargo-expand              # Melihat hasil terjemahan kode rahasia (macro) saat mencari bug

# Bahan tambahan per proyek (Jalankan perintah ini DI DALAM folder proyek Anda)
cargo add anyhow                        # Mempermudah pelaporan pesan error agar jelas dan mudah dibaca
cargo add tracing tracing-subscriber    # Mencatat riwayat aktivitas program (CCTV / logging)
cargo add serde --features derive       # Menerjemahkan data dari/ke format internet (seperti JSON)
cargo add serde_json                    # Alat bantu khusus untuk mengolah data berformat JSON
cargo add clap --features derive        # Membuat menu perintah & opsi pada aplikasi layar hitam (CLI)
cargo add tokio --features full         # Membuat program sanggup mengerjakan banyak tugas sekaligus (async)
cargo add reqwest --features json       # Mengambil atau mengirim data ke internet/API
```


# Contoh dir structure rust

```bash
proyek-rust/
├── .cargo/
│   └── config.toml             # Konfigurasi Cargo lokal (alias, target, flags)
│
├── .github/
│   └── workflows/
│       └── ci.yml              # Otomatisasi build, test, clippy, fmt (CI/CD)
│
├── assets/                     # Aset non-kode (ikon, font, gambar, shader, data statis)
│   ├── icons/                  # Ikon aplikasi (.ico, .icns, .png, .svg)
│   └── data/                   # Data statis/template (.json, .toml, .css, dll.)
│
├── benches/
│   └── performa.rs             # Benchmark performa (mis. dengan criterion, via `cargo bench`)
│
├── docs/                       # Dokumentasi arsitektur dan keputusan desain (ADR)
│
├── examples/
│   └── demo_fitur.rs           # Contoh penggunaan (dijalankan via `cargo run --example demo_fitur`)
│
├── src/
│   ├── bin/
│   │   └── alat_bantu.rs       # Binary tambahan (dijalankan via `cargo run --bin alat_bantu`)
│   │
│   ├── config/
│   │   └── sample.rs           # Modul konfigurasi aplikasi
│   │
│   ├── error/
│   │   └── sample.rs           # Definisi error domain & aplikasi
│   │
│   ├── logging/
│   │   └── sample.rs           # Inisialisasi logging / tracing
│   │
│   ├── jobs/
│   │   └── sample.rs           # Implementasi tugas automation
│   │
│   ├── scheduler/
│   │   └── sample.rs           # Penjadwalan tugas (scheduler)
│   │
│   ├── integrations/
│   │   └── sample.rs           # Integrasi eksternal (filesystem, HTTP, database)
│   │
│   ├── modul_contoh/
│   │   └── sample.rs           # Sub-modul contoh (atau ganti dengan `modul_contoh.rs` gaya Rust 2018+)
│   │
│   ├── app.rs                  # Orkestrasi utama aplikasi
│   ├── cli.rs                  # Definisi perintah & argumen CLI
│   ├── lib.rs                  # Root library crate (mengekspor modul inti agar bisa di-import & di-test)
│   └── main.rs                 # Entry point binary utama (`fn main()`)
│
├── target/                     # Hasil kompilasi & cache build (otomatis oleh Cargo, masuk .gitignore)
│   ├── debug/
│   └── release/
│
├── tests/
│   ├── common/
│   │   └── sample.rs           # Helper bersama untuk integration tests
│   │
│   └── integrasi_api.rs        # Integration test (dijalankan via `cargo test`)
│
├── .gitignore                  # Mengabaikan `/target` dan berkas sementara
├── build.rs                    # Build script (dijalankan sebelum kompilasi crate utama)
├── Cargo.lock                  # Mengunci versi dependensi eksak (commit untuk binary/aplikasi)
└── Cargo.toml                  # Manifest proyek: metadata, dependensi, dan konfigurasi target
```


# Menjalankan aplikasi diluar default settings

1. file bisa diletakak di luar src/ atau beda nama: 
    - Jika path secara eksplisit di Cargo.toml (misal path = "src/app.rs" atau [[workspace]]), Cargo akan mengikuti konfigurasi tersebut.

2. File modul (src/auth.rs, src/config.rs, dll.): 
    - Memecah kode agar tidak menumpuk di main.rs atau lib.rs. Di-deklarasikan lewat mod auth; di root crate.
3. Sub-direktori modul (src/auth/mod.rs atau src/auth/login.rs): Dipakai untuk modul yang lebih besar atau bersarang (di Rust modern, src/auth.rs + src/auth/login.rs sering dipakai selain mod.rs).
4. src/bin/*.rs: Menambahkan binary sekunder dalam satu paket (dijalankan dengan cargo run --bin nama_file).


# Urutan yang Lebih Ringkas & Efisien

1. `cargo fmt --all` — Merapikan gaya penulisan kode terlebih dahulu.
2. `cargo clippy` — Mengecek error kompilasi sekaligus memberi saran perbaikan kualitas kode.
3. `cargo test` — Memastikan seluruh unit test dan integration test berjalan sesuai ekspektasi.
4. `cargo run (untuk development)` atau `cargo build --release (untuk menghasilkan file aplikasi final yang sudah dioptimasi)`.


# Penerapan multi-package manager (cargo)

1. buat terlebih dahulu project inti
2. di dalam project inti buat lagi package di dalamnya (baik executable `--bin` atau library `--lib`)
3. pada `cargo.toml` utama terapkan:
```bash
# my-workspace/Cargo.toml
[workspace]
resolver = "2"  # standar modern Cargo agar pengelolaan versi dependency antar-member tidak bentrok
members = [
    "package manager baru (library)",
    "package manager baru (executable)",
]
```

4. hubungkan package `library` ke `executable`:
```bash
# my-workspace/api/Cargo.toml
[package]
name = "api"
version = "0.1.0"
edition = "2021"

[dependencies]
core = { path = "../core" }   # <-- Menghubungkan ke folder core
```

5. panggil fungsi tersebut di main.rs package manager utama