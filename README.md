# Auto Scraper Berita ATR/BPN

Paket otomatis untuk mengambil berita Kementerian ATR/BPN berdasarkan bulan & tahun berjalan dan menampilkannya di GitHub Pages.

## Isi Paket
- `scrape.py`: Script scraper otomatis yang menghasilkan file `berita-YYYY-MM.csv` dengan kolom `judul`, `tanggal`, `url`, `gambar`, dan `content`.
- `scrape_kepri.py`: Scraper berita daerah Kanwil BPN Kepri (`kepri.atrbpn.go.id/berita-terkini`) yang menghasilkan `berita-kepri-YYYY-MM.csv`. Memakai Playwright karena situsnya aplikasi JavaScript, dan mengimpor fungsi bantu dari `scrape.py` (kedua file harus berada di folder yang sama).
- `index.html`: Halaman web monitoring berita dengan tab sumber (Pusat / Kanwil Kepri) dan menu bulan. Membaca `berita-YYYY-MM.csv` (pusat) dan `berita-kepri-YYYY-MM.csv` (Kepri). Parameter URL: `?s=pusat|kepri&m=YYYY-MM`.
- `requirements.txt`: Daftar library Python yang dibutuhkan.
- `.github/workflows/scrape.yml`: Jadwal otomatis GitHub Actions setiap hari pukul 08:00 WIB (`0 1 * * *` UTC) sekaligus mendukung pemanggilan manual (`Run workflow`).

## Cara Pakai
1. Ekstrak seluruh isi file ZIP ini (termasuk folder `.github/workflows/`).
2. Unggah/timpa seluruh file ke repositori GitHub Anda (`Monthly-Scraper` atau repositori baru).
3. Pastikan di **Settings > Actions > General > Workflow permissions** terpilih **Read and write permissions**.
4. Aktifkan **Settings > Pages** dari branch `main` folder `/ (root)`.

## Kalau scraper Kepri gagal
Job akan merah dan mengunggah artifact `debug-kepri` (HTML halaman + daftar tautan di log). Biasanya cukup menyesuaikan pola tautan di fungsi `norm_url()` atau daftar `NEXT_SELECTORS` di `scrape_kepri.py`. Berita pusat tetap tersimpan.
