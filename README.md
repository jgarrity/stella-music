# Stella · Music site

A static site with a built-in music player, hosted on GitHub Pages. No backend.

## Adding or changing songs
Everything on the page comes from `songs.json`. You don't edit `index.html` to change content.

1. Put the MP3 in `audio/`. Use lowercase, hyphenated names, e.g. `05-new-song.mp3`. Export at 192–256 kbps so files stay around 5–8 MB.
2. Add an entry in `songs.json`:
   - Under `release.tracks` for the EP or album
   - Under `inProgress` for works in progress. `stage` is one of Writing, Demo, Recording, Mixing or Done. Leave `file` as `""` if there's no clip yet.
3. Commit and push. The site updates in about a minute.

## Images
Put cover art and photos in `art/` and point `release.cover` and `artist.photo` at them. Square covers should be at least 1200×1200 px, saved as JPG or WebP.

## Hosting
Settings → Pages → Deploy from branch → `main` / root.
Custom domain: add it in Settings → Pages. GitHub creates a `CNAME` file. Then point the domain's DNS at GitHub Pages.

## Limits
Each file must be under 100 MB, and the published site should stay under about 1 GB. A full album of MP3s fits easily.
