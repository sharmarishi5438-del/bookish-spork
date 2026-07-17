# project0111

A personal, interactive birthday website. Full concept, decisions, and design system live in `birthday-website-masterplan.md` (kept on Drive, not in this repo) — this repo is the build.

## Structure — FLAT ON PURPOSE

Every file sits directly in the repo root. No folders. This is deliberate: GitHub's mobile web-upload doesn't preserve folder structure reliably, and a flat layout means there's nothing left for it to break. As new chapters get built, their files just get added here the same way — e.g. `chapter2.css`, `chapter2.js` — no nesting, ever.

```
index.html
main.css / main.js
tree.css / tree.js
chapter1.css / chapter1.js
Gaegu-Regular-subset.woff / Gaegu-Bold-subset.woff / PatrickHand-Regular-subset.woff
tree-color.webp / tree-lineart.webp
README.md
.gitignore
```

## ⚠️ If you already uploaded the old (folder-based) version

Delete everything currently in the repo first, then upload every file in this package fresh — don't merge the two, or you'll end up with duplicate/conflicting files (e.g. an old broken `main.css` sitting alongside files that expect a different one).

## Current status

- ✅ Repo restructured flat to survive mobile upload
- ✅ Chapter 1 mechanics built (starfield, portrait→landscape reveal)
- ✅ Real tree art integrated with a working per-chapter bloom-reveal system
- ✅ Chapter 1 (sapling) node tappable, blooms correctly, reveals opening line
- ⬜ Chapters 2–9 — not started
- ⬜ Easter egg content (swing hotspot exists, no reveal yet)
- ⬜ Audio tracks — not sourced yet (`audio.js` is wired and ready)

## About the tree art

`tree-color.webp` and `tree-lineart.webp` are pixel-matched (1774×887), optimized from the original PNGs (~4.4MB combined → ~460KB combined) for mobile load speed. Each chapter node reveals a circular crop of the color image at its position when that chapter is visited — see `TREE_NODES` in `tree.js` for exact coordinates and the chapter → art-element mapping.

## Deploying to GitHub Pages

1. Delete any old files in the repo (see warning above, if applicable)
2. Upload every file listed above directly to the repo root
3. Settings → Pages → Deploy from branch → `main` → `/ (root)`
4. Live link: `https://<your-username>.github.io/<repo-name>/`
