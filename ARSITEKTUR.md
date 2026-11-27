# ARSITEKTUR.md — Arsitektur Sistem `@badriana/ai-core`

**Document Version:** `1.1.0`  
**Package Name:** `@badriana/ai-core`  
**Prinsip Utama:** Zero Heavy Dependencies (hanya `pdf-parse`), 100% Decoupled (tidak mengikat DB/ORM/framework), 100% Vendor-Agnostic (OpenAI-compatible + custom transport), Strict TypeScript.

---

## 1. Prinsip Desain

1. **Layout-Aware & Structure-Aware Processing**: Dokumen PDF/Markdown/TXT tidak dipecah sebagai string polos, melainkan diparsing dan dipotong menjadi elemen terstruktur (`TextChunk`, `TableChunk`, `CodeChunk`, dan `ImageChunk`) lengkap dengan breadcrumb heading Markdown (`chunk.source.section`).
2. **Zero Synthetic Fabrication & 0-Token Image Filtering**: Tidak ada pembuatan gambar sintetis palsu atau tebakan intent berbasis kata kunci. Dimensi `width` dan `height` gambar PDF dibaca langsung dari header biner PNG (`IHDR`) dan JPEG (`SOF0`–`SOF15`) agar `evaluateImageQuality()` menyaring logo/banner sebelum memanggil Vision AI.
3. **Stateless & Application-Owned Storage**: `@badriana/ai-core` tidak menyimpan database vektor maupun riwayat chat. Aplikasi bebas memilih PostgreSQL/`pgvector`, Prisma, Drizzle, Pinecone, Qdrant, atau penyimpanan lain.
4. **Transparent Error & Transport Control**: `DefaultTransport` mendukung `timeoutMs` (default `60_000` ms) dan `AbortSignal`, serta melempar `AIError` terstruktur dengan `status` HTTP dan flag `retryable` (`429` / `>= 500`) agar aplikasi bisa menentukan kebijakan retry/fallback sendiri.

---

## 2. Diagram Arsitektur End-to-End

```mermaid
flowchart TD
    subgraph InputLayer ["1. LAYER INGESTI & PARSING"]
        PDF["File PDF / TXT / Markdown / Base64"] --> Parser["parser/parse.ts & parser/pdf.ts\n(Text Extractor + PNG/JPEG Header Scanner)"]
        Parser --> Normalizer["utils/normalize.ts\n(Preserves Nested Lists & Code Blocks)"]
    end

    subgraph ChunkingLayer ["2. LAYER CHUNKING & IMAGE PROCESSING"]
        Normalizer --> Chunker["chunker/chunk.ts\n(O(N) Offsets, Header Breadcrumbs, Table & Code Chunks)"]
        Parser --> ImageFilter["utils/imageFilter.ts\n(0-Token Cover/Logo/Aspect Filter)"]
        ImageFilter --> VisionProcessor["ai/image/internal.ts\n(Opsional, Bounded Concurrency default 3)"]
        Chunker --> ChunksCombined["Chunk[]\n(text | table | code | image)"]
        VisionProcessor --> ChunksCombined
    end

    subgraph EmbeddingLayer ["3. LAYER EMBEDDING & STORAGE APLIKASI"]
        ChunksCombined --> Embedder["ai/embedding/internal.ts\n(Auto Sub-Batching 50 + Matryoshka dimensions)"]
        Embedder --> VectorDB[("Database / Vector DB Milik Aplikasi\n(pgvector / Prisma / Pinecone / Qdrant)")]
    end

    subgraph RetrievalLayer ["4. LAYER QUERY & CONTEXT BUILDER"]
        UserQ["Pertanyaan User"] --> QueryEmbed["ai/query/create.ts\n(Normalize + Query Vectorization)"]
        QueryEmbed --> VectorDB
        VectorDB -->|"Top-K Chunks"| PromptBuilder["ai/chat/prompt.ts & ai/context/build.ts\n(System + Multi-Turn History + Contexts + Source Labels)"]
    end

    subgraph LLMLayer ["5. LAYER TRANSPORT & GENERASI"]
        PromptBuilder --> Transport["client/transport.ts\n(DefaultTransport timeoutMs/AbortSignal atau Custom Transport)"]
        Transport --> Generate["ai/chat/generate.ts & ai/chat/stream.ts\n(Text, Citations, Usage, Raw Response / SSE)"]
    end
```

