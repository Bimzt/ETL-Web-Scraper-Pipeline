# ETL Web Scraper Pipeline — Fashion Catalog

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.2%2B-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4.12%2B-4B8BBE)](https://www.crummy.com/software/BeautifulSoup/)
[![Pytest](https://img.shields.io/badge/Tests-9%20Passed-2EA44F?logo=pytest&logoColor=white)](https://docs.pytest.org/)

> Pipeline **ETL (Extract, Transform, Load)** modular berbasis Python yang mengekstrak data katalog produk fashion secara otomatis dari situs web multi-halaman, melakukan pembersihan dan standardisasi tipe data serta konversi mata uang, lalu memuat hasilnya ke **CSV lokal**, **PostgreSQL**, dan **Google Sheets** dengan cakupan *unit test* terisolasi.

---

## Latar Belakang & Permasalahan

Data katalog produk di situs web e-commerce umumnya tersaji dalam HTML tidak terstruktur yang tersebar di banyak halaman, mengandung nilai cacat/placeholder (`"Unknown Product"`, `"Invalid Rating"`, `"Price Unavailable"`), format string bercampur teks (`"$10.5"`, `"4.8 / 5"`, `"3 Colors"`, `"Size: L"`, `"Gender: Men"`), serta belum siap digunakan untuk analitik bisnis maupun pelaporan tim.

Proyek ini membangun pipeline ETL terstandar dan teruji secara otomatis untuk mengubah halaman katalog web menjadi dataset bersih dalam mata uang Rupiah (IDR) yang langsung tersinkronisasi ke penyimpanan lokal dan cloud.

---

## Tujuan & Fitur Utama

- **Extract Otomatis Multi-Halaman (`utils/extract.py`):** Melakukan *web scraping* pada halaman 1 s.d. 50 di `https://fashion-studio.dicoding.dev/` menggunakan `requests.Session()` (dengan *User-Agent* browser dan timeout 10 detik) serta `BeautifulSoup` (`html.parser`), lengkap dengan pencatatan `timestamp` ekstraksi.
- **Transform & Data Cleansing (`utils/transform.py`):**
  - Menghapus baris kosong (`dropna()`) dan duplikat (`drop_duplicates()`).
  - Membuang entri tidak valid: `Unknown Product`, `Invalid Rating`, dan `Price Unavailable`.
  - Mengekstrak nilai numerik `Rating` (`float64`) dan `Colors` (`int64`) menggunakan regex, serta menghapus prefiks `Size: ` dan `Gender: `.
  - Mengonversi harga dari USD ke IDR dengan kurs **1 USD = Rp16.000** (`float64`).
- **Load Multi-Target (`utils/load.py`):**
  1. **CSV Lokal:** Menyimpan output bersih ke `products.csv`.
  2. **PostgreSQL:** Memuat tabel `products` via SQLAlchemy (`if_exists='replace'`, otomatis menormalisasi prefix `postgres://` → `postgresql://`).
  3. **Google Sheets:** Memperbarui `Sheet1!A1` melalui Google Sheets API v4 menggunakan kredensial *Service Account*.
- **Automated Unit Testing (`tests/`):** Menguji seluruh skenario normal dan penanganan error secara terisolasi menggunakan `unittest.mock` dan `pytest`.

---

## Arsitektur Pipeline

```text
https://fashion-studio.dicoding.dev/ (Page 1–50)
        │
        ▼  [Extract: utils/extract.py]
Raw Product Dicts (Title, Price, Rating, Colors, Size, Gender, timestamp)
        │
        ▼  [Transform: utils/transform.py]
Clean DataFrame (Filter invalid, regex parsing, USD → IDR × 16,000)
        │
        ├──► [Load CSV]       ──► products.csv (867 baris bersih)
        ├──► [Load Postgres]  ──► PostgreSQL table `products`
        └──► [Load GSheets]   ──► Google Sheets API v4 (`Sheet1!A1`)
```

---

## Struktur Repositori

```text
ETL-Web-Scraper-Pipeline/
├── main.py                    # Entry point orkestrasi Extract → Transform → Load
├── products.csv               # Output dataset bersih hasil eksekusi pipeline (867 baris)
├── requirements.txt           # Daftar dependensi Python
├── utils/
│   ├── extract.py             # Modul web scraping multi-halaman (Requests + BeautifulSoup)
│   ├── transform.py           # Modul pembersihan, validasi & konversi mata uang (Pandas)
│   └── load.py                # Modul export ke CSV, PostgreSQL & Google Sheets API
├── tests/
│   ├── test_extract.py        # Unit test scraping sukses & penanganan RequestException
│   ├── test_transform.py      # Unit test transformasi tipe data & KeyError
│   └── test_load.py           # Unit test penyimpanan CSV, Postgres & GSheets (dengan mocking)
└── README.md
```

---

## Persyaratan Sistem & Teknologi

- **Python:** 3.12+
- **Library Utama:** `pandas~=2.2`, `requests~=2.32`, `beautifulsoup4~=4.12`, `sqlalchemy~=2.0`, `psycopg2-binary~=2.9`, `google-auth~=2.36`, `google-api-python-client~=2.152`, `pytest-cov~=6.0`, `python-crontab~=3.2`
- **Opsional (untuk target database & cloud):** Server PostgreSQL aktif dan file kredensial Google Cloud Service Account (`google-sheets-api.json`).

---

## Setup & Cara Menjalankan

### 1. Clone Repositori & Instal Dependensi
```bash
git clone https://github.com/Bimzt/ETL-Web-Scraper-Pipeline.git
cd ETL-Web-Scraper-Pipeline
pip install -r requirements.txt
```

### 2. Konfigurasi Target Penyimpanan
Buka `main.py` dan sesuaikan kredensial target Load:
```python
DB_URL = "postgresql://username:password@localhost:5432/ETL Sederhana"
SPREADSHEET_ID = "yourspreadsheetsid"
CREDS_FILE = "google-sheets-api.json"
```
Letakkan file `google-sheets-api.json` di direktori utama jika ingin mengaktifkan unggah ke Google Sheets.

### 3. Jalankan ETL Pipeline
```bash
python main.py
```
Log progres ekstraksi per halaman, ringkasan tipe data (`clean_data.info()`), serta status penyimpanan ke ketiga target akan ditampilkan di terminal.

### 4. Jalankan Pengujian Otomatis (Unit Tests & Coverage)
```bash
# Menjalankan seluruh unit test
python -m pytest tests -v

# Menjalankan test beserta laporan coverage
coverage run -m pytest tests
coverage report -m
```

---

## Hasil Eksekusi Pipeline & Pengujian

### 1. Output Dataset Bersih (`products.csv`)
Dari hasil eksekusi pipeline tersimpan di `products.csv`:
- **Jumlah Baris & Kolom:** **867 produk unik × 7 kolom** (`Title`, `Price`, `Rating`, `Colors`, `Size`, `Gender`, `timestamp`), dengan **0 nilai kosong (null)**.
- **Rentang Harga (IDR):** `Rp805,600` s.d. `Rp8,794,880` (rata-rata **Rp4,804,335.32**).
- **Rentang Rating:** `3.0` s.d. `5.0` (rata-rata **3.99**).
- **Distribusi Atribut:**
  - **Gender:** `Women` (300), `Unisex` (300), `Men` (267)
  - **Size:** `M` (200), `L` (200), `XL` (200), `XXL` (200), `S` (67)
  - **Colors:** `3` varian warna pada seluruh 867 produk

### 2. Hasil Unit Testing (`python -m pytest tests -v`)
Seluruh **9 test case** lulus (`9 passed`):
- `tests/test_extract.py`: `test_scrape_data_success`, `test_scrape_data_request_error` — **PASSED**
- `tests/test_transform.py`: `test_transform_data_cleaning`, `test_transform_data_key_error` — **PASSED**
- `tests/test_load.py`: `test_load_to_csv`, `test_load_to_csv_error`, `test_load_to_postgres`, `test_load_to_postgres_error`, `test_load_to_gsheets` — **PASSED**

---

## Catatan & Pengembangan Selanjutnya

- Kredensial `DB_URL`, `SPREADSHEET_ID`, dan `google-sheets-api.json` tidak disertakan di repositori demi keamanan; pastikan untuk memindahkannya ke *environment variables* (`.env`) pada lingkungan produksi.
- Dapat dikembangkan lebih lanjut dengan penjadwalan otomatis menggunakan `python-crontab` atau orchestrator seperti Apache Airflow.
