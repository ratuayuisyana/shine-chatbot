# Shine Chatbot + RAG

Shine Chatbot adalah aplikasi chatbot berbasis website yang menggunakan Flask (Python) dan Google Gemini API. Aplikasi ini dilengkapi dengan fitur **RAG (Retrieval-Augmented Generation)** sehingga chatbot dapat memberikan jawaban berdasarkan dokumen pengetahuan yang diunggah pengguna dalam format `.txt`, `.md`, dan `.pdf`.

## 1. Persiapan

Sebelum menjalankan aplikasi, pastikan perangkat sudah memiliki:

- Python versi 3.10 atau lebih baru.
- Koneksi internet.
- API Key Google Gemini dari [Google AI Studio](https://aistudio.google.com/app/apikey).
- Visual Studio Code.

**Keamanan API Key:** Simpan API Key hanya di file `.env`. Jangan membagikan atau mengunggah file `.env` ke GitHub.

## 2. Membuka Proyek di VS Code

1. Ekstrak folder project.
2. Buka Visual Studio Code.
3. Pilih **File → Open Folder**.
4. Pilih folder `shine-chatbot`.

## 3. Membuat Virtual Environment

Buka terminal di VS Code, kemudian jalankan perintah berikut:

**Windows PowerShell:**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

Jika PowerShell menolak aktivasi, gunakan Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

## 4. Menginstal Library

Pastikan virtual environment sudah aktif, kemudian jalankan:

```bash
python -m pip install -r requirements.txt
```

## 5. Mengatur API Key Gemini

Salin file `.env.example` menjadi `.env`.

Untuk Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Buka file `.env`, kemudian isi API Key Gemini:

```env
GEMINI_API_KEY=API_KEY_BARU_ANDA
GEMINI_MODEL=gemini-2.5-flash
```

Ganti `API_KEY_BARU_ANDA` dengan API Key milik sendiri. Jangan menggunakan tanda kutip pada nilai API Key.

## 6. Menjalankan Aplikasi

Jalankan perintah berikut melalui terminal VS Code:

```bash
python app.py
```

Setelah server berhasil dijalankan, buka browser dan akses alamat:

**http://127.0.0.1:5001**

Biarkan terminal tetap berjalan selama aplikasi digunakan. Untuk menghentikan server, tekan `Ctrl + C`.

## 7. Menggunakan Fitur RAG

Fitur RAG memungkinkan chatbot menjawab pertanyaan berdasarkan dokumen yang dimasukkan ke dalam basis pengetahuan.

Langkah penggunaan:

1. Jalankan aplikasi Shine Chatbot.
2. Buka panel **Basis Pengetahuan** pada sidebar.
3. Klik tombol **Unggah Dokumen**.
4. Pilih dokumen berformat PDF, TXT, atau MD dengan ukuran maksimal 10 MB.
5. Tunggu hingga dokumen berhasil diproses.
6. Ajukan pertanyaan yang berkaitan dengan isi dokumen.
7. Periksa bagian sumber jawaban untuk melihat dokumen yang digunakan chatbot.

Dokumen juga dapat dimasukkan secara langsung ke folder `knowledge/`. Dokumen tersebut akan diproses ketika aplikasi dijalankan.

Pengguna dapat menghapus dokumen melalui tombol hapus dan menonaktifkan fitur RAG melalui pilihan **Gunakan dokumen (RAG)**.

### Cara Kerja RAG

```text
UNGGAH DOKUMEN
      |
      v
Ekstraksi teks dokumen
      |
      v
Pemotongan teks (Chunking)
      |
      v
Pembuatan Embedding Gemini
      |
      v
Penyimpanan indeks dokumen

PROSES PERTANYAAN
      |
      v
Embedding pertanyaan
      |
      v
Pencarian kemiripan dokumen
      |
      v
Pengambilan potongan dokumen relevan
      |
      v
Pemrosesan oleh Gemini
      |
      v
Jawaban dan sumber referensi
```

### Pengaturan RAG

Pengaturan RAG dapat disesuaikan melalui file `.env`.

| Variabel | Nilai Bawaan | Fungsi |
|---|---|---|
| `EMBED_MODEL` | `gemini-embedding-001` | Model embedding |
| `EMBED_DIM` | `768` | Dimensi vektor |
| `RAG_TOP_K` | `4` | Jumlah potongan dokumen yang diambil |
| `RAG_MIN_SCORE` | `0.40` | Ambang batas kemiripan |
| `RAG_CHUNK_SIZE` | `800` | Ukuran potongan teks |
| `RAG_CHUNK_OVERLAP` | `150` | Tumpang tindih antarpotongan |
| `RAG_MAX_UPLOAD_MB` | `10` | Batas ukuran dokumen |

## 8. Struktur Folder Proyek

Berikut struktur folder Shine Chatbot:

```text
shine-chatbot/
├── app.py
├── rag.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
├── knowledge/
│   └── contoh-tentang-rag.md
├── rag_data/
├── templates/
│   └── index.html
└── static/
    ├── app.js
    └── style.css
```

Keterangan:

- `app.py`: Menjalankan server Flask dan menangani API chatbot.
- `rag.py`: Mengelola proses RAG, ekstraksi teks, embedding, dan pencarian dokumen.
- `requirements.txt`: Daftar library Python yang dibutuhkan.
- `.env.example`: Contoh konfigurasi API Key dan pengaturan aplikasi.
- `.gitignore`: Mengatur file yang tidak perlu diunggah ke GitHub.
- `README.md`: Dokumentasi penggunaan aplikasi.
- `knowledge/`: Menyimpan dokumen sumber pengetahuan.
- `rag_data/`: Menyimpan data indeks dokumen yang dibuat otomatis.
- `templates/`: Menyimpan halaman HTML aplikasi.
- `static/app.js`: Mengatur interaksi chatbot dan komunikasi dengan API Flask.
- `static/style.css`: Mengatur tampilan dan desain website.

## 9. Mengatasi Masalah (Troubleshooting)

Beberapa masalah yang mungkin terjadi ketika menjalankan aplikasi:

- **API Key belum diatur:** Pastikan file `.env` sudah dibuat dan API Key sudah diisi.
- **API Key tidak valid:** Periksa kembali API Key atau buat API Key baru melalui Google AI Studio.
- **Error 429 atau quota:** Periksa batas penggunaan API Gemini.
- **Model tidak ditemukan:** Periksa nama model Gemini yang digunakan pada file `.env`.
- **Gagal mengunggah dokumen:** Periksa format, ukuran file, koneksi internet, dan API Key.
- **Dokumen PDF tidak terbaca:** PDF hasil pemindaian gambar membutuhkan OCR agar teksnya dapat diekstrak.
- **ModuleNotFoundError:** Aktifkan virtual environment dan instal ulang library menggunakan `requirements.txt`.

## 10. Catatan Pengembangan

Shine Chatbot merupakan aplikasi pembelajaran berbasis Flask dan Google Gemini API. Sebelum digunakan secara publik atau diterapkan pada lingkungan produksi, aplikasi perlu dilengkapi dengan autentikasi pengguna, pembatasan penggunaan API, perlindungan keamanan, logging yang aman, serta konfigurasi deployment produksi.

**Dikembangkan sebagai proyek chatbot AI berbasis website dengan integrasi Google Gemini API dan teknologi RAG.**