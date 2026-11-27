# ALUR TEKNIS & DATA FLOW — `@badriana/ai-core`

**Document Version:** `1.1.0`  
**Package Name:** `@badriana/ai-core`  
**Ringkasan:** Alur eksekusi 6 tahap dari dokumen mentah hingga jawaban AI RAG, dengan pemisahan jelas antara tugas package dan tugas aplikasi.

---

## 1. Diagram Alur Pipeline End-to-End

```mermaid
flowchart TD
    A["INPUT DOKUMEN\n(PDF / TXT / Markdown / Base64)"] --> B["TAHAP 1: PARSING\nai.document.parse()"]
    B --> C["TAHAP 2: CHUNKING & VISION OPSIONAL\nchunk() + evaluateImageQuality()"]
    C --> D["TAHAP 3: EMBEDDING SUB-BATCH\nembedTexts() (batch 50 + dimensions)"]
    D --> E["TAHAP 4: PENYIMPANAN VEKTOR\n(Database / Vector DB Milik Aplikasi)"]

    U["PERTANYAAN USER"] --> F["TAHAP 5: QUERY VECTORIZATION & RETRIEVAL\nai.query.create() ➔ Vector Search di DB Aplikasi"]
    E -->|"Top-K Chunks"| F
    F --> G["TAHAP 6: GENERASI JAWABAN RAG\nai.chat.generate() / ai.chat.stream()"]
    G --> H["OUTPUT KE USER\n(text, citations, usage, raw)"]
```

---

## 2. Rincian 6 Tahap Eksekusi

### Tahap 1: Parsing & Normalisasi (`ai.document.parse`)
- Mendeteksi format dari `mimeType`, magic bytes PDF (`%PDF-`), Base64 Data URI, atau ekstensi file (`.pdf`, `.txt`, `.md`).
- Mengekstrak teks lalu menormalisasi dengan `normalize()` tanpa merusak indentasi sub-list maupun blok kode ber-fence.
- Memindai gambar PNG/JPEG tertanam di PDF dan membaca dimensi fisik (`width`, `height`) langsung dari header biner (`IHDR` / `SOF`).

### Tahap 2: Chunking Struktural & Pemrosesan Gambar (`ai.document.create`)
- Memecah teks menjadi `TextChunk`, `TableChunk` (dengan pengulangan header tabel), dan `CodeChunk` (dengan fence utuh), serta menyertakan breadcrumb heading ke `chunk.source.section` (`preserveHeaders: true`).
- Jika `describeImages: false` atau `vision: false`, tahap Vision dilewati sepenuhnya (0 token Vision).
- Jika Vision aktif (default), `evaluateImageQuality()` menyaring cover halaman 1, logo `< 120px`, dan banner pipih dengan 0 token cost, lalu memproses gambar valid secara paralel terbatas (`imageConcurrency: 3`).

### Tahap 3: Batch Vector Embedding (`ai.embedding.create` / internal `embedTexts`)
- Memecah array chunk besar ke dalam sub-batch otomatis (default `embeddingBatchSize: 50`) agar aman dari batas payload provider (seperti batas 100 teks pada Gemini).
- Mendukung `embeddingDimensions` / `dimensions` (mis. `768`) dan memvalidasi setiap vektor agar tidak kosong, `NaN`, atau `Infinity`.

### Tahap 4: Penyimpanan Vektor (Tanggung Jawab Aplikasi)
- Aplikasi menyimpan `result.document` dan `result.chunks` (`id`, `type`, `content`, `embedding`, `source`) ke database pilihan sendiri (PostgreSQL + `pgvector`, Prisma, Drizzle, Pinecone, Qdrant, dll.).

### Tahap 5: Vektorisasi Query & Retrieval (`ai.query.create` + DB Aplikasi)
- `ai.query.create({ query })` menormalisasi pertanyaan user dan menghasilkan `q.embedding`.
- Aplikasi menjalankan pencarian kemiripan vektor (Cosine Similarity / `<=>` di `pgvector`) pada database untuk mengambil Top-K chunk relevan.

### Tahap 6: Generasi Jawaban RAG (`ai.chat.generate` / `ai.chat.stream`)
- Menyusun `messages` standar OpenAI: `[system, ...history, user]` dengan label `(Sumber: ...)` dari `metadata.title` / `metadata.source` setiap chunk.
- Mengembalikan `ChatGenerateOutput`:
  - `text`: jawaban teks dari model (bisa dibersihkan untuk WhatsApp/Telegram lewat `ai.utils.cleanMarkdown(text, { preserveLists: true })`).
  - `citations`: daftar sitasi ter-deduplikasi dari `metadata` chunk.
  - `usage`: `{ inputTokens, outputTokens, totalTokens }`.
  - `model`, `finishReason`, dan `raw` (payload asli provider).

---

## 3. Ringkasan API Utama `@badriana/ai-core`

```text
@badriana/ai-core (createAI())
├── ai.document.create()    ➔ Pipeline ingesti penuh (parse + vision opsional + chunk + embed)
├── ai.document.parse()     ➔ Ekstrak teks ternormalisasi, gambar (width/height), & metadata
├── ai.document.chunk()     ➔ Pemecah teks struktural (headings, tables, code blocks)
├── ai.embedding.create()   ➔ Embedding tunggal / batch otomatis + dimensions
├── ai.query.create()       ➔ Normalisasi query + vektor embedding untuk pencarian DB
├── ai.context.build/md/xml ➔ Format konteks RAG (plain text / Markdown / XML)
├── ai.chat.generate/stream ➔ Chat RAG multi-turn (history), multimodal, & streaming SSE
├── ai.image.ocr/describe   ➔ Vision OCR, deskripsi detail, & caption gambar
├── ai.audio.speak/transcr. ➔ Text-to-Speech (tts-1) & Speech-to-Text (whisper-1)
└── ai.utils.*              ➔ countTokens, cleanMarkdown ({ preserveLists }), cost
```
