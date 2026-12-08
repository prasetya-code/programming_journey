# TEMPLATE Cargo.toml

```bash
# ============================================================================
# 1.1. Auto genereated created crate (cargo new)
# ============================================================================

[package]
name = "nama_proyek"
version = "0.1.0"
edition = "2024"

# 1.2. Informasi Dasar & Kompatibilitas Compiler
# ============================================================================

description = "Deskripsi singkat proyek Rust"
# rust-version = "1.85.0" # Batas minimum versi compiler Rust (MSRV) yang didukung proyek
# license = "MIT OR Apache-2.0"
# authors = ["Nama Penulis <email@contoh.com>"]

# 1.3. Tautan, Dokumentasi & Pencarian (crates.io)
# ============================================================================

# readme = "README.md"
# homepage = "https://contoh.com"
# repository = "https://github.com/username/nama_proyek"
# documentation = "https://docs.rs/nama_proyek"
# keywords = ["cli", "contoh"]
# categories = ["command-line-utilities"]

# 1.4. Tautan, Dokumentasi & Pencarian (crates.io)
# ============================================================================

# default-run = "nama_proyek"   # Binary default run [[bin]] (menjalankan set file yang ada di src/bin)
# autobins = true               # Otomatis mendeteksi src/bin/*.rs
# autolib = true                # Otomatis mendeteksi src/lib.rs
# autotests = true              # Otomatis mendeteksi tests/*.rs
# autobenches = true            # Otomatis mendeteksi benches/*.rs

# 1.5. Packaging & Publikasi (cargo package / crates.io)
# ============================================================================

# publish = false # Set ke true/biarkan kosong jika ingin dipublikasikan ke crates.io
# include = ["src/**/*", "Cargo.toml", "README.md"] # Daftar path yang disertakan saat cargo package/publish
# exclude = ["target/**", ".github/**"] # Daftar path yang dikecualikan saat packaging

# 1.6. Pewarisan Workspace ([workspace.package])
# ============================================================================

# Pewarisan nilai dari [workspace.package] (jika berada dalam workspace):
# version.workspace = true
# edition.workspace = true
# license.workspace = true
# authors.workspace = true
# description.workspace = true
# repository.workspace = true
# rust-version.workspace = true



# ============================================================================
# 2.1. WORKSPACE / MULTI-CRATE (Opsional): Berisi banyak crate (multi Cargo.toml) dalam 1 repositori
# ============================================================================

# [workspace]
# members = ["crates/inti", "crates/cli"]
# resolver = "2"
# exclude = ["crates/eksperimen"]       # Anggota yang dikecualikan dari glob/default workspace
# default-members = ["crates/cli"]      # Paket yang dijalankan/dibangun secara default di root workspace

# 2.2. Metadata & Versi Bersama
# ============================================================================

# [workspace.package]
# version = "0.1.0"
# edition = "2024"
# license = "MIT OR Apache-2.0"

# 2.3. Dependensi Terpusat
# ============================================================================

# [workspace.dependencies]
# serde = { version = "1", features = ["derive"] }
# anyhow = "1"

# 2.4. Aturan Lint Seragam
# ============================================================================

# [workspace.lints.rust]
# unsafe_code = "warn"

# [workspace.lints.clippy]
# all = { level = "warn", priority = -1 }



# ============================================================================
# 3. KONFIGURASI LIBRARY TARGET (Opsional): ketika ada file src/lib.rs atau generate flag --lib
# ============================================================================

# [lib]
# name = "nama_proyek"
# path = "src/lib.rs"
# crate-type = ["rlib"]     
    # rlib: Format static library khusus Rust (bawaan untuk library biasa yang dipakai oleh crate Rust lain).
    # lib: Format library umum yang diserahkan ke compiler untuk menentukan jenis terbaiknya (biasanya mengarah ke rlib).
    # dylib: Dynamic library khusus Rust (.so, .dylib, .dll) untuk dynamic linking antar-crate Rust.
    # cdylib: Dynamic library berstandar C ABI (.so, .dylib, .dll) agar kode Rust bisa dipanggil oleh bahasa pemrograman lain.
    # staticlib: Static library berstandar sistem (.a, .lib) untuk di-link secara statis ke aplikasi non-Rust (seperti C/C++).
    # proc-macro: Format khusus library yang bertindak sebagai procedural macro (berjalan saat proses kompilasi).
    # bin: Format executable / program yang bisa dijalankan langsung (umumnya untuk target [[bin]], bukan [lib]).

# proc-macro = false        # Set ke true jika crate ini adalah procedural macro


# ============================================================================
# 4. DEPENDENSI (Utama, Dev, Build, dan Per-Target OS)
# ============================================================================
# Gunakan **cargo add nama_crate** agar ditulis secara otomatis ke [dependencies]. Flag di implementasikan jika terdapat error

[dependencies]
# serde = { version = "1", features = ["derive"] }
# anyhow = "1"

# Contoh opsi dependensi lanjutan:
# crate_opsional = { version = "0.2", optional = true, default-features = false, features = ["std"] }
# alias_crate = { package = "nama_asli_di_crates_io", version = "1.0" }
# crate_lokal = { path = "../crate_lokal" }
# crate_git = { git = "https://github.com/username/repo.git", branch = "main" }
# crate_dari_workspace = { workspace = true }

# 4.2 `[dev-dependencies]`: Saat menulis `tests/`, `benches/`, atau `examples/`.
# ============================================================================

[dev-dependencies]
# criterion = "0.5"
# tempfile = "3"

# 4.3 `[build-dependencies]`: Saat `build.rs` butuh crate bantu saat kompilasi.
# ============================================================================

[build-dependencies]
# cc = "1"
# prost-build = "0.13"

# 4.4 `[target.'cfg(...)'.dependencies]`: Saat crate hanya dipakai di OS/arsitektur tertentu.
# ============================================================================

# [target.'cfg(unix)'.dependencies]
# libc = "0.2"

# [target.'cfg(windows)'.dependencies]
# windows-sys = { version = "0.59", features = ["Win32_System_Threading"] }


# ============================================================================
# 5. FEATURES (Opsional): berikut penerapan flag --features
    # Perintah Build, Eksekusi & Verifikasi Kode
        # Paling sering dipakai untuk mengaktifkan fitur proyek Anda sendiri saat menjalankan atau memeriksa kode:
        # cargo build --features ...
        # cargo run --features ...
        # cargo check --features ...
        # cargo test --features ...
        # cargo bench --features ...
        # cargo rustc --features ...

    # Perintah Dokumentasi, Packaging & Publikasi
        # cargo doc --features ... (membangun dokumentasi dengan item kondisional yang aktif)
        # cargo package --features ... (menguji paket sebelum dirilis)
        # cargo publish --features ... (mempublikasikan paket ke registry)

    # cargo add (Konteks Berbeda)
        # cargo add --features ... (menambahkan/mengaktifkan fitur pada dependensi eksternal)
# ============================================================================
[features]
# default = ["fitur-dasar"]
    # Menentukan fitur yang aktif secara otomatis saat menjalankan (cargo build, cargo run, atau cargo test) tanpa menyebutkan --features

# fitur-dasar = []              # Biasanya dipakai sebagai penanda logis di kode Rust
# fitur-ekstra = ["dep:serde"]  # Mendefinisikan fitur fitur-ekstra yang mengaktifkan dependensi opsional

# Contoh fitur yang mengaktifkan dependensi opsional atau fitur dependensi lain:
# penuh = ["fitur-dasar", "fitur-ekstra", "dep:crate_opsional"]


# ============================================================================
# 6. TARGET KUSTOM: BIN, EXAMPLE, TEST, BENCH (Opsional)
# ============================================================================

# 6.1. dir src/bin (**secara otomatis dikenali oleh Cargo sebagai program biner (executable) yang terpisah**)
    # berikut penggunaannya: `cargo run --bin <nama file>`
# ============================================================================

# [[bin]]
# name = "alat_bantu"
# path = "src/bin/alat_bantu.rs"
# required-features = ["fitur-dasar"] # Hanya dibangun jika fitur ini aktif

# 6.2. dir ./examples
# ============================================================================

# [[example]]
# name = "demo_fitur"
# path = "examples/demo_fitur.rs"

# 6.3. dir ./tests
# ============================================================================

# [[test]]
# name = "integrasi_utama"
# path = "tests/integrasi_utama.rs"

# 6.4. dir ./benches
# ============================================================================

# [[bench]]
# name = "performa"
# path = "benches/performa.rs"


# ============================================================================
# 7. LINTS & OVERRIDE DEPENDENSI / PATCH (Opsional)
# Kapan digunakan:
# - `[lints]`: Saat tim ingin menegakkan aturan `rustc` / `clippy` konsisten di proyek.
# - `[patch]`: Saat menguji perbaikan lokal atau fork Git sementara sebelum rilis resmi.
# ============================================================================
# Aturan linter rustc dan clippy tingkat proyek
# [lints.rust]
# unsafe_code = "warn"

# [lints.clippy]
# all = { level = "warn", priority = -1 }
# unwrap_used = "warn"

# Atau mewarisi lints dari workspace:
# [lints]
# workspace = true

# Menimpa (override) sumber dependensi untuk pengujian lokal atau fork sementara
# [patch.crates-io]
# beberapa_crate = { path = "../beberapa_crate" }
# # beberapa_crate = { git = "https://github.com/username/beberapa_crate.git", branch = "main" }


# ============================================================================
# 8. PROFIL KOMPILASI: DEV, RELEASE, TEST, BENCH, DOC
# Kapan digunakan:
# - `[profile.dev]` & `[profile.release]`: Umum dipakai untuk mengatur kecepatan
#   compile saat pengembangan vs optimasi/ukuran binary saat rilis.
# - `[profile.test]`, `[profile.bench]`, `[profile.doc]`: Saat butuh pengaturan
#   optimasi terpisah untuk pengujian, benchmark, atau dokumentasi.
# ============================================================================
[profile.dev]
# Kompilasi cepat untuk pengembangan (default opt-level = 0)
# opt-level = 0
# debug = true
# Opsi profil tambahan:
# incremental = true
# overflow-checks = true
# panic = "unwind"

[profile.release]
# Optimasi penuh untuk rilis produksi
# opt-level = 3
# lto = true
# codegen-units = 1
# strip = true
# Opsi profil tambahan:
# panic = "abort" # Mengurangi ukuran binary (tanpa stack unwind saat panic)
# debug = false

# Profil tambahan (opsional, untuk mengkhususkan build test, bench, atau dokumentasi)
# [profile.test]
# opt-level = 1
#
# [profile.bench]
# opt-level = 3
# lto = true
#
# [profile.doc]
# # Pengaturan khusus saat menjalankan cargo doc
```