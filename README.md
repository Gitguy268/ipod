<div align="center">

<img src="docs/logo.png" alt="" width="96">

# iPod.js (local files)

The iPod Classic in your browser, playing the music on your own computer.

[Open it](https://gitguy268.github.io/ipod/) · [Mirror on Vercel](https://ipod-beige.vercel.app/ipod)

[![CI](https://github.com/Gitguy268/ipod/actions/workflows/ci.yml/badge.svg?branch=local-files)](https://github.com/Gitguy268/ipod/actions/workflows/ci.yml)
[![MIT licence](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

<img src="docs/demo.gif" alt="The click wheel scrolls from the main menu into Cover Flow, opens an album and starts a song" width="340">

</div>

This is a fork of Tanner Villarete's [iPod.js](https://github.com/tvillarete/ipod-classic-js). The original streams from Apple Music and Spotify. I replaced that with a library read from a music folder on your computer. The browser reads the files straight from disk and nothing is uploaded.

## Loading your music

Choose a folder from the iPod's menu or the button at the top of the page, or drag one onto the window. Subfolders are included. It reads mp3, m4a, aac, flac, wav, ogg, opus and aiff.

Artist, album, track, disc, genre and year come from the file tags. Untagged files fall back to the path, so `Artist/Album/01 Title.mp3` still ends up in the right place. Covers come from the files too, or from an image named `cover`, `folder`, `front` or `album` (jpg, png or webp) next to them. `.m3u` and `.m3u8` files show up under Playlists.

Tags and small cover thumbnails are cached in the browser, so the next visit only reads files that are new or changed.

Some formats depend on the browser: Chrome and Firefox can't play Apple Lossless, and nothing plays WMA. Those songs are skipped, and Settings → Library shows how many.

### Browsers

Chrome and Edge remember the folder, and one click re-allows it on your next visit.

Safari, Firefox and Brave make you pick it again every time. Their dialog calls this an "upload", which is only the browser's wording. Brave has the folder API turned off by default; `brave://flags` may have a "File System Access API" switch for it.

The page needs `https://` or `localhost`, so opening the built HTML file directly won't work.

## Display modes

Switch in the top right corner or in Settings.

| Compact | Full | Massive |
|:---:|:---:|:---:|
| <img src="docs/compact.png" alt="The compact mini player" width="300"> | <img src="docs/full.png" alt="The iPod showing a list of albums with their artwork" width="150"> | <img src="docs/massive.png" alt="Massive mode showing a song with its cover and the next songs" width="300"> |
| Cover, title and transport buttons | The iPod | The whole window: now playing, an album's tracks, or a searchable wall of covers |

Pop out moves the compact player into a small window that stays on top of other apps in Chrome, Edge and Brave. Other browsers open a normal pop-up.

## Controls

Media keys and the system's now-playing panel work. In Compact and Massive, Space plays and pauses and the left and right arrows change song. Hold the centre button on a song or album for Play Next and Play Later. After a reload the last song comes back, paused where you left it.

## Development

You need [pnpm](https://pnpm.io/installation) and the [Node.js](https://nodejs.org) version in `.tool-versions`.

```sh
git clone https://github.com/Gitguy268/ipod.git
cd ipod
pnpm install
pnpm dev
```

Then open <http://localhost:3000/ipod>.

`pnpm build` writes a static site to `out/`. It has to be served from `/ipod`, the path GitHub Pages gives a repository with this name. Every push to `local-files` is deployed there.

[CONTRIBUTING.md](CONTRIBUTING.md) covers the checks and the test library generator. Security problems go through [SECURITY.md](SECURITY.md).

## Credits

- The iPod interface, games and themes are from [iPod.js](https://github.com/tvillarete/ipod-classic-js) by Tanner Villarete (MIT), and so are the images in `public/`, except `card_back.svg`.
- [music-metadata](https://github.com/Borewit/music-metadata) (MIT) reads the tags and artwork.
- The MilkDrop visualizer is [butterchurn](https://github.com/jberg/butterchurn) with [butterchurn-presets](https://github.com/jberg/butterchurn-presets), both by Jordan Berg (MIT). The presets come from the MilkDrop community and are named after their authors.
- The Bars visualizer is a browser rewrite of the spectrum analysis and drawing in [Musializer](https://github.com/tsoding/musializer) (MIT, copyright 2023 Alexey Kutepov and Musializer Contributors).
- Built with Next.js, React, TypeScript, styled-components, Motion, TanStack Query and Serwist. The React logo in Settings is a trademark of Meta.

iPod is a trademark of Apple Inc. This is a fan project, not affiliated with or endorsed by Apple.

[MIT licence](LICENSE)
