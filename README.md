# prashgu.pt (`guptap504.github.io`)

Personal homepage and resume for **Prashant Gupta** (`https://prashgu.pt/`), linking published open-source tools:

- **[agentyard](https://prashgu.pt/agentyard/)** — Sandboxed coding agents per project that work together, across machines (`Go + Wails + React`)
- **[Tessera](https://prashgu.pt/tessera/)** — Single-binary multi-account Google Drive file tree & streaming uploader (`Go + Svelte 5`)
- **[PatraPDF](https://prashgu.pt/patrapdf/)** — Offline native PDF forms, signatures, redaction & scan clean-up (`Rust + GPUI`)
- **[MLX Dictate](https://prashgu.pt/mlx-dictate/)** — On-device macOS menu bar voice dictation (`Swift + SpeechAnalyzer + MLX Whisper`)

## Publish to GitHub Pages

Create an empty public repository named `guptap504.github.io` under `guptap504`, then push:

```sh
git init -b main
git add .
git commit -m "Initial homepage"
git remote add origin git@github.com:guptap504/guptap504.github.io.git
git push -u origin main
```

Works immediately with either **Deploy from a branch** (`main` / `/ (root)`) or **GitHub Actions** (`.github/workflows/pages.yml`).
