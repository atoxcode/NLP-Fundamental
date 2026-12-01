# NLP Fundamental: Teori dan Implementasi Pemrosesan Bahasa Alami

Repositori kode pendamping untuk buku **_NLP Fundamental: Teori dan Implementasi Pemrosesan Bahasa Alami_** (Penerbit Madza, 2026).

Repositori ini berisi seluruh kode Python, notebook, dan dataset yang digunakan dalam buku, sehingga pembaca dapat menjalankan, memodifikasi, dan bereksperimen dengan setiap contoh secara langsung, tanpa perlu mengetik ulang dari halaman cetak.

<!-- Ganti badge/tautan di bawah sesuai repositori Anda -->
![Python](https://img.shields.io/badge/python-3.11-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Bahasa](https://img.shields.io/badge/bahasa-Indonesia-red)

---

## Tentang Buku

Buku ini membahas perjalanan Natural Language Processing (NLP), dari pendekatan berbasis aturan (*rule-based*) dan statistik klasik hingga arsitektur modern berbasis Transformer dan Large Language Model. Setiap topik disajikan dengan dua sisi yang saling melengkapi:

- **Fondasi konseptual**: intuisi, formulasi matematis, dan contoh perhitungan langkah demi langkah.
- **Implementasi praktis**: kode Python siap jalan menggunakan pustaka standar industri dan riset.

Ciri khas buku ini adalah **fokus pada Bahasa Indonesia**. Contoh-contoh menggunakan teks berbahasa Indonesia dan perangkat yang dirancang untuknya, seperti Sastrawi (stemming), Stanza, IndoBERT, dan model FastText Bahasa Indonesia.

| Informasi | Keterangan |
|---|---|
| Judul | NLP Fundamental: Teori dan Implementasi Pemrosesan Bahasa Alami |
| Penulis | Dr. Eng. Defry Hamdhana, Dr. Amalia |
| Penerbit | Penerbit Madza |
| Tahun terbit | 2026 |
| Tebal | 163 halaman |
| ISBN | `[isi ISBN]` |

**Sasaran pembaca:** mahasiswa S1/S2 Informatika dan bidang terkait, dosen pengampu mata kuliah NLP, serta praktisi yang ingin membangun sistem pemrosesan bahasa untuk konteks Indonesia.

---

## Struktur Repositori

<!-- Sesuaikan nama folder dan judul bab dengan daftar isi final buku -->

```
nlp-fundamental/
├── bab01_pengantar_nlp/
├── bab02_dasar_linguistik/
├── bab03_praproses_teks/
├── bab04_representasi_teks/
├── bab05_klasifikasi_teks/
├── bab06_word_embeddings/
├── bab07_pos_tagging/
├── bab08_named_entity_recognition/
├── bab09_information_retrieval/
├── bab10_transformer_dan_llm/
├── data/                  # dataset kecil yang dipakai di buku
├── models/                # tempat model pre-trained (tidak di-commit)
├── environment.yml
├── requirements.txt
└── README.md
```

### Peta Bab dan Kode

| Bab | Topik | Pustaka utama |
|---|---|---|
| 1 | Pengantar NLP: sejarah, tantangan, dan lanskap aplikasi | – |
| 2 | Dasar linguistik untuk NLP: morfologi, sintaksis, semantik, pragmatik | NLTK |
| 3 | Praproses teks: tokenisasi, normalisasi, *stopword*, stemming dan lematisasi | NLTK, PySastrawi, spaCy |
| 4 | Representasi teks: Bag-of-Words, TF-IDF, n-gram | scikit-learn |
| 5 | Klasifikasi teks: analisis sentimen, evaluasi, *cross-validation* | scikit-learn |
| 6 | Word embeddings: hipotesis distribusional, Word2Vec, FastText | gensim, fasttext |
| 7 | POS tagging: pendekatan berbasis aturan, HMM | NLTK, Stanza |
| 8 | Named Entity Recognition: CRF hingga model berbasis Transformer | transformers, seqeval |
| 9 | Information Retrieval: Boolean, Vector Space Model, BM25, inverted index | rank-bm25, scikit-learn |
| 10 | Transformer dan LLM: IndoBERT, *sentence embeddings* | transformers, sentence-transformers, torch |

Nama berkas di setiap folder mengikuti nomor listing di buku. Contohnya, `listing_3_2.py` berarti Listing 3.2 di Bab 3, sehingga kode mudah dicocokkan dengan halaman buku.

---

## Persiapan Lingkungan

Seluruh kode diuji dengan **Python 3.11**. Python 3.12 tidak disarankan karena beberapa dependensi (terutama spaCy 3.7 dan pydantic) dapat mengalami masalah kompatibilitas.

### Opsi A: Conda (disarankan)

```bash
git clone https://github.com/[username]/nlp-fundamental.git
cd nlp-fundamental

conda env create -f environment.yml
conda activate nlp
```

### Opsi B: pip + venv

```bash
git clone https://github.com/[username]/nlp-fundamental.git
cd nlp-fundamental

python3.11 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Unduh resource tambahan

Beberapa pustaka memerlukan data atau model yang diunduh terpisah:

```bash
# Data NLTK
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"

# Model Stanza Bahasa Indonesia
python -c "import stanza; stanza.download('id')"
```

### Model FastText Bahasa Indonesia (Bab 6)

Bab 6 menggunakan model pre-trained `cc.id.300.bin` dari Facebook AI (Meta). Ukuran model ini beberapa gigabyte, sehingga **tidak disertakan dalam repositori**. Unduh secara manual lalu letakkan di folder `models/`:

```bash
cd models
wget https://dl.fbaipublicfiles.com/fasttext/vectors-crawl/cc.id.300.bin.gz
gunzip cc.id.300.bin.gz
```

> Folder `models/` sudah tercantum di `.gitignore` agar berkas berukuran besar tidak ikut ter-commit.

---

## Cara Menggunakan

Jalankan skrip dari root repositori:

```bash
python bab03_praproses_teks/listing_3_1.py
```

Atau buka notebook:

```bash
jupyter lab
```

**Saran belajar:** baca penjelasan konsep di buku terlebih dahulu, jalankan kodenya, lalu ubah satu hal (input, parameter, atau dataset) dan amati perubahan hasilnya. Latihan soal di akhir setiap bab dapat dikerjakan langsung dengan memodifikasi kode di repositori ini.

---

## Pemecahan Masalah Umum

| Masalah | Penyebab umum | Solusi |
|---|---|---|
| `ModuleNotFoundError` padahal paket sudah diinstal | Paket terpasang di Python sistem, bukan di environment `nlp` | Pastikan environment aktif (`conda activate nlp`), lalu cek `which python`. Di VS Code, pilih interpreter `nlp` lewat *Python: Select Interpreter*. |
| Terminal VS Code tidak mengaktifkan conda | Shell belum diinisialisasi untuk conda | Jalankan `conda init zsh` (atau `bash`), lalu buka ulang terminal. |
| Error pydantic atau `ForwardRef` saat mengimpor spaCy | Versi Python terlalu baru | Gunakan Python 3.11 dan spaCy 3.7.x. |
| `SyntaxError` pada f-string | Tanda kutip dalam dan luar sama | Gunakan tanda kutip ganda di luar dan tunggal di dalam: `f"Kata: {d['kata']}"`. |
| Memori habis saat memuat FastText | Model `.bin` dimuat penuh ke RAM | Siapkan RAM minimal 8 GB, atau gunakan versi model yang direduksi dimensinya (lihat Bab 6). |

---

## Ralat (Errata)

Jika menemukan kesalahan pada buku atau kode, silakan buka [Issue](https://github.com/[username]/nlp-fundamental/issues) dengan menyebutkan:

1. Bab dan nomor halaman atau listing,
2. Isi yang keliru,
3. Perbaikan yang diusulkan (jika ada).

Daftar ralat yang sudah dikonfirmasi akan dicatat di [`ERRATA.md`](ERRATA.md) dan diperbaiki pada cetakan berikutnya.

---

## Kontribusi

Kontribusi berupa perbaikan kode, penambahan contoh, atau dataset Bahasa Indonesia sangat diterima:

1. *Fork* repositori ini,
2. Buat *branch* baru (`git checkout -b perbaikan-bab5`),
3. *Commit* perubahan dengan pesan yang jelas,
4. Ajukan *Pull Request*.

---

## Sitasi

Jika buku atau kode ini Anda gunakan dalam penelitian, tugas akhir, atau materi ajar, mohon sitasi sebagai berikut:

```bibtex
@book{hamdhana2026nlpfundamental,
  title     = {NLP Fundamental: Teori dan Implementasi Pemrosesan Bahasa Alami},
  author    = {Hamdhana, Defry and Amalia},
  publisher = {Penerbit Madza},
  year      = {2026},
  isbn      = {[isi ISBN]}
}
```

---

## Lisensi

- **Kode** dalam repositori ini dirilis di bawah [Lisensi MIT](LICENSE).
- **Isi buku** (teks, gambar, dan ilustrasi) dilindungi hak cipta dan **tidak termasuk** dalam lisensi ini. Repositori ini tidak menggantikan buku.
- Dataset dari pihak ketiga mengikuti lisensi masing-masing sumbernya.

---

## Kontak

**Dr. Eng. Defry Hamdhana**
Program Studi Magister Teknik Informatika, Universitas Malikussaleh

<p>
  <a href="mailto:[defryhamdhana@unimal.ac.id]"><img src="https://img.shields.io/badge/Email-Hubungi%20Penulis-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="[https://scholar.google.com/citations?user=O5PcnWsAAAAJ&hl=en]"><img src="https://img.shields.io/badge/Google%20Scholar-Profil-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
</p>

Dapatkan buku cetaknya melalui tombol berikut:

<p>
  <a href="[https://defryhamdhana.unimal.ac.id/quran]"><img src="https://img.shields.io/badge/Beli%20Buku%20Cetak-Pesan%20Sekarang-2E7D32?style=for-the-badge&logo=bookstack&logoColor=white" alt="Beli Buku Cetak"></a>
</p>
