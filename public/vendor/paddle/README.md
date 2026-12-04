# Self-hosted PaddleOCR (used by Offspec-Generator.html)

Everything the screenshot OCR needs is served from our own site, so nothing loads from esm.sh, jsDelivr or GitHub.

- `ppu-paddle-ocr-web.mjs` — ppu-paddle-ocr 6.0.0 (web) + onnxruntime-web 1.26.0 (wasm build), bundled with esbuild:
  `esbuild entry.js --bundle --format=esm --minify --alias:onnxruntime-web=onnxruntime-web/wasm`
  where entry.js is `export * from 'ppu-paddle-ocr/web'; import * as ort from 'onnxruntime-web'; export { ort };`
- `ort/` — the matching ONNX runtime files from onnxruntime-web 1.26.0 `dist/`.
- `models/` — PP-OCRv5 mobile English models + dictionary from PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models.

The page falls back to the old CDN/GitHub setup only if these fail to load (e.g. opened as a local file).
