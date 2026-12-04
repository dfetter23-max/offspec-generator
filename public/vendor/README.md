# Self-hosted libraries

Served from ec-receiving.web.app so tools don't depend on outside sites (cdnjs, jsDelivr, esm.sh, GitHub).
Each file is the unmodified official npm release.

| Folder | Library | Version | Used by |
|---|---|---|---|
| `pdfjs/` | pdf.js (`pdfjs-dist` build/pdf.min.js + pdf.worker.min.js) | 3.11.174 | Processing-Sheets-Scanner, Emergency-Zebra-Converter |
| `jszip/` | JSZip (dist/jszip.min.js) | 3.10.1 | Processing-Sheets-Scanner |
| `pdf-lib/` | pdf-lib (dist/pdf-lib.min.js) | 1.17.1 | PDF-Joiner |
| `paddle/` | PaddleOCR stack — see `paddle/README.md` | 6.0.0 | Offspec-Generator |

Pages load these first and fall back to the old CDN address only if the local copy fails.
Not used by the bookmarklets (LSR Grabber, Sample Extractor): those run inside other sites and keep loading pdf.js from cdnjs.
