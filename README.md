# Markdown Converter

Convert PPTX, PDF, DOCX and more to Markdown — entirely in your browser.
Files never leave your device.

## How it works

- **PDF**: pdf-inspector WASM — table structure + reading order recovery
- **Office / other formats**: anydoc WASM — DOCX, PPTX, XLSX, ODT, RTF, EPUB, CSV
- **Preview**: marked.js + highlight.js

## Usage

Open the GitHub Pages URL, drag files in, click Convert.

Or run locally: open `index.html` in a browser (needs internet on first load for CDN modules).

## Privacy

All conversion happens locally via WebAssembly. No file content is uploaded.
The only network requests are the initial CDN fetch of the WASM/lib modules.

## Limitations

- Scanned / image-only PDFs are not supported (no OCR in this build).
- First load requires internet to fetch WASM modules from CDN.
