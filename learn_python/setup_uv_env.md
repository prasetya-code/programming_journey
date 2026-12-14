# Instalasi & Mengganti Kebiasaan pip

1. Instalasi Mandiri (Standalone)
    - macOS / Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
    - Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`

2. Verifikasi instalasi & pembaruan:
    ```bash
    uv --version
    uv self update
    ```

## Mengelola Versi Python

```bash
# Melihat daftar versi Python yang tersedia & terpasang
uv python list

# Menginstal versi Python tertentu
uv python install 3.13      # STANDARD (TIDAK ADA +FREETHREADED)
uv python install 3.13t     # NO-GIL (TERDAPAT +FREETHREADED)

# Mengunci (pin) versi python tertentu
uv python pin 3.12

# Check uv-cache (Format File System Disk sebaiknya NTFS)
uv cache dir                # Cek lokasi cache UV
uv cache prune --verbose    # Membersihkan UV cache yang sudah tidak terpakai (tidak perlu dijalankan setiap saat)


# Menerapkan dir uv-cache (harus di disk yang sama)
    # Windows (PowerShell)
    [Environment]::SetEnvironmentVariable("UV_CACHE_DIR", "D:\.uv-cache", "User")

    # Linux (Bash)
    echo 'export UV_CACHE_DIR="/data/.uv-cache"' >> ~/.bashrc
    source ~/.bashrc

    # macOS (Zsh)
    echo 'export UV_CACHE_DIR="$HOME/.uv-cache"' >> ~/.zshrc
    source ~/.zshrc

    # Agar penerapan berhasil, beri waktu beberapa menit lalu cek kembali dengan uv cache dir
    # Jika masih error penyebabnya biasanya berasal dari sistem operasi Windows yang menolak pembuatan hardlink pada level file
```

## Buat Proyek Pertama

```bash
# Buat folder proyek baru

# Membuat dir src/<nama project> dan membuat header TOML [project.scripts] (untuk pembuatan package) & [build-system] (untuk pembuatan CLI)
uv init <nama project> --python <versi python>

# Tanpa dir src & tidak ada dir .git
uv init --no-package --vcs none <nama project> --python <versi python> 


# Sinkronisasi versi python jika ingin mengubah versi
uv sync     # Wajib masuk ke dalam WORSPACE terlebih dahulu
```

# Manajemen Dependensi & Tool CLI Murni

## Kelola Paket Utama, Dev, & Hapus Paket

```bash
# Tambah paket produksi
uv add <nama package>

# Hapus paket yang tidak lagi dipakai
uv remove <nama package>
```

## Sinkronisasi Environment di Mesin Baru atau Rekan Tim

```bash
# Menyiapkan Python yang sesuai, membuat .venv, dan memasang paket persis isi uv.lock
uv sync
```

Jika Anda mengubah pyproject.toml secara manual, perbarui lockfile dan environment dengan:
```bash
uv lock
uv sync
```

## Menjalankan & Memasang Tool CLI (uvx & uv tool)

```bash
# Testing CLI (tidak permanen ke lokal PC, hanya testing CLI saja)
uvx ruff check .
uvx httpie GET https://httpbin.org/get

# Install CLI (install permanen ke lokal PC)
uv tool list

uv tool install <nama tool>
uv tool uninstall <nama tool>

uv tool upgrade --all
```

## NOTE: Perbedaan uv add vs uvx vs uv tool

1. Penggunaan library (digunakan pada code) 
    - **uv add <nama-library>**: Menambahkan library secara khusus ke dalam satu proyek (bisa di-import di file .py proyek tersebut).

2. Penggunaan CLI (digunakan pada terminal)
    - **uvx <nama-tool>**: Menjalankan aplikasi CLI secara sementara tanpa menginstalnya ke sistem (cocok untuk testing).
    - **uv tool install <nama-tool>**: Menginstal aplikasi CLI secara permanen dan global ke lokal PC.

3. Jika terdapat package Hibrida tetap gunakan **uv add** di proyek, karena aplikasi CLI butuh membaca kode dan library di dalam project
    - Untuk menjalankan perintah CLI-nya, awali dengan uv run, misalnya:
        ```bash
        uv add pytest streamlit
        uv run pytest
        uv run streamlit run app.py
        ```

# Skrip Mandiri, Monorepo, & Produksi

## Skrip Tunggal dengan Dependensi Tertanam (--script)

```bash
# Buat file skrip baru
uv init --script cek_api.py

# Tambahkan paket langsung ke metadata skrip
uv add --script cek_api.py httpx rich

# Jalankan skrip (uv otomatis membuat environment terisolasi saat dijalankan)
uv run cek_api.py
```

## Grup Dependensi & Workspace (Monorepo)

```bash
uv add --group docs <nama library>
uv sync --group docs
uv sync --no-dev
```

# Flag yang sering digunakan

## Flag Penting pada `uv add`:

1. `--dev` : Memasukkan paket ke kelompok khusus pengembangan (seperti pytest atau ruff), bukan paket utama aplikasi.
2. `--group <nama grup>`: Memasukkan paket ke grup tertentu yang di tentukan sendiri.
3. `--optional <nama fitur>`: Menandai paket sebagai fitur tambahan opsional.
4. `--upgrade (atau -U)`: Memperbarui versi paket yang sudah ada ke versi terbaru yang sesuai aturan.


## Flag Penting pada `uv sync`:
1. `--no-dev`: Tidak menginstal paket dari grup dev (sangat umum dipakai di server atau deployment produksi).
2. `--group <nama-grup>`: Mengikutsertakan grup dependensi tertentu (misalnya --group docs).
3. `--no-group <nama-grup>`: Mengecualikan grup dependensi tertentu.


## Flag penting pada `uv init`

1. Jenis Proyek & Struktur (`--lib`): 
    - Membuat proyek bertipe *library* yang bisa diimpor oleh proyek lain 
    - Strukturnya menggunakan folder `src/`, menyertakan `[build-system]`
    - Tidak membuat *entry point* skrip `main.py`

2. Jenis Proyek & Struktur (`--no-package`): 
    - Membuat proyek tanpa folder `src/` dan tanpa `[build-system]`
    - Cocok untuk skrip atau aplikasi internal yang tidak akan dipublikasikan ke PyPI.

3. Kontrol Versi & *Workspace (`--vcs none`): 
    - Mengatur direktori agar tidak create `.git` dan `.gitignore`