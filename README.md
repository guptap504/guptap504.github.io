# guptap504.github.io

Personal homepage and resume for **Prashant Gupta** (`https://guptap504.github.io/`), linking published open-source tools:

- **[Tessera](https://guptap504.github.io/tessera/)** — Single-binary multi-account Google Drive file tree & streaming uploader (`Go + Svelte 5`)
- **[PatraPDF](https://guptap504.github.io/patrapdf/)** — Offline native PDF forms, signatures, redaction & scan clean-up (`Rust + GPUI`)
- **[MLX Dictate](https://guptap504.github.io/mlx-dictate/)** — On-device macOS menu bar voice dictation (`Swift + SpeechAnalyzer + MLX Whisper`)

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
