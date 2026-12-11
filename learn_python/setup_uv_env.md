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

# Check uv-cache
uv cache dir

# Menerapkan dir uv-cache
    # Windows (PowerShell)
    [Environment]::SetEnvironmentVariable("UV_CACHE_DIR", "D:\.uv-cache", "User")

    # Linux (Bash)
    echo 'export UV_CACHE_DIR="/data/.uv-cache"' >> ~/.bashrc
    source ~/.bashrc

    # macOS (Zsh)
    echo 'export UV_CACHE_DIR="$HOME/.uv-cache"' >> ~/.zshrc
    source ~/.zshrc

    # Agar penerapan berhasil, beri waktu beberapa menit lalu cek kembali dengan uv cache dir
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
uv add fastapi uvicorn

# Hapus paket yang tidak lagi dipakai
uv remove uvicorn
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
uv tool install ruff
uv tool upgrade --all
```

## NOTE: Perbedaan uv add vs uvx vs uv tool

1. Penggunaan library (digunakan pada code) 
    - **uv add <nama-library>**: Menambahkan library secara khusus ke dalam satu proyek (bisa di-import di file .py proyek tersebut).

2. Penggunaan CLI (digunakan pada terminal)
    - **uvx <nama-tool>**: Menjalankan aplikasi CLI secara sementara tanpa menginstalnya ke sistem (cocok untuk testing).
    - **uv tool install <nama-tool>**: Menginstal aplikasi CLI secara permanen dan global ke lokal PC.

3. Jika terdapat package Hibrida maka tetap gunakan **uv add** di proyek, karena aplikasi CLI butuh membaca kode dan library lain yang ada di dalam project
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

## NOTE: Flag yang sering digunakan

1. Flag Penting pada `uv add`:
    - **--dev**: Memasukkan paket ke kelompok khusus pengembangan (seperti pytest atau ruff), bukan paket utama aplikasi.
    - **--group <nama-grup>**: Memasukkan paket ke grup tertentu yang di tentukan sendiri.
    - **--optional <nama-fitur>**: Menandai paket sebagai fitur tambahan opsional.
    - **--no-sync**: Menambahkan paket ke konfigurasi proyek tanpa langsung menginstalnya ke .venv saat itu juga.
    - **--editable**: Menginstal paket lokal dalam mode editable agar perubahan kode langsung terbaca tanpa instal ulang.
    - **--upgrade (atau -U)**: Memperbarui versi paket yang sudah ada ke versi terbaru yang sesuai aturan.

2. Flag Penting pada `uv sync`:
    - **--no-dev**: Tidak menginstal paket dari grup dev (sangat umum dipakai di server atau deployment produksi).
    - **--group <nama-grup>**: Mengikutsertakan grup dependensi tertentu (misalnya --group docs).
    - **--no-group <nama-grup>**: Mengecualikan grup dependensi tertentu.


# NOTE - Daftar Flag pada Perintah `uv init`

Selain `--app` dan `--bare`, `uv init` memiliki sejumlah *flag* lain yang dikelompokkan berdasarkan jenis proyek, konfigurasi *build*, hingga inisialisasi Git.

## 1. *Flag* Jenis Proyek & Struktur (*Project Layout*)
* **`--lib`**: Membuat proyek bertipe *library* (pustaka) yang bisa diimpor oleh proyek lain. Strukturnya menggunakan folder `src/`, menyertakan `[build-system]`, tetapi tidak membuat *entry point* skrip.
* **`--package`**: Memaksa proyek dikonfigurasi sebagai *package* yang dapat di-*build* dan didistribusikan (pada versi `uv` terbaru, ini adalah perilaku *default* yang sama dengan `--app`).
* **`--no-package`**: Membuat proyek datar (*flat layout*) tanpa folder `src/` dan tanpa `[build-system]`. Cocok untuk skrip atau aplikasi internal yang tidak akan dipublikasikan ke PyPI.
* **`--script`**: Membuat satu file skrip Python mandiri (misalnya `uv init --script tugas.py`) yang sudah disisipi header metadata PEP 723, sehingga *dependency* bisa langsung ditanam di dalam file skrip tersebut tanpa butuh `pyproject.toml`.

## 2. *Flag* Konfigurasi & Metadata
* **`--name <nama>`**: Menentukan nama proyek secara spesifik jika Anda ingin namanya berbeda dari nama folder tempat Anda menjalankan perintah.
* **`--description <teks>`**: Langsung mengisi kolom `description` di dalam file `pyproject.toml`.
* **`--python <versi>`**: Mengunci proyek ke versi Python tertentu (misalnya `--python 3.12`) dan otomatis membuat file `.python-version`.
* **`--pin-python` / `--no-pin-python`**: Mengatur apakah `uv init` perlu membuat file `.python-version` atau tidak.
* **`--build-backend <nama>`**: Memilih sistem *build* yang diinginkan (seperti `hatch`, `flit`, `pdm`, `setuptools`, `maturin`, atau bawaan `uv`).

## 3. *Flag* Kontrol Versi & *Workspace*
* **`--vcs <git|none>`**: Mengatur apakah direktori otomatis diinisialisasi sebagai repositori Git beserta file `.gitignore` (`--vcs git`), atau tidak sama sekali (`--vcs none`).
* **`--no-readme`**: Mencegah pembuatan file `README.md` saat inisialisasi.
* **`--no-workspace`**: Mencegah proyek baru otomatis tergabung ke dalam *workspace* `uv` jika folder induknya merupakan sebuah *workspace*.

---

> **Tips:** Anda dapat melihat seluruh daftar *flag* beserta penjelasan lengkap yang sesuai dengan versi `uv` yang terpasang di komputer Anda dengan menjalankan `uv init --help` di terminal.
