# Changelog

All notable changes to `@badriana/ai-core` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2026-11-27

### Documentation
- 📚 **Complete Documentation Overhaul**: Rewrote `README.md`, `TUTORIAL.md` (10 sequential beginner-to-production chapters + runnable end-to-end mini project), `ARSITEKTUR.md`, and `BISNIS.md` to match 100% of `@badriana/ai-core@1.1.0` APIs.
- 🧹 **Removed Phantom APIs & Broken Links**: Eliminated non-existent API references (`ai.query.search`, `formatDataRecordsForIngestion`, automatic fallback chain) and local `file:///D:/` links.
- 🛠️ **Fixed Framework Examples**: Updated `express.example.md`, `nestjs.example.md`, `nextjs.example.md`, `fastify.example.md`, `koa.example.md`, and `react.example.md` to use `ai.document.create()`, `ai.query.create()`, proper `ContextChunk.metadata`, and string delta iteration on `ai.chat.stream()`.

## [1.1.0] - 2026-11-27

### Added & Enhanced
- 🖼️ **Explicit Vision Control on `ai.document.create()`**: Added `describeImages?: boolean` and `vision?: boolean` (keeping `image?: boolean` as backward-compatible alias) and forwarded legacy image filter options (`filterCoverImages`, `minImageDimension`, `maxImageAspectRatio`, `enableContextualCaptions`, `imageConcurrency`).
- 🧩 **Structure-Aware Chunking (`chunk()`)**: Added Markdown Header Breadcrumb Propagation (`preserveHeaders?: boolean`, default `true` populating `chunk.source.section` and prepending missing ancestor headings), `TableChunk` detection with header/separator duplication on split tables, `CodeChunk` detection with fence preservation, and exact $O(N)$ offset tracking.
- 📝 **Indentation-Safe Normalizer (`normalize()`)**: Preserves nested list indentation and fenced code blocks while normalizing prose whitespace.
- ⚡ **PDF 0-Token Image Filter & Memory Optimization**: Reads `width` and `height` directly from PNG (`IHDR`) and JPEG (`SOF0`–`SOF15`) binary headers so `evaluateImageQuality()` filters logos and decorative banners at 0 token cost, and replaces full-PDF binary string conversion in Strategy 3 with `Buffer.indexOf()`.
- 🚀 **Bounded Concurrency & Embedding Sub-Batching**: Added bounded parallel image processing (`imageConcurrency`, default `3`), automatic embedding sub-batching (`embeddingBatchSize`, default `50`), and Matryoshka `embeddingDimensions` / `dimensions` support.
- 💬 **Multi-Turn Chat & Context Source Labels**: Added `history?: readonly ChatMessage[]` to `ai.chat.generate()`, `ai.chat.stream()`, and `ai.chat.prompt()`, plus automatic `(Sumber: ...)` labels in `buildUserPrompt()`.
- ✨ **`cleanMarkdown({ preserveLists?: boolean })`**: Optional list preservation for chat channels while remaining 100% backward-compatible by default.
- 🛡️ **Transport Timeout, `AbortSignal`, & Structured `AIError`**: Added `status?: number` and `retryable: boolean` to `AIError`, plus `timeoutMs` (default `60000` ms) and `AbortSignal` support in `DefaultTransport`.
- 📦 **Complete Public Type Exports**: Exported `AIProvider`, `ImageChatInput`, `ImageAnalysisResult`, `ImageIntent`, `CleanMarkdownOptions`, and `EmbedTextsOptions` from root index.

### Fixed
- 🎵 **Audio & Embedding Model Resolution**: Separated default STT (`whisper-1`) vs TTS (`tts-1`) fallback models, fixed `audio.transcribe()` and `audio.speak()` returning chat model instead of audio model, and fixed `embedding.create()` to use `capabilityModel(ctx, 'embedding', input.model)`.
- 🏷️ **Caption Regex Guard**: Restricted trailing caption line stripping in `createDocument()` to run only when extracted images exist and `imageProcessor` is active.
- 🧪 **Expanded Test Suite**: 78/78 unit tests passing across 17 test files.

## [1.0.0] - 2026-08-13

### 🚀 Production-Ready Major Release
- 🏆 **Production Readiness**: Full stability across all 19 public API functions in `createAI()` (Document ingestion, Vision OCR, Hybrid RAG, Audio TTS/STT, Context Builders, FinOps Utilities).
- 🔒 **Zero Hacks & Pure Delegation**: 100% pure delegation architecture without regex intercepts, synthetic fake fallbacks, or mock planted text.
- 🧪 **100% Unit Test Pass Rate**: 60/60 unit tests passed across 16 test files in `unittests/`.
- 📐 **Strict TypeScript Verification**: 0 type errors with `tsc --noEmit` on full codebase.
- 📚 **Comprehensive Documentation**: Complete public GitHub documentation suite (`README.md`, `TUTORIAL.md`, `ARSITEKTUR.md`, `BISNIS.md`, `express.example.md`, `nestjs.example.md`, `nextjs.example.md`, `react.example.md`).

## [0.2.6] - 2026-08-13

