# MD-Converter

A document-to-Markdown converter: PPTX, PDF, DOCX and more, converted entirely in the browser in a single HTML file.

**[Open the live app](https://alfadlyy.github.io/MD-Converter/)**

<img width="1920" height="911" alt="MD-Converter interface" src="https://github.com/user-attachments/assets/e13e8231-a8b5-4580-8187-66e61f779af7" />

## Features

- **PDF conversion**: table structure recovery and reading-order detection via pdf-inspector WASM
- **Office conversion**: DOCX, PPTX, XLSX, ODT, RTF, EPUB and CSV via anydoc WASM
- **Drag-and-drop upload**: drop multiple files at once, or click to select
- **Markdown preview**: GitHub-style rendering with syntax highlighting
- **Output options**: copy raw Markdown, download `.md`, or download a standalone `.html` with embedded CSS
- **Progress and error handling**: per-file status, progress bar and clear error messages
- **Responsive layout**: works on desktop and mobile
- **Privacy**: files never leave your device — all conversion runs locally in WebAssembly

## Getting started

Use the [live app](https://alfadlyy.github.io/MD-Converter/), or download `index.html` and open it in a browser. There is nothing to install or build.

On first load the app fetches the WASM modules and preview libraries from CDN. After that, file processing is entirely local.

## Your data

Everything runs in your browser. No file content is uploaded, and nothing is stored on a server. The only network requests are the initial CDN fetch of the WASM modules and JavaScript libraries.

Scanned or image-only PDFs are not supported in this build (no OCR). Converted text may lose complex layout details, so check important documents against the original.

## Built with

Plain HTML, CSS and JavaScript, with no frameworks or build step. PDF and Office extraction run locally in the browser via WebAssembly:

- [anydoc](https://www.npmjs.com/package/@firecrawl/anydoc-wasm) — Office and text-based document conversion
- [pdf-inspector](https://www.npmjs.com/package/@firecrawl/pdf-inspector-wasm) — PDF table and reading-order extraction
- [marked](https://marked.js.org/) — Markdown rendering
- [highlight.js](https://highlightjs.org/) — syntax highlighting

All libraries are loaded from CDN.

## Licence

[MIT](LICENSE)
