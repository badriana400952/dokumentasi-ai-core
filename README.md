# Dokumentasi Publik Resmi `@badriana/ai-core` (v1.1.1)

[![npm version](https://img.shields.io/npm/v/@badriana/ai-core.svg?style=flat-square&color=blue)](https://www.npmjs.com/package/@badriana/ai-core)
[![license](https://img.shields.io/npm/l/@badriana/ai-core.svg?style=flat-square)](./LICENSE)
[![typescript](https://img.shields.io/badge/TypeScript-Strict-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![vitest](https://img.shields.io/badge/Unit%20Tests-78%2F78%20Passed-brightgreen?style=flat-square&logo=vitest)](./TUTORIAL.md)

Selamat datang di repository dokumentasi resmi **`@badriana/ai-core`** — AI Engineering & RAG Toolkit bergaya Prisma Client (`createAI()`) untuk Node.js & TypeScript yang **tidak mengikat database, ORM, framework, maupun vendor AI**.

- **NPM Package:** [npmjs.com/package/@badriana/ai-core](https://www.npmjs.com/package/@badriana/ai-core)
- **Source Code:** [github.com/badriana400952/ai-core](https://github.com/badriana400952/ai-core)

---

## Jalur Belajar Terurut (Untuk Developer Pemula ~6 Bulan)

Ikuti urutan baca di bawah ini agar Anda paham dari konsep dasar sampai siap integrasi ke proyek backend/frontend:

| Urutan | Dokumen | Apa yang Anda Pelajari |
| :---: | :--- | :--- |
| **1** | **[TUTORIAL.md](./TUTORIAL.md)** | Panduan lengkap 10 Bab berurutan: konsep 4 langkah RAG, instalasi, `.env`, konfigurasi `createAI()`, seluruh 8 namespace `ai.*`, error handling (`AIError`), hingga **proyek mini 1 file langsung jalan**. |
| **2** | **[BISNIS.md](./BISNIS.md)** | Alur teknis 6 tahap pipeline RAG end-to-end: pemisahan tugas `@badriana/ai-core` vs database aplikasi Anda. |
| **3** | **[ARSITEKTUR.md](./ARSITEKTUR.md)** | Struktur internal modul `src/`, skema `Chunk` (`text`, `table`, `code`, `image`), filter gambar 0-token, dan variabel konfigurasi. |
| **4** | **[CHANGELOG.md](./CHANGELOG.md)** | Catatan rilis resmi dari `0.1.0` hingga **`1.1.1`**. |

---

## Instalasi & Quick Start (1 Menit)

Pastikan **Node.js >= 18** terpasang:

```bash
npm install @badriana/ai-core
```

```typescript
import { createAI } from '@badriana/ai-core';

const ai = createAI({
  provider: 'openrouter', // 'openrouter' | 'openai' | 'gemini' | 'ollama' | 'custom'
  apiKey: process.env.AI_API_KEY,
  chatModel: 'openai/gpt-4.1-mini',
  embeddingModel: 'openai/text-embedding-3-small',
});

// 1. Ingesti dokumen (PDF / TXT / Markdown)
const doc = await ai.document.create({
  source: '# Harga Paket\nPaket Pro Rp 150.000/bulan.',
  filename: 'harga.md',
  describeImages: false,
});

// 2. Ubah pertanyaan user menjadi vektor query (untuk dicari di DB Anda)
const q = await ai.query.create({ query: 'Berapa harga paket Pro?' });

// 3. Jawab dengan konteks RAG & history percakapan
const reply = await ai.chat.generate({
  question: 'Berapa harga paket Pro?',
  contexts: doc.chunks.map((c) => ({
    content: c.content,
    metadata: { chunkId: c.id, title: 'Daftar Harga' },
  })),
});

console.log(reply.text);
console.log(reply.citations);
```

---

## Peta Lengkap 8 Namespace `ai.*`

| Namespace | Method Utama | Kegunaan |
| :--- | :--- | :--- |
| **`ai.document`** | `create()`, `parse()`, `chunk()` | Ingesti PDF/TXT/MD, filter & vision gambar opsional (`describeImages`), chunking heading/tabel/kode |
| **`ai.embedding`** | `create()` | Vektor embedding tunggal/batch otomatis (`batchSize: 50`) + `dimensions` |
| **`ai.query`** | `create()` | Normalisasi pertanyaan & vektorisasi query untuk pencarian di DB Anda |
| **`ai.context`** | `build()`, `markdown()`, `xml()` | Format chunk menjadi string konteks plain text, Markdown, atau XML |
| **`ai.chat`** | `generate()`, `stream()`, `prompt()` | Chat RAG multi-turn (`history`), multimodal `images`, sitasi, streaming SSE |
| **`ai.image`** | `ocr()`, `describe()`, `caption()` | Ekstraksi teks (OCR), deskripsi detail, & caption gambar via Vision model |
| **`ai.audio`** | `transcribe()`, `speak()` | Speech-to-Text (default `whisper-1`) & Text-to-Speech MP3 (default `tts-1`) |
| **`ai.utils`** | `countTokens()`, `cleanMarkdown()`, `cost()` | Estimasi token, pembersih Markdown (`{ preserveLists: true }`), & estimasi biaya USD |

---

## Contoh Integrasi Framework (Siap Pakai)

Semua contoh sudah disinkronkan ke API `v1.1.x` (`ai.document.create()`, `ai.query.create()`, `ai.chat.generate()`, `ai.chat.stream()`):

- **Express.js**: [express.example.md](./express.example.md)
- **NestJS**: [nestjs.example.md](./nestjs.example.md)
- **Next.js App Router**: [nextjs.example.md](./nextjs.example.md)
- **Fastify**: [fastify.example.md](./fastify.example.md)
- **Koa.js**: [koa.example.md](./koa.example.md)
- **React Frontend**: [react.example.md](./react.example.md)

---

## Lisensi

MIT © [badriana](https://github.com/badriana400952)
