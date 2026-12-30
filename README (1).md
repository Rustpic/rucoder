<div align="center">

<img src="assets/logo.png" alt="RuCoder logo" width="140">

# RuCoder

### ⚡ A lightweight code editor for Windows, built with Rust and Tauri 2

**Version 1.2.1** • 🦀 Rust • Tauri 2 • 🪟 Windows 10 | 11 • MIT

[✨ Features](#-features) • [🛠️ Build](#️-build-from-source) • [⌨️ Shortcuts](#️-keyboard-shortcuts) • [🗺️ Roadmap](#️-roadmap) • [📄 License](#-license)

<img src="assets/preview.png" alt="RuCoder interface with sample files" width="900">

<sub>Interface preview with sample data, rendered in a Linux browser</sub>

</div>

> [!WARNING]
> RuCoder 1.2.1 was cross-compiled on Linux and has not yet been tested on Windows.

## ✨ Features

- 📁 File explorer with language icons, create, rename, copy, move and delete
- 📝 Monaco editor with tabs, find and replace, and a command palette
- 💻 PowerShell and CMD command tabs (no interactive input)
- 🔎 Search in files and quick open
- 🐙 Clone a repository from an `https://` link and copy the repository link
- 🤖 AI assistant with your own API key; you review code changes before applying them
- 🌐 API tester for GET, POST, PUT, PATCH and DELETE

## 📦 Requirements

- Windows 10 or 11 with the Microsoft Edge WebView2 Runtime
- Git, and any compilers you want to run, installed separately

## 🛠️ Build from source

Install [Rust](https://rustup.rs) and the Visual Studio C++ Build Tools, then run:

```sh
cargo install tauri-cli --version "^2"
cd src-tauri
cargo tauri build
```

## ⌨️ Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+P | Open a file |
| Ctrl+Shift+P | Command palette |
| Ctrl+Shift+F | Search in files |
| Ctrl+S | Save |
| Alt+Z | Word wrap |
| F5 | Run the current file |

## 🗺️ Roadmap

Not built yet:

- [ ] Debugger
- [ ] Extensions
- [ ] Project manager
- [ ] Database explorer
- [ ] Settings screens
- [ ] Language servers

## 📄 License

[MIT](LICENSE)

Third-party parts keep their own licences, including [Monaco Editor](https://github.com/microsoft/monaco-editor) (MIT) and [Material Icon Theme](https://github.com/material-extensions/vscode-material-icon-theme) (MIT).

<div align="center">

Made with 🧡 and 🦀

</div>