---

## 3. Struktur Modul (`src/`)

```text
src/
├── ai/
│   ├── audio/               # ai.audio.speak (default tts-1) & ai.audio.transcribe (default whisper-1)
│   ├── chat/                # ai.chat.generate, ai.chat.stream, ai.chat.prompt (multi-turn history + citations)
│   ├── context/             # ai.context.build, ai.context.markdown, ai.context.xml
│   ├── document/            # ai.document.create (describeImages/vision toggle), parse, chunk
│   ├── embedding/           # ai.embedding.create + sub-batching & dimensions
│   ├── image/               # ai.image.ocr, ai.image.describe, ai.image.caption
│   ├── query/               # ai.query.create (normalisasi + vektor query)
│   └── utils/               # countTokens, cleanMarkdown (preserveLists), cost
├── chunker/                 # Structure-aware chunking engine (O(N) offsets, headings, tables, code)
├── client/                  # createAI, resolveConfig, capability resolution, DefaultTransport
├── embedding/               # Embedding validation helper untuk pipeline dokumen
├── errors/                  # RagError, AIError (status, retryable), AIConfigError, dll.
├── parser/                  # Parser registry (PDF, TXT/MD, Base64 Data URI, PNG/JPEG dimensions)
├── utils/                   # normalize, evaluateImageQuality, uuid
├── createDocument.ts        # Core ingestion pipeline (dipakai ai.document.create & legacy export)
├── createQuery.ts           # Standalone legacy query embedding helper
├── types.ts                 # Core knowledge & chunk interfaces
└── index.ts                 # Root public entry point
```

---

## 4. Skema Data Utama

### `Chunk` Union (`src/types.ts`)
- **`TextChunk`** (`type: 'text'`): Paragraf teks dengan `id`, `index`, `startOffset`, `endOffset`, `content`, dan `source` (`filename`, `mimeType`, `section?`).
- **`TableChunk`** (`type: 'table'`): Tabel Markdown dengan `headers`, `rows`, dan duplikasi header + separator saat dipecah lintas chunk.
- **`CodeChunk`** (`type: 'code'`): Blok kode ber-fence dengan `language` opsional dan fence utuh saat dipecah.
- **`ImageChunk`** (`type: 'image'`): Gambar hasil Vision AI / `imageProcessor` dengan `kind`, `image` (`dataUrl`, `mimeType`, `width?`, `height?`, `page?`), dan `metadata` (`title`, `caption`, `alt`, `page`).

Setiap chunk yang dihasilkan `ai.document.create()` berbentuk `ChunkEmbedding` (`Chunk & { readonly embedding: readonly number[] }`).

---

## 5. Konfigurasi & Environment Variables (`resolveConfig`)

Urutan prioritas konfigurasi: **explicit config (`createAI({...})`) ➔ environment (`AI_*`) ➔ defaults**.

```env
AI_PROVIDER=openrouter
AI_API_KEY=sk-...
AI_BASE_URL=https://openrouter.ai/api/v1
AI_CHAT_MODEL=openai/gpt-4.1-mini
AI_EMBEDDING_MODEL=openai/text-embedding-3-small
AI_EMBEDDING_DIMENSIONS=768
AI_VISION_MODEL=google/gemini-2.5-flash
AI_AUDIO_MODEL=tts-1
AI_AUDIO_TRANSCRIBE_MODEL=whisper-1
AI_TIMEOUT_MS=60000
```

Untuk strategi failover atau retry di lingkungan produksi, aplikasi cukup memeriksa `err instanceof AIError && err.retryable` (HTTP `429` / `5xx`) lalu menjalankan retry atau berpindah ke model cadangan sesuai kebijakan aplikasi.
