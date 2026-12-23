### Local-First Offline PWAs & Open-Source Tools

I build zero-server, offline-first web applications (Astro 5, IndexedDB, WebCrypto ECDSA P-256, ONNX Runtime WebGPU/WASM) and small MIT-licensed CLI utilities that run entirely in your browser or terminal with no forced cloud accounts.

#### Live Offline-First PWAs
- **[PayOnceKit](https://kit.xiaomidi.fun/)** — Astro 5 + Cloudflare Pages + WebCrypto ECDSA P-256 offline license & Creem webhook boilerplate powering the apps below (includes live interactive WebCrypto verification sandbox).
- **[PaperAloud](https://paperaloud.xiaomidi.fun/)** — Offline two-column academic PDF neural TTS reader powered by local Kokoro-82M WebGPU/WASM with auditable citation skipping.
- **[OnceBins](https://oncebins.xiaomidi.fun/)** — Offline camera QR storage bin inventory scanner and millimeter-calibrated Avery 5160 / 4×6 thermal label PDF generator.
- **[OnceBill](https://oncebill.xiaomidi.fun/)** — Offline contractor invoice and estimate PDF generator with BigInt exact integer-cent math and 50% deposit tracking.

#### Open-Source Companion Repositories (MIT)
| Repository | What it does |
| --- | --- |
| [`astro-offline-license-starter`](https://github.com/LiuZhiXiong/astro-offline-license-starter) | MIT Astro 5 + IndexedDB PWA starter with zero-dependency WebCrypto ECDSA P-256 offline license verification |
| [`academic-pdf-citation-stripper`](https://github.com/LiuZhiXiong/academic-pdf-citation-stripper) | Zero-dependency Node.js CLI & ESM library stripping headers, citations, DOIs, and References from academic paper text for TTS pipelines |
| [`avery-5160-qr-bin-labels`](https://github.com/LiuZhiXiong/avery-5160-qr-bin-labels) | Millimeter-calibrated Node.js CLI & library for Avery 5160 (30-up) and 4×6 thermal QR bin label PDFs from CSV |
| [`free-contractor-invoice-templates`](https://github.com/LiuZhiXiong/free-contractor-invoice-templates) | Zero-dependency print-ready HTML/CSS trade invoice templates & BigInt cents CLI |

#### Engineering Notes
- [Dev.to (@deluxi_yabu)](https://dev.to/deluxi_yabu) · [Hashnode (localfirst-tools)](https://localfirst-tools.hashnode.dev) · [Peerlist](https://peerlist.io/yabudeluxi) · [Storefront](https://creem.io/stores/oncebill)
