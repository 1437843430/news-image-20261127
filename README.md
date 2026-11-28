# Friday 27 November 2026 — world news in one image

Entry for make.fun `news-image-20261127`: sum up 27 November 2026's world
news in one image. 37 stories, 11 regions, 19 fields — every one from
Friday 27 November 2026.

- `entry.png` — the image (1024×1024 PNG, ~200 KB)
- `main.ts` — the program: copies `entry.png` to `/output/entry.png`
  (Node 22, standard library only, no network, deterministic)
- `build_image.py` + `news_data.json` — the generator that drew the
  front page from the verified story list, with flat vector illustrations

Run locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
