# Go WebP — Free Browser-Side JPG to WebP Batch Converter

**Live App:** [https://gowebp.pages.dev/](https://gowebp.pages.dev/)

**Go WebP** is a privacy-first, zero-upload JPG to WebP image converter that runs 100% locally inside your browser. It produces **25–34% smaller payloads** than equivalent JPEGs at matching visual fidelity—improving Core Web Vitals and Largest Contentful Paint (LCP) without sending photos to any remote server.

## Key Features

- **100% Browser-Side Zero-Upload Privacy:** All decoding and WebP encoding happen locally in your browser—no accounts, watermarks, or remote image queues.
- **25–34% Smaller Payloads:** Supports lossy compression (`quality` 1–100) and pixel-exact **lossless `VP8L`** encoding.
- **Safari / WebKit WebAssembly Support:** Automatically probes native `canvas.toBlob('image/webp')` support and lazily loads a self-hosted `libwebp` WebAssembly encoder (`SIMD` build with portable WASM fallback) for Safari/WebKit and lossless `VP8L` output.
- **Batch Conversion & ZIP Export:** Convert up to **20 images** at once and download individual `.webp` files or one combined `.zip` archive.
- **EXIF Auto-Orientation & Resizing:** Automatically rotates portrait photos via EXIF orientation tags before stripping metadata, plus width, height, percentage, or bounding-box resizing.
- **Multilingual & RTL Ready:** Full interface support for **English (`en`)**, **French (`fr`)**, and **Arabic (`ar`, `dir="rtl"`)**.

## Links

- **Try Go WebP Live:** [https://gowebp.pages.dev/](https://gowebp.pages.dev/)
- **About & Architecture:** [https://gowebp.pages.dev/about](https://gowebp.pages.dev/about)
- **Privacy Policy:** [https://gowebp.pages.dev/privacy-policy](https://gowebp.pages.dev/privacy-policy)
- **Contact & Support:** [https://gowebp.pages.dev/contact](https://gowebp.pages.dev/contact)

Operated by **HalhalimohamedCO LLC**.
