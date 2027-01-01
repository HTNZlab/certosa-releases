# Build Certosa 0.5.1 for Windows and Web/PWA

Download [Certosa-0.5.1-sorgenti.zip](https://github.com/HTNZlab/certosa-releases/releases/download/v0.5.1/Certosa-0.5.1-sorgenti.zip) and check it against [SHA256SUMS.txt](https://github.com/HTNZlab/certosa-releases/releases/download/v0.5.1/SHA256SUMS.txt). Extract the archive to a writable folder. The top-level `README.md` and `LEGGIMI.md` in the archive contain the English and Italian instructions. `SOURCE-MANIFEST.json` lists the source files and their SHA-256 hashes.

## Web/PWA

Use Python 3.10 or later. Run this command from the extracted source directory.

```sh
python build.py --runtime-only --offline --pacchetti
```

Serve `dist/pwa/` over HTTPS or localhost.

## Windows x64

Install Python 3.10 or later, Node.js with npm, Rust, Visual Studio C++ Build Tools, the Windows SDK and WebView2. Start in the extracted source directory.

```powershell
python build.py --native-lite --offline --pacchetti
cd packaging/tauri
npm ci
npm run build
```

Keep the npm and Cargo lockfiles. The optional neural voice model is downloaded separately. The Windows packages distributed with this release are unsigned.
