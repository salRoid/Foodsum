# Foodsum — `@suite/foodsum`: dish name in, dish picture out, or nothing
Library + static image corpus, no app and no server. Node scripts run with `--experimental-strip-types`. Health is the only consumer (`file:../Foodsum`, via `Health/lib/foodImage.ts`). Images are served from jsDelivr (`salRoid/Foodsum@vN`).

## Run
- `npm test` · `npm run check` (corpus drift: files, sizes, WebP, metadata) · `npm run build` (rebuild `corpus/index.json`)
- `npm run report` — matcher results against real meal names
- Image loop: `npm run brief -- --prod` → images into `inbox/` → Sal reviews → `npm run publish` (`--dry` first). Publish tags `vN+1`, repoints hosted Health and rebuilds it.

## Must not break
- The matcher never guesses. Unknown or ambiguous input resolves to nothing. Aliases are exact strings someone would type, never categories or near-misses.
- A slug is permanent because it is the URL. New dishes and meals are code changes (`src/dishes.ts`, `src/meals.ts`); ingest rejects unknown slugs.
- `src/` imports only `node:*`. `sharp` is a devDependency used only by `ingest` and `check`.
- Never write into `corpus/` by hand; `npm run ingest` does it.
- Health inlines the corpus base URL (`NEXT_PUBLIC_FOODSUM_BASE`) at build time. A new tag is not live until Health is rebuilt.
- `data/` holds real meal logs. It is gitignored; never commit or publish it.

## Docs
- `DECISIONS.md` — app decision log (51 KB, not auto-loaded). Grep it before changing matching, aliases or the corpus.
- `README.md` — design and pipeline. `STYLE.md` — the image contract.
- `AGENTS.md` — instructions for the image-generating agent (Codex), not for code work.
@NEXT.md
