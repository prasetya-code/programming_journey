# Cara Menambahkan Ikon pada Aplikasi Rust (Cargo)

Dalam ekosistem Rust dan Cargo, cara menambahkan ikon pada aplikasi (biasanya berupa file `.ico` untuk Windows atau `.icns` untuk macOS) bergantung pada jenis aplikasi yang Anda buat—apakah aplikasi CLI, GUI standar, atau menggunakan framework tertentu seperti Tauri, Iced, atau egui.

Berikut adalah beberapa metode umum yang dapat Anda gunakan:

---

## Cara 1: Menggunakan `cargo-bundle` (Untuk Aplikasi Umum/GUI)

Jika Anda ingin mendistribusikan aplikasi Anda dan menyertakan ikon di dalam paket bundel aplikasi (seperti `.app` di macOS, `.deb` di Linux, atau `.msi` di Windows), cara paling praktis adalah menggunakan tool `cargo-bundle`.

1. **Install `cargo-bundle`:**
   Jalankan perintah berikut di terminal Anda:
   ```bash
   cargo install cargo-bundle
   ```

2. **Konfigurasi `Cargo.toml`:**
   Tambahkan metadata konfigurasi di bagian paling bawah file `Cargo.toml` Anda:
   ```toml
   [package.metadata.bundle]
   name = "Nama Aplikasi Anda"
   identifier = "com.domain.namaaplikasi"
   icon = ["assets/icon.ico"] # Gunakan .icns untuk macOS atau .png untuk Linux
   ```

3. **Jalankan Perintah Bundle:**
   Bangun paket aplikasi Anda dengan perintah:
   ```bash
   cargo bundle --release
   ```

---

## Cara 2: Menggunakan `winres` (Khusus Windows `.exe`)

Jika Anda membuat aplikasi desktop untuk Windows dan ingin ikon tersebut langsung melekat pada file eksekusi (`.exe`) serta muncul di taskbar/File Explorer, standar di komunitas Rust adalah menggunakan crate `winres`.

1. **Tambahkan Dependensi Build:**
   Tambahkan `winres` ke bagian `[build-dependencies]` di dalam file `Cargo.toml`:
   ```toml
   [build-dependencies]
   winres = "0.1"
   ```

2. **Buat File `build.rs`:**
   Buat file baru bernama `build.rs` di direktori root proyek Anda (sejajar dengan file `Cargo.toml`), lalu masukkan kode berikut:
   ```rust
   fn main() {
       if cfg!(target_os = "windows") {
           let mut res = winres::WindowsResource::new();
           // Tentukan path relatif menuju file .ico Anda
           res.set_icon("assets/icon.ico");
           res.compile().unwrap();
       }
   }
   ```

3. **Sediakan File Ikon & Compile:**
   Pastikan file ikon berformat `.ico` sudah berada di folder yang ditentukan (misalnya `assets/icon.ico`). Saat Anda menjalankan perintah `cargo build --release`, Cargo akan mengeksekusi `build.rs` dan otomatis menyematkan ikon ke dalam file `.exe`.

---

## Cara 3: Menggunakan Framework Tertentu (Tauri, Winit, Iced, dll.)

Jika Anda menggunakan framework atau library GUI spesifik, umumnya sudah tersedia mekanisme bawaan:

* **Tauri:** 
  Cukup letakkan file ikon Anda di dalam direktori `src-tauri/icons/` dan pastikan path-nya sesuai di dalam file konfigurasi `tauri.conf.json`. Anda juga bisa menggunakan perintah `cargo tauri icon path/to/app-icon.png` untuk menghasilkan semua ukuran ikon secara otomatis.

* **Iced / Winit (Runtime Window Icon):** 
  Untuk mengatur ikon pada *title bar* jendela aplikasi saat program berjalan (*runtime*), Anda dapat memuat data gambar (RGBA) langsung melalui kode Rust:
  ```rust
  // Contoh konseptual menggunakan winit
  use winit::window::{Icon, WindowBuilder};

  let icon = Icon::from_rgba(rgba_data, width, height)
      .expect("Gagal memuat ikon");

  let window = WindowBuilder::new()
      .with_window_icon(Some(icon))
      .build(&event_loop)
      .unwrap();
  ```