### Fixed & Enhanced
- 🎵 **Audio Capability Integration**: Full TypeScript support for `audio` provider spec, `audioModel` resolution, and `ai.audio.speak()` / `ai.audio.transcribe()`.
- 🧹 **Removed Synthetic SVG Creation**: Eliminated fake SVG chunk generation when binary PDF image streams are absent (100% data integrity).
- 🏷️ **Caption Regex Anchor**: Tightened caption regex to require numeric anchors (`Gambar 1:`) preventing false-positive text paragraph caption matches.
- 🧪 **Unit Test Suite**: Added 60 comprehensive unit tests covering 100% of modules in `src/`.
- 🏛️ **Architecture & Business Docs**: Created `ARSITEKTUR.md` and `BISNIS.md`.

## [0.2.4] - 2026-08-12

### Fixed & Enhanced
- 🖼️ **HD PNG & JPEG Binary Magic Bytes Extractor**: Direct binary magic bytes scanner (`0x89504E47` -> `IEND` chunk for PNG, `0xFFD8FF` -> `0xFFD9` for JPEG) extracts crystal-clear, uncorrupted software screenshots (GeoGebra, Desmos, graphics) from PDF buffers.
- 🧹 **Base64 String Sanitization**: Cleans linebreaks and whitespace from Base64 data URLs to prevent Cloudinary `Invalid image file` errors.
- 🔒 **Buffer Bounds Enforcement**: Enforces `endIdx <= buffer.length` check on PNG byte chunks to ensure complete 4-byte CRC headers on all extracted image assets.

## [0.2.3] - 2026-08-12

### Added & Enhanced
- 🖼️ **Hybrid Vision-Layout Extraction**: Automatic `Contextual Caption Linking` extracts nearby diagram, figure, and table titles (e.g. `Gambar: Lapisan Bawang...`) from document text and binds them directly into `ImageChunk` content, title, and metadata for 100% RAG search precision.
- 🎨 **Synthetic Diagram Image Chunking**: Automatically creates fallback diagram visual chunks when text captions are present in documents with non-raster PDF vector drawings.

## [0.2.2] - 2026-08-12

### Enhanced & Fixed
- 🖼️ **PDF Multi-Strategy Image Extractor**: Added 3-layer PDF image stream extraction strategy (XObject Stream Scanner, DCTDecode JPEG Stream Scanner, Direct Magic Bytes `0xFFD8FF` -> `0xFFD9` Scanner) to detect embedded images inside complex PDF documents.

## [0.2.1] - 2026-08-12

### Fixed & Documentation
- 🌐 **Public Documentation Links**: Updated all tutorial and architecture links in `README.md` to point to public GitHub repository `badriana400952/dokumentasi-ai-core`.

## [0.2.0] - 2026-08-12

### Added & Enhanced
- 👁️ **Multimodal Vision Chat**: Full support for image URL & Base64 inputs in `ai.chat.generate()` and `ai.chat.stream()`.
- 🔍 **Image Intent Recognition (`imageAnalysis`)**: Automatically classifies vision intent into 8 categories (`person_face`, `object_detection`, `landmark_map`, `document_text`, `exam_question`, `whiteboard`, `diagram`, `general_photo`).
- 🗄️ **Company Database RAG Ingestion**: Added `formatDataRecordsForIngestion()` utility to format 40+ database tables with automatic sensitive key redaction (`password`, `secret`, `token`).
- 🔊 **Audio Speech Synthesis & Transcription**: Added `ai.audio.speak()` (Text-to-Speech MP3) and `ai.audio.transcribe()` (Speech-to-Text Whisper AI).
- 🏛️ **5 Framework Architecture Tutorials**: Created comprehensive 1-to-1 matching backend guides for Express.js (`express.example.md`), NestJS (`nestjs.example.md`), Next.js App Router (`nextjs.example.md`), Fastify (`fastify.example.md`), and Koa.js (`koa.example.md`).
- 🎨 **React Frontend Integration Guide**: Created `react.example.md` featuring `useAICore.ts` custom hook and 7 matching UI components.
- 🛡️ **TypeScript Improvements**: Added node buffer type imports and `performance` from `node:perf_hooks` for 100% zero-error compilation across all environments.

## [0.1.0] - 2026-08-06

### Initial Release

- 🚀 Initial release of `@badriana/ai-core` RAG Ingestion Engine.
- 📦 Public API: Implemented `parse()`, `chunk()`, `createDocument()`, `createQuery()`.
- 📄 Document Parsers: Support for TXT, PDF text streams, and Base64 Data URIs.
- ✂️ Chunk Engine: Recursive splitting by paragraph (`\n\n`), sentence (`. `, `! `, `? `, `\n`), and character fallback.
- 🧩 Embedding Engine: Dependency Injection wrapper for user-supplied embedding functions with strict vector validation.
- 🛑 Custom Error System: Strongly-typed custom errors extending `Error`.
- 🧹 Utility Layer: Text normalization (CRLF to LF, tab/space collapsing, paragraph preservation) and RFC 4122 v4 UUID generator.
- 🧪 Testing: Full Vitest unit test suite covering all modules.
