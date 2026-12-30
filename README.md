# thylinao1.github.io

Source for my personal site at https://thylinao1.github.io. Static HTML and CSS with no build
step: `index.html` is the landing page, and every HTML file under `projects/` is a
self-contained research writeup, case study, or essay.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

GitHub Pages serves this repository from the root of `main`. Pushing to `main` publishes
directly to https://thylinao1.github.io.

## Repository layout

| Path | Contents |
| --- | --- |
| `index.html` | Landing page: bio, selected results, papers, experience, interpretability & safety research, blogs, education |
| `projects/` | Standalone HTML writeups, interactive reports, and essays |
| `projects/assets/` | Figures, paper PDFs, and media used by project pages |
| `assets/` | Certificates and competition result screenshots |
| `Maksim_Silchenko_CV.pdf` | Current CV linked from the landing page |

## Styling

`index.html` uses a pure white `#ffffff` background, `#1c2024` ink, `Source Sans 3`, and a
two-column layout that collapses to a single column below `780px`. Individual pages under
`projects/` carry self-contained inline styles and scripts so each writeup can be opened or
archived independently.
