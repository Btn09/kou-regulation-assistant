# KOU Regulation Assistant

**English** | [Türkçe](README.tr.md)

An assistant that answers questions about Kocaeli University (KOU) regulations, directives, announcements, the academic
calendar and course information, and shows the article it relied on in every answer. A single system for students and
academic/administrative staff. The documents, questions and answers are in Turkish.

Approach: **RAG + RAFT** — documents are found by search (RAG), and the answer model is fine-tuned with that search context
(RAFT: picking the right article, citing the source, refusing when there is no answer).

## Components

| Component | Choice |
|---|---|
| Answer model | Trendyol-LLM-8B-T1 + QLoRA fine-tuning (`kou-asistan-v4`, Ollama, Q4_K_M) |
| Embedding model | bge-m3 (Ollama) |
| Reranking | BAAI/bge-reranker-v2-m3 |
| Vector database | ChromaDB |
| Search | Dense (bge-m3) + BM25, cross-encoder reranking, faculty/department priorities |
| Data generation and judge | qwen3:14b (Ollama; only for training data generation and evaluation) |
| Interface | FastAPI + single-page HTML (`web/index.html`) |

Latest evaluation: **152/174 (87.4%)** correct answers, out-of-scope questions refused 7/8.

---

## Setup

The repository contains only code. The data (~8 GB), the vector database (~2.3 GB) and the model weights are not in the
repository because of their size; they are produced with the steps below.

### 1. Requirements

- Windows 10/11 or Linux, Python 3.12
- NVIDIA GPU (at least 16 GB memory for training; 8 GB is enough to only run it)
- [Ollama](https://ollama.com)
- Disk: ~60 GB (data + models + intermediate training files)

```bash
pip install -r requirements.txt
ollama pull bge-m3
ollama pull qwen3:14b
```

Training is done in a separate virtual environment (`.venv-train`; the training packages at the end of `requirements.txt`:
peft, bitsandbytes, accelerate, datasets). GGUF conversion requires [llama.cpp](https://github.com/ggml-org/llama.cpp):
`convert_hf_to_gguf.py` and `llama-quantize` (`export_ollama.py` looks for them under `../araclar/`).

### 2. Folder layout

The scripts expect the data under `veri/` one level above the repository and the database under `~/kou_rag_chroma`
(change it with the `KOU_CHROMA_DIR` environment variable):

```
KOU_RAG/
├── proje/        this repository (git clone ... proje)
├── veri/         data produced by the scripts
├── yeni_pdfler/  (optional) regulation PDFs added by hand
├── new_veri/     (optional) faculty/vocational school documents
└── araclar/      llama.cpp
```

### 3. Building the data

Run in order (all inside `proje/`, `python -X utf8 <script>`):

| # | Script | What it does | Time |
|---|---|---|---|
| 1 | `web_tara_tam.py` | Crawls KOU websites (pages, announcements, file links) → `veri/web_tam/` | ~2-3 hours |
| 2 | `web_dosya_indir.py` | Downloads PDF/DOCX files from the sites | ~1-2 hours |
| 3 | `dosya_metin.py` | Extracts text from the files | ~30 min |
| 4 | `tablo_metin.py` | Converts fee and calendar tables to text row by row | ~10 min |
| 5 | `mevzuat_tara.py` | Relevant laws/regulations from mevzuat.gov.tr | ~5 min |
| 6 | `akts_tara.py` | ECTS program and course information | ~30 min |
| 7 | `web_yapi.py` | Academic structure (faculties, departments) | ~5 min |
| 8 | `birim_haritasi.py` | Department/program name → faculty map | seconds |
| 9 | `tam_katalog.py` | Document catalog: removes duplicates, short documents, personal lists and non-KOU content; assigns faculties | ~5 min |
| 10 | `belge_isle.py` | Article/chunk splitting + bge-m3 embeddings + ChromaDB (`--artimli`: only changed chunks) | ~2-3 hours |
| 11 | `dersler_isle.py` | Course information into a separate collection | ~1 hour |

Optional:
- `ilgisiz_bul.py` + `ilgisiz_sil.py`: find and remove content unrelated to KOU, then repeat steps 9 and 10.
- `veri_duzenle.py`, `degisiklikleri_cikar.py`, `konu_etiketle.py`: classification, amendment handling and topic labels
  for PDF documents provided by hand (regulation archive). The source PDFs are expected in the `yeni_pdfler/` and
  `new_veri/` folders next to the repository (regulations and directives published by KOU).

### 4. Training the answer model (v4)

Data generation also uses the data of previous versions, so the steps are run in order:

```bash
python -X utf8 test_seti_uret.py                 # test set (test articles are excluded from training)
python -X utf8 generate_raft_data_v2.py --tum    # base question-answer data        (~8 hours)
python -X utf8 generate_raft_data_v3.py          # follow-up question examples      (~3 hours)
python -X utf8 generate_raft_data_v4.py          # detailed examples with current data (~7 hours)
.venv-train/Scripts/python.exe train_qlora.py --v2 --v4     # QLoRA training (~5 hours)
.venv-train/Scripts/python.exe export_ollama.py --v2 --v4   # GGUF + Ollama model kou-asistan-v4
```

`gece_v4.sh` runs the last three steps (data generation, training, export, test) back to back.

### 5. Running

```bash
python -X utf8 web_app.py        # http://127.0.0.1:8000
```

- Ollama must be running (`kou-asistan-v4` and `bge-m3`).
- If the `KOU_ERISIM_KODU` environment variable is set, the site asks for this access code on entry (use it when exposing
  the site to the internet).
- For access from devices on the same network, set `HOST = "0.0.0.0"` in `web_app.py`.

### 6. Evaluation

```bash
bash degerlendir_hepsi.sh <label> --sadece --model kou-asistan-v4
```

Three test sets (general regulations, web documents, new topics; 174 answerable questions + out-of-scope questions) are
scored with qwen3:14b as the judge. Results are written to `veri/test_v3/`.

---

## Code structure

| File | Role |
|---|---|
| `web_app.py`, `web/` | Web server and interface |
| `rag_v3.py` | Search pipeline and chat: faculty/department clarification questions, decision trees, tuition fee table, follow-up questions |
| `rag_v2.py` | Faculty recognition, reranker, shared helpers |
| `kaynak_dogrula.py` | Verifies/fixes the source line |
| `sayi_kontrol.py` | Adds a warning if numbers in the answer are not in the source |
| `belge_bilgisi.py` | Original link and date of a document |
| `raft_format.py` | Model prompt and context format (the same at training and run time) |
| `generate_raft_data*.py`, `train_qlora.py`, `export_ollama.py` | Training data, training, export to Ollama |
| `degerlendir_v3.py`, `hakem_degerlendir.py` | Testing and judge scoring |
