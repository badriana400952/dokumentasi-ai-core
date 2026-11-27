# Panduan Lengkap Developer `@badriana/ai-core` (v1.1.0)

Panduan ini disusun **secara berurutan dari paling dasar hingga siap produksi** agar developer dengan pengalaman ~6 bulan di JavaScript/TypeScript bisa langsung paham konsepnya dan mempraktikkannya tanpa bingung.

Semua contoh kode di bawah ini **100% sesuai dengan API nyata `@badriana/ai-core@1.1.0`**.

---

## Daftar Isi

1. [Bab 1: Memahami Cara Kerja RAG & Peran `@badriana/ai-core`](#bab-1-memahami-cara-kerja-rag--peran-badrianaai-core)
2. [Bab 2: Prasyarat, Instalasi, & Environment Variables (`.env`)](#bab-2-prasyarat-instalasi--environment-variables-env)
3. [Bab 3: Konfigurasi Client (`createAI`)](#bab-3-konfigurasi-client-createai)
4. [Bab 4: Ingesti Dokumen (`ai.document.*`)](#bab-4-ingesti-dokumen-aidocument)
5. [Bab 5: Embedding & Query Pencarian (`ai.embedding.*` & `ai.query.*`)](#bab-5-embedding--query-pencarian-aiembedding--aiquery)
6. [Bab 6: Context Builder & Chat RAG (`ai.context.*` & `ai.chat.*`)](#bab-6-context-builder--chat-rag-aicontext--aichat)
7. [Bab 7: Vision / OCR (`ai.image.*`) & Audio (`ai.audio.*`)](#bab-7-vision--ocr-aiimage--audio-aiaudio)
8. [Bab 8: Utilitas & Penanganan Error (`ai.utils.*` & `AIError`)](#bab-8-utilitas--penanganan-error-aiutils--aierror)
9. [Bab 9: Proyek Mini End-to-End (1 File Langsung Jalan)](#bab-9-proyek-mini-end-to-end-1-file-langsung-jalan)
10. [Bab 10: Testing Tanpa API Key, Produksi, & Catatan Legacy API](#bab-10-testing-tanpa-api-key-produksi--catatan-legacy-api)

---

## Bab 1: Memahami Cara Kerja RAG & Peran `@badriana/ai-core`

Jika Anda baru membangun aplikasi AI berbasis dokumen (**RAG — Retrieval-Augmented Generation**), bayangkan alurnya hanya terdiri dari **4 langkah sederhana**:

```text
[1. INGEST]   Dokumen (PDF / TXT / MD)
                  │  ──► ai.document.create()
                  ▼
[2. SIMPAN]   Simpan chunk + vektor embedding ke Database Anda (PostgreSQL/pgvector, MySQL, dll.)
                  │
[3. CARI]     Pertanyaan User ──► ai.query.create() ──► cari chunk paling mirip di Database Anda
                  │
[4. JAWAB]    Pertanyaan + Chunk Relevan ──► ai.chat.generate() / ai.chat.stream() ──► Jawaban AI
```

### Mengapa `@badriana/ai-core` Tidak Mengurus Database?
Agar Anda bebas memakai database apa pun yang sudah ada di proyek Anda (PostgreSQL + `pgvector`, Prisma, Drizzle, Pinecone, Qdrant, atau array biasa untuk belajar). `@badriana/ai-core` mengurus semua pekerjaan berat AI (parsing, chunking, batch embedding, penyusunan prompt, streaming SSE, OCR, audio), sementara penyimpanan data dan aturan bisnis tetap di aplikasi Anda.

---

## Bab 2: Prasyarat, Instalasi, & Environment Variables (`.env`)

### 2.1 Prasyarat
- **Node.js versi 18 ke atas** (karena package memakai `fetch`, `FormData`, `Blob`, dan `AbortController` bawaan Node.js).
- Akun & API Key dari salah satu provider OpenAI-compatible (**OpenRouter**, **OpenAI**, **Google Gemini**, atau **Ollama** lokal tanpa API key).

### 2.2 Instalasi
```bash
npm install @badriana/ai-core
```

### 2.3 Daftar Resmi Environment Variables (`AI_*`)
`createAI()` membaca konfigurasi dengan urutan prioritas:
**Parameter kode di `createAI({...})` ➔ Environment variable `AI_*` ➔ Nilai default.**

| Variable | Keterangan | Default |
| :--- | :--- | :--- |
| `AI_API_KEY` | API key provider utama | *(wajib diisi kecuali Ollama lokal)* |
| `AI_BASE_URL` | Base URL OpenAI-compatible | `https://openrouter.ai/api/v1` |
| `AI_PROVIDER` | Nama provider (`openrouter`, `openai`, `gemini`, `ollama`, `custom`) | Deteksi otomatis dari `AI_BASE_URL` |
| `AI_CHAT_MODEL` | Model untuk `ai.chat.*` | `openai/gpt-4.1-mini` |
| `AI_EMBEDDING_MODEL` | Model untuk `ai.embedding.*` & `ai.query.*` | `openai/text-embedding-3-small` |
| `AI_EMBEDDING_DIMENSIONS` | Dimensi vektor opsional (mis. `768` untuk model Matryoshka) | *(mengikuti default model)* |
| `AI_VISION_MODEL` | Model untuk `ai.image.*` & Vision di `ai.document.create()` | `google/gemini-2.5-flash` |
| `AI_AUDIO_MODEL` | Model default untuk `ai.audio.speak()` (TTS) | `tts-1` |
| `AI_AUDIO_TRANSCRIBE_MODEL` | Model default untuk `ai.audio.transcribe()` (STT) | `whisper-1` |
| `AI_TIMEOUT_MS` | Timeout HTTP request default dalam milidetik | `60000` (60 detik) |
| `AI_SYSTEM_PROMPT` | System prompt default untuk `ai.chat.*` | Prompt asisten RAG Bahasa Indonesia |
| `AI_IMAGE_PROMPT` | Prompt default untuk deskripsi gambar | Prompt deskripsi visual RAG |

Contoh file `.env`:
```env
AI_PROVIDER=openrouter
AI_API_KEY=sk-or-v1-xxxxxxxxxxxx
AI_CHAT_MODEL=openai/gpt-4.1-mini
AI_EMBEDDING_MODEL=openai/text-embedding-3-small
AI_VISION_MODEL=google/gemini-2.5-flash
```

---

## Bab 3: Konfigurasi Client (`createAI`)

Buat **satu file terpusat** (misalnya `src/lib/ai.ts`) agar client bisa di-import di seluruh proyek.

### 3.1 Mode Paling Sederhana (1 Provider)
```typescript
import { createAI } from '@badriana/ai-core';

export const ai = createAI({
  provider: 'openrouter',
  apiKey: process.env.AI_API_KEY,
  chatModel: 'openai/gpt-4.1-mini',
  embeddingModel: 'openai/text-embedding-3-small',
  visionModel: 'google/gemini-2.5-flash',
  chat: {
    temperature: 0.3,
    maxTokens: 1024,
  },
  timeoutMs: 60_000,
});
```

### 3.2 Mode Multi-Provider Per Fitur (`providers`)
Anda bisa memakai provider yang berbeda untuk tiap tugas — misalnya chat pakai OpenRouter, embedding pakai Gemini 768 dimensi, dan audio pakai OpenAI:

```typescript
import { createAI } from '@badriana/ai-core';

export const ai = createAI({
  // Default untuk semua fitur
  provider: 'openrouter',
  apiKey: process.env.OPENROUTER_API_KEY,
  embeddingDimensions: 768,
  embeddingBatchSize: 50,

  // Override per kemampuan (opsional)
  providers: {
    chat: {
      provider: 'openrouter',
      baseURL: 'https://openrouter.ai/api/v1',
      apiKey: process.env.OPENROUTER_API_KEY,
      model: 'openai/gpt-4.1-mini',
    },
    embedding: {
      provider: 'gemini',
      baseURL: 'https://generativelanguage.googleapis.com/v1beta/openai',
      apiKey: process.env.GEMINI_API_KEY,
      model: 'gemini-embedding-001',
    },
    audio: {
      provider: 'openai',
      baseURL: 'https://api.openai.com/v1',
      apiKey: process.env.OPENAI_API_KEY,
      model: 'tts-1',
    },
  },
  audioTranscribeModel: 'whisper-1',
});
```

### 3.3 Mode AI Lokal (Ollama)
```typescript
export const ai = createAI({
  provider: 'ollama',
  baseURL: 'http://localhost:11434/v1',
  chatModel: 'llama3.2',
  embeddingModel: 'nomic-embed-text',
});
```

---

## Bab 4: Ingesti Dokumen (`ai.document.*`)

Namespace `ai.document` mengubah file mentah (**PDF, TXT, Markdown, atau Base64 Data URI**) menjadi potongan teks/tabel/kode/gambar yang siap disimpan ke database.

### 4.1 `ai.document.create(input)` — Pipeline Ingesti Lengkap
Menjalankan 4 tahap sekaligus: **Parse ➔ (Opsional) Deskripsi Gambar Vision ➔ Chunking ➔ Embedding**.

```typescript
import { readFileSync } from 'node:fs';
import { ai } from './lib/ai';

const fileBuffer = readFileSync('./sop-perusahaan.pdf');

const result = await ai.document.create({
  source: fileBuffer,           // string | Buffer | Base64 data URI
  filename: 'sop-perusahaan.pdf',
  // mimeType: 'application/pdf', // opsional (otomatis terdeteksi dari ekstensi/magic bytes)

  // Kontrol Vision AI untuk gambar di dalam PDF:
  describeImages: false,        // set `false` (atau `vision: false`) jika hanya ingin ingesti teks tanpa biaya Vision AI
  // Jika describeImages: true (default), filter 0-token otomatis menyaring cover/logo/banner:
  // filterCoverImages: true,   // default: true
  // minImageDimension: 120,    // default: 120 px (dibaca langsung dari header PNG/JPEG)
  // maxImageAspectRatio: 4.5,  // default: 4.5
  // imageConcurrency: 3,       // proses hingga 3 gambar paralel (default: 3)

  chunk: {
    size: 800,                  // maks karakter per chunk (default: 1000)
    overlap: 120,               // overlap antar chunk (default: 150)
    preserveHeaders: true,      // sisipkan parent heading Markdown ke chunk subbab (default: true)
  },

  metadata: {
    title: 'SOP Perusahaan 2026',
    category: 'HR',
  },

  onProgress: (p) => {
    // p.stage: 'parsing' | 'processing_images' | 'chunking' | 'embedding' | 'completed'
    console.log(`[${p.stage}] ${p.percentage}% — ${p.message}`);
  },
});

console.log('Document ID:', result.document.id);
console.log('Total Chunks:', result.chunks.length);
console.log('Statistik:', result.stats);
// result.stats: { characters, words, images, chunks, pages?, parseTimeMs, chunkTimeMs, embeddingTimeMs, totalTimeMs }
```

#### Struktur Setiap Item di `result.chunks`
Setiap item bertipe `ChunkEmbedding`:
- `id`: UUID v4 unik
- `type`: `'text' | 'table' | 'code' | 'image'`
- `content`: Teks isi chunk (untuk `image`, berisi deskripsi visual hasil Vision AI)
- `embedding`: Array angka `readonly number[]` (vektor embedding siap simpan ke DB)
- `index`, `startOffset`, `endOffset`: Posisi urutan & karakter asli di dokumen
- `source`: `{ filename, mimeType, page?, section? }` (`section` berisi breadcrumb heading, mis. `"Bab 1 > Harga Resmi"`)

> **Tips Hemat Biaya:** Jika dokumen Anda berupa PDF teks/SOP yang tidak butuh analisis gambar, selalu pasang `describeImages: false` (atau `vision: false`) agar `ai.document.create()` langsung melewati tahap Vision AI.

### 4.2 `ai.document.parse(input)` — Ekstrak Teks & Gambar Saja (Tanpa Embedding)
Cocok jika Anda hanya ingin membaca teks PDF atau melihat gambar di dalamnya tanpa memanggil API embedding.

```typescript
const parsed = await ai.document.parse({
  source: fileBuffer,
  filename: 'laporan.pdf',
});

console.log(parsed.text);     // Teks hasil ekstraksi & normalisasi
console.log(parsed.images);   // Array ImageData: { id, dataUrl, mimeType, width?, height? }
console.log(parsed.metadata); // { title, source, mimeType, size, createdAt }
```

### 4.3 `ai.document.chunk(text, options?)` — Pecah Teks Secara Struktural
`ai.document.chunk()` (dan fungsi standalone `chunk()`) mengenali struktur Markdown secara otomatis:
- **Heading Breadcrumb (`preserveHeaders: true`)**: Jika subbab `## Harga` masuk ke chunk baru, parent heading `# Produk X` otomatis disisipkan ke `content` dan `chunk.source.section` diisi `"Produk X > Harga"`.
- **Tabel Markdown (`type: 'table'`)**: Jika tabel panjang harus dipecah, header tabel (`| Kolom 1 | Kolom 2 |\n|---|---|`) otomatis diduplikasi di setiap pecahan chunk tabel.
- **Blok Kode (`type: 'code'`)**: Menyimpan properti `language` (mis. `'typescript'`) dan menjaga fence ```` ``` ```` tetap utuh jika dipecah.

```typescript
const chunks = ai.document.chunk(markdownText, {
  size: 500,
  overlap: 50,
  preserveHeaders: true,
});

for (const c of chunks) {
  console.log(c.type, c.source?.section, c.content.slice(0, 60));
}
```

---

## Bab 5: Embedding & Query Pencarian (`ai.embedding.*` & `ai.query.*`)

### 5.1 `ai.embedding.create(input)`
Digunakan untuk membuat vektor angka dari 1 string atau banyak string sekaligus.

```typescript
// A. Satu teks ➔ mengembalikan { embedding, model, usage, raw }
const single = await ai.embedding.create({
  input: 'Kebijakan cuti tahunan karyawan',
});
if ('embedding' in single) {
  console.log('Panjang vektor:', single.embedding.length);
}

// B. Banyak teks ➔ otomatis dipecah per sub-batch (default 50 teks/request)
const batch = await ai.embedding.create({
  input: ['Teks 1', 'Teks 2', 'Teks 3'],
  dimensions: 768,   // opsional (override embeddingDimensions di createAI)
  batchSize: 50,     // opsional (default 50 agar aman dari limit Gemini/OpenAI)
});
if ('embeddings' in batch) {
  console.log('Total vektor:', batch.embeddings.length);
  console.log('Total token:', batch.usage?.totalTokens);
}
```

### 5.2 `ai.query.create(input)` — Mengubah Pertanyaan User Menjadi Vektor Query
Fungsi ini **menormalisasi teks pertanyaan** dan **menghasilkan vektor embedding-nya**. Pencarian di database tetap dilakukan oleh aplikasi Anda agar bebas memilih teknologi DB.

```typescript
const q = await ai.query.create({
  query: '  Berapa jatah cuti tahunan karyawan baru?  ',
  // dimensions: 768, // opsional
});

console.log(q.query);     // "Berapa jatah cuti tahunan karyawan baru?"
console.log(q.embedding); // [0.012, -0.045, ...] — pakai vektor ini untuk query DB Anda
```

#### Contoh Cosine Similarity Sederhana (Untuk Belajar / Dataset Kecil di Memory)
Jika Anda belum memasang `pgvector`, Anda bisa menghitung kemiripan 2 vektor dengan 8 baris TypeScript murni:

```typescript
function cosineSimilarity(a: readonly number[], b: readonly number[]): number {
  let dot = 0;
  let normA = 0;
  let normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i]! * b[i]!;
    normA += a[i]! * a[i]!;
    normB += b[i]! * b[i]!;
  }
  const denom = Math.sqrt(normA) * Math.sqrt(normB);
  return denom === 0 ? 0 : dot / denom;
}
```

Untuk produksi dengan PostgreSQL + `pgvector`:
```sql
SELECT id, content, title, 1 - (embedding <=> $1::vector) AS score
FROM knowledge_chunks
ORDER BY embedding <=> $1::vector
LIMIT 5;
```

---

## Bab 6: Context Builder & Chat RAG (`ai.context.*` & `ai.chat.*`)

### 6.1 `ai.context.*` — Memformat Chunk Menjadi String Konteks
Jika Anda ingin merangkai potongan chunk menjadi string secara manual (plain text, Markdown, atau XML), semua method `ai.context.*` mengembalikan **`string`**:

```typescript
const chunks = [
  { content: 'Cuti tahunan adalah 12 hari kerja.', metadata: { title: 'SOP HR', page: 3 } },
  { content: 'Pengajuan cuti minimal H-3.', metadata: { title: 'SOP HR', page: 4 } },
];

const plain = ai.context.build({ chunks });
const md = ai.context.markdown({ chunks });
const xml = ai.context.xml({ chunks });
```

### 6.2 `ai.chat.generate(input)` — Chat RAG, Multi-Turn History, & Multimodal Image
Anda tidak perlu memanggil `ai.context.build()` dulu jika memakai `ai.chat.generate()` — cukup lempar array `contexts` langsung!

```typescript
const response = await ai.chat.generate({
  question: 'Kalau karyawan baru 6 bulan, dapat cuti berapa hari?',

  // 1. Konteks hasil pencarian DB Anda (metadata.title / metadata.source otomatis ditampilkan ke LLM)
  contexts: [
    {
      content: 'Karyawan tetap berhak atas 12 hari cuti tahunan setelah masa kerja 12 bulan.',
      score: 0.86,
      metadata: {
        docId: 'doc-hr-2026',
        chunkId: 'chunk-12',
        title: 'Buku Panduan HR 2026',
        page: 5,
      },
    },
  ],

  // 2. Riwayat percakapan sebelumnya (opsional — ambil dari DB/memory Anda)
  history: [
    { role: 'user', content: 'Halo, mau tanya soal cuti.' },
    { role: 'assistant', content: 'Halo! Silakan, apa yang ingin ditanyakan terkait cuti?' },
  ],

  // 3. Gambar lampiran user untuk Vision Chat (opsional)
  // images: [{ dataUrl: 'data:image/png;base64,...' }],

  // 4. Override per-panggilan (semua opsional)
  system: 'Kamu adalah asisten HR yang ramah, singkat, dan akurat.',
  temperature: 0.2,
  maxTokens: 600,
});

console.log('Jawaban:', response.text);
console.log('Model:', response.model);
console.log('Sitasi:', response.citations); // [{ docId, chunkId, title, page, score }]
console.log('Token:', response.usage);      // { inputTokens, outputTokens, totalTokens }
console.log('Raw:', response.raw);          // Response JSON asli dari provider
```

### 6.3 `ai.chat.stream(input)` — Streaming Jawaban (Efek Mengetik / SSE)
`ai.chat.stream()` menerima input yang **sama persis** dengan `ai.chat.generate()` dan menghasilkan `AsyncIterable<string>` (tiap iterasi adalah potongan teks `string`):

```typescript
const stream = ai.chat.stream({
  question: 'Ringkas aturan cuti perusahaan dalam 3 poin.',
  contexts: retrievedChunks,
  history: previousMessages,
});

for await (const delta of stream) {
  process.stdout.write(delta); // delta bertipe string
}
```

### 6.4 `ai.chat.prompt(input)` — Inspeksi Prompt Tanpa Memanggil API
Berguna untuk debugging atau menghitung estimasi token sebelum mengirim request ke LLM:

```typescript
const built = ai.chat.prompt({
  question: 'Berapa jatah cuti?',
  contexts: retrievedChunks,
  history: previousMessages,
});

console.log(built.messages); // Array lengkap: [system, ...history, user]
console.log('Estimasi token user prompt:', ai.utils.countTokens(built.user));
```

---

## Bab 7: Vision / OCR (`ai.image.*`) & Audio (`ai.audio.*`)

### 7.1 Vision & OCR (`ai.image.*`)
Input gambar dapat berupa `Buffer`, Base64 Data URI (`data:image/png;base64,...`), `{ dataUrl, mimeType? }`, atau `{ source, filename? }`.

```typescript
import { readFileSync } from 'node:fs';

const imgBuffer = readFileSync('./struk-belanja.png');

// 1. OCR — ekstrak semua teks pada gambar
const ocr = await ai.image.ocr(imgBuffer);
console.log(ocr.text);

// 2. Describe — deskripsi detail untuk pengetahuan RAG
const desc = await ai.image.describe(imgBuffer);
console.log(desc.text);

// 3. Caption — 1 kalimat singkat
const cap = await ai.image.caption(imgBuffer);
console.log(cap.text);
```

### 7.2 Audio Speech-to-Text & Text-to-Speech (`ai.audio.*`)
```typescript
import { readFileSync, writeFileSync } from 'node:fs';

// 1. Transcribe (STT) — default model: 'whisper-1'
const audioFile = readFileSync('./rekaman.mp3');
const transcript = await ai.audio.transcribe({
  file: { source: audioFile, filename: 'rekaman.mp3' },
  language: 'id',
});
console.log('Teks hasil transkrip:', transcript.text);

// 2. Speak (TTS) — default model: 'tts-1'
const speech = await ai.audio.speak({
  text: 'Halo! Pesanan Anda sedang diproses.',
  voice: 'alloy',
});
writeFileSync('./balasan.mp3', speech.audio); // Buffer audio/mpeg
```

---

## Bab 8: Utilitas & Penanganan Error (`ai.utils.*` & `AIError`)

### 8.1 Utilitas Teks & Biaya (`ai.utils.*`)
```typescript
// 1. Estimasi jumlah token (tanpa dependency eksternal)
const tokens = ai.utils.countTokens('Halo dunia, ini tes estimasi token.');

// 2. Bersihkan Markdown ke plain text
const rawMd = '### Panduan\n1. Pilih **paket**\n- Hubungi [CS](https://example.com)';

// Default: semua simbol Markdown + list dihapus (plain text murni)
const plain = ai.utils.cleanMarkdown(rawMd);

// preserveLists: true — cocok untuk WhatsApp / Telegram / chat UI agar poin 1. 2. & - tetap rapi
const chatText = ai.utils.cleanMarkdown(rawMd, { preserveLists: true });
// Output:
// Panduan
// 1. Pilih paket
// - Hubungi CS

// 3. Estimasi biaya dalam USD
const usd = ai.utils.cost({
  inputTokens: 1200,
  outputTokens: 350,
  model: 'gpt-4o-mini',
});
```

### 8.2 Penanganan Error Terstruktur (`AIError`, Timeout, & `AbortSignal`)
Semua error dari `@badriana/ai-core` mewarisi `RagError` (`Error`), sehingga mudah dibedakan dengan `instanceof`:

| Error Class | Kapan Terjadi |
| :--- | :--- |
| `AIError` | Request ke provider gagal (HTTP non-2xx, timeout `408`, atau respons kosong). Memiliki `error.status` dan `error.retryable` (`true` untuk `429` & `5xx`). |
| `AIConfigError` | Konfigurasi client tidak valid (mis. `baseURL` kosong). |
| `EmptyDocumentError` | Dokumen atau query kosong / hanya berisi spasi. |
| `UnsupportedFileTypeError` | Ekstensi atau MIME type file belum didukung parser. |
| `InvalidBase64Error` | String Base64 Data URI rusak / tidak valid. |
| `EmbeddingProviderError` | Fungsi `embedder` custom gagal (saat memakai fungsi legacy). |
| `EmbeddingVectorCountMismatchError` | Jumlah vektor yang dikembalikan tidak sama dengan jumlah chunk. |
| `EmbeddingVectorInvalidError` | Vektor kosong atau berisi `NaN`/`Infinity`. |

Contoh menangani error & membuat retry/cancel sendiri di aplikasi Anda:
```typescript
import { AIError, EmptyDocumentError } from '@badriana/ai-core';

const controller = new AbortController();

try {
  const answer = await ai.chat.generate({
    question: 'Jelaskan garansi produk ini.',
    contexts,
    signal: controller.signal, // bisa dibatalkan kapan saja via controller.abort()
  });
  console.log(answer.text);
} catch (err) {
  if (err instanceof EmptyDocumentError) {
    console.error('Input tidak boleh kosong.');
  } else if (err instanceof AIError) {
    console.error(`Provider error (HTTP ${err.status ?? 'unknown'}): ${err.message}`);
    if (err.retryable) {
      // HTTP 429 (Rate Limit) atau 5xx — aman untuk di-retry dengan jeda / model cadangan Anda
      console.log('Error sementara, silakan coba ulang beberapa detik lagi.');
    }
  } else {
    throw err;
  }
}
```

---

## Bab 9: Proyek Mini End-to-End (1 File Langsung Jalan)

Salin kode di bawah ini ke `demo.ts` untuk mencoba seluruh alur RAG dari awal sampai akhir tanpa perlu menyiapkan database terlebih dahulu:

```typescript
import { createAI } from '@badriana/ai-core';

const ai = createAI({
  provider: 'openrouter',
  apiKey: process.env.AI_API_KEY,
  chatModel: 'openai/gpt-4.1-mini',
  embeddingModel: 'openai/text-embedding-3-small',
});

function cosineSimilarity(a: readonly number[], b: readonly number[]): number {
  let dot = 0, normA = 0, normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i]! * b[i]!;
    normA += a[i]! * a[i]!;
    normB += b[i]! * b[i]!;
  }
  const denom = Math.sqrt(normA) * Math.sqrt(normB);
  return denom === 0 ? 0 : dot / denom;
}

async function main() {
  // 1. Dokumen sumber (bisa juga Buffer dari file PDF)
  const docMarkdown = `
# Produk Kopi Nusantara
## Varian Rasa
Kami memiliki varian Gayo, Toraja, dan Kintamani dalam kemasan 250g dan 1kg.

## Harga & Pengiriman
| Varian | Kemasan 250g | Kemasan 1kg |
| --- | --- | --- |
| Gayo | Rp 75.000 | Rp 260.000 |
| Toraja | Rp 80.000 | Rp 280.000 |

Pengiriman dilakukan setiap hari Senin–Sabtu menggunakan kurir reguler dan instan.
  `;

  // 2. INGEST: Parse + Chunk (header & tabel otomatis terjaga) + Embedding
  const ingested = await ai.document.create({
    source: docMarkdown,
    filename: 'katalog-kopi.md',
    describeImages: false,
    chunk: { size: 300, overlap: 40 },
    metadata: { title: 'Katalog Kopi Nusantara 2026' },
  });

  console.log(`Berhasil membuat ${ingested.chunks.length} chunk.`);

  // 3. SIMPAN: Di aplikasi nyata simpan ke DB; di demo ini cukup array memory
  const vectorStore = ingested.chunks;

  // 4. CARI: Ubah pertanyaan jadi vektor lalu cari top-3 chunk paling mirip
  const question = 'Berapa harga Kopi Toraja ukuran 1kg?';
  const q = await ai.query.create({ query: question });

  const topChunks = vectorStore
    .map((c) => ({ chunk: c, score: cosineSimilarity(q.embedding, c.embedding) }))
    .sort((a, b) => b.score - a.score)
    .slice(0, 3);

  // 5. JAWAB: Kirim ke LLM dengan konteks & sitasi
  const reply = await ai.chat.generate({
    question,
    contexts: topChunks.map(({ chunk, score }) => ({
      content: chunk.content,
      score,
      metadata: {
        chunkId: chunk.id,
        title: ingested.metadata.title,
        source: chunk.source?.filename,
      },
    })),
  });

  console.log('\nJawaban AI:\n', ai.utils.cleanMarkdown(reply.text, { preserveLists: true }));
  console.log('\nSitasi:', reply.citations);
  console.log('Token:', reply.usage);
}

main().catch(console.error);
```

Jalankan dengan:
```bash
AI_API_KEY=sk-or-v1-... npx tsx demo.ts
```

---

## Bab 10: Testing Tanpa API Key, Produksi, & Catatan Legacy API

### 10.1 Menulis Unit Test Tanpa Memanggil API Asli (Custom `transport`)
Anda bisa memalsukan respons HTTP provider lewat opsi `transport` di `createAI()` sehingga unit test berjalan dalam milidetik dan gratis (0 token):

```typescript
import { createAI } from '@badriana/ai-core';

const mockAi = createAI({
  apiKey: 'dummy-key',
  transport: async (req) => {
    if (req.url.endsWith('/embeddings')) {
      const body = req.body as { input: string[] };
      return { data: body.input.map(() => ({ embedding: [0.1, 0.2, 0.3] })) };
    }
    return {
      model: 'mock-model',
      choices: [{ message: { content: 'Jawaban mock untuk unit test.' }, finish_reason: 'stop' }],
      usage: { prompt_tokens: 10, completion_tokens: 5, total_tokens: 15 },
    };
  },
});
```

### 10.2 Daftar Contoh Integrasi Backend & Frontend
- **Express.js**: [express.example.md](./express.example.md)
- **NestJS**: [nestjs.example.md](./nestjs.example.md)
- **Next.js App Router**: [nextjs.example.md](./nextjs.example.md)
- **Fastify**: [fastify.example.md](./fastify.example.md)
- **Koa.js**: [koa.example.md](./koa.example.md)
- **React Frontend**: [react.example.md](./react.example.md)

### 10.3 Catatan Fungsi Standalone / Legacy
Untuk proyek baru, **selalu gunakan client `createAI()` (`ai.*`)**. Fungsi standalone lama tetap diekspor untuk backward compatibility:

| Fungsi Standalone / Legacy | Pengganti yang Direkomendasikan (`createAI()`) |
| :--- | :--- |
| `createDocument({ source, embedder, ... })` | `ai.document.create({ source, describeImages?, ... })` |
| `createQuery({ query, embedder })` | `ai.query.create({ query })` |
| `parse(source, { filename, mimeType })` | `ai.document.parse({ source, filename, mimeType })` |
| `chunk(text, options)` | `ai.document.chunk(text, options)` |
