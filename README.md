# Certosa — free and open source

**English** · [Italiano](README.it.md)

Certosa is a personal digital library for writing, reading and collecting ideas
in notebooks. Illustrated rooms give it the feel of a physical library, while
notebooks and passwords stay on your device.

Certosa is **free** and its code is **MIT licensed**. No account, email,
activation code, paid licence or trial expiry is required.

[Open Certosa](https://certosa.htnzlab.it/) ·
[Product page and downloads](https://htnzlab.it/prodotto/certosa)

## [Certosa 0.5.1](https://github.com/HTNZlab/certosa-releases/releases/tag/v0.5.1) — Windows and Web/PWA

Choose **Format** while writing to style text or add a video. With IndexedDB and enough free space, you can insert videos up to 100 MB. Other storage modes may allow smaller files. Book spines keep their proportions and the illustrated manual opens from the volume marked with a question mark.

- [Windows x64 installer](https://github.com/HTNZlab/certosa-releases/releases/download/v0.5.1/Certosa-0.5.1-windows-setup.exe) · [Portable ZIP](https://github.com/HTNZlab/certosa-releases/releases/download/v0.5.1/Certosa-0.5.1-windows-portabile.zip)
- [Open the Web/PWA](https://certosa.htnzlab.it/) · [Web/PWA package](https://github.com/HTNZlab/certosa-releases/releases/download/v0.5.1/Certosa-0.5.1-web.zip)
- [Application source code](https://github.com/HTNZlab/certosa-releases/releases/download/v0.5.1/Certosa-0.5.1-sorgenti.zip) · [Build instructions](WINDOWS-BUILD.md)
- [SHA-256 checksums](https://github.com/HTNZlab/certosa-releases/releases/download/v0.5.1/SHA256SUMS.txt) · [Windows instructions](https://github.com/HTNZlab/certosa-releases/releases/download/v0.5.1/LEGGIMI-WINDOWS.txt)
- [Certosa MCP](https://github.com/HTNZlab/certosa-mcp) · [Earlier Linux packages (0.3.4)](https://github.com/HTNZlab/certosa-releases/releases/tag/v0.3.4)

**Before updating**, export an encrypted `.certosa` backup and keep the password. Close Certosa and preserve `Certosa-dati`, `Risorse` and your browser data. Extract the entire portable ZIP before starting Certosa.

Windows 10 or 11 x64 requires WebView2. Both Windows packages are unsigned. The optional voice model shared by Lorenzo and Ginevra is a separate download of about 923 MB.

GitHub's automatic source archives contain the documentation for this repository. For the Web/PWA and Windows application code, use **Certosa-0.5.1-sorgenti.zip**.

## Your notebooks

Close and Put away save automatically. **Save now**, or Ctrl/Cmd+S, saves while
you write and confirms completion. JSON export can include a selection, a
notebook or the whole library; attachments are excluded by default. JSON is
not encrypted.

Before updating, removing the app or clearing browser data, use **Export
library (.certosa)** and keep the encrypted backup and its password outside
the app folder. HTNZLab cannot recover your password. The PWA stores data in
browser storage; installing it does not replace an external backup.

## Licence

Certosa's current free line is available under the [MIT licence](LICENSE.md).
You may use, study, modify and redistribute the code, including commercially,
while retaining its copyright and licence notices.

Fonts, libraries, voice models, recordings and other third-party components
retain their own licences. Their notices are included in the packages that
distribute them; Certosa's MIT licence does not replace those terms.

### Historical releases

GitHub releases `v0.1f-beta.1` and `v0.2beta.5` remain available as an archive
of the earlier beta. They are **not the current free distribution** and are
not retroactively relicensed: each old package remains subject to the licence
included when it was published.

For current use, choose the Web/PWA or the versioned desktop downloads.

This repository hosts public documentation and official releases.
