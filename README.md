# MISSING_PIXEL.EXE

A tiny browser game hidden inside a real HTTP 404 page, built for the haX.baby Hack404 hackathon.

## The story

You follow a link into an old disk archive and the file isn't there. The page starts as a retro "FILE NOT FOUND" terminal. It glitches, and you land in a restoration tool: 20 nostalgic computer pictures (old PCs, consoles, a floppy disk) each have a tall black hole where part of the image used to be. Cubes of the missing picture fall from above. Steer each one into its highlighted spot to restore the image.

The page never pretends the URL exists. The 404 message stays on screen, a link home is always visible, and the server answers with a real `404` status.

## How to play

- Left / Right or A / D: steer the falling cube
- Down or Space: fall faster
- Touch: tap or drag across a column
- Put a cube in the highlighted column to score. A wrong column breaks the cube and counts as a miss; the same cube comes back.
- Every 5 correct cubes in a row raises the multiplier (up to x5). A miss resets the streak.
- Best score and best streak are saved in your browser (localStorage).
- H: go to the homepage. R or the REPLAY button: start over.

Picture order and the position and width of the black well are random every run.

## Project structure

```
public/
  index.html   homepage (does not contain the game)
  404.html     the game, served by Vercel for every missing URL
README.md
```

## Deploying to Vercel

No build step, no `vercel.json`, no functions.

1. Push this repository to GitHub (or use the Vercel CLI).
2. Import it in Vercel with these settings:
   - Framework Preset: Other
   - Build Command: empty
   - Install Command: empty
   - Output Directory: `public`
3. Deploy.

Per Vercel's documentation, a `404.html` at the root of the output directory is served with a 404 status for any request that doesn't match another file (paths under `/api` excluded). Do not add a catch-all rewrite.

After deploying, check it yourself:

```
curl -i https://YOUR-DOMAIN/does-not-exist
curl -i https://YOUR-DOMAIN/a/b/c/nested.png
curl -i https://YOUR-DOMAIN/
```

The first two should show `HTTP/2 404` with the game's HTML; `/` should show `200`. The 404 page also re-requests its own URL and prints `> HTTP STATUS: 404 OK` in the terminal text (or a SOFT 404 warning if a server ever answers 200).

## Technologies

- Plain HTML, CSS and JavaScript, one file per page, no framework or backend
- HTML canvas for the glitch effect, the game and the homepage pixel art
- VT323 font from Google Fonts, with a monospace fallback
- All 20 game pictures are embedded in `404.html` as PNG data URIs, so no asset paths can break on nested URLs

## AI disclosure

The game code, the terminal/404 behaviour and the Vercel deployment preparation were developed with Claude (Anthropic) as a coding assistant, directed and reviewed by the project author.

TODO (author): say how the 20 pictures were made (for example drawn by hand, generated with a named tool, or converted from your own sources).

## Credits

- Font: VT323 by Peter Hull, SIL Open Font License, via Google Fonts
- Pictures: TODO (author): list the source or creator of the 20 embedded images and their license
- Hackathon: haX.baby Hack404
