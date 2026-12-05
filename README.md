# 11:11 — A Little Fairytale for Ish ♡

A small, magical website made for Saniya. It's plain HTML, CSS and JavaScript, so there's no build step, no backend and no internet dependency.

## Try it on your computer
Unzip the folder and double-click `index.html`. Everything works offline.

## Put it online with GitHub Pages (free, about 5 minutes)
1. Go to **github.com** → **New repository**. Give it a name, e.g. `for-ish`, and set it to **Public**. (GitHub Pages is free for public repositories.)
2. On the new repo page, click **uploading an existing file**.
3. Open the unzipped folder, select **everything inside it** (`index.html`, `css`, `js`, `assets`, `.nojekyll`, `README.md`) and drag it all into the browser. Don't drag the outer folder itself. `index.html` must sit at the top level.
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main** and folder **/ (root)**, then click **Save**.
6. Wait 1–2 minutes and refresh. Your link appears at the top:
   `https://YOUR-USERNAME.github.io/for-ish/`

If you change a file later, upload it again the same way. The site updates by itself within a minute or two.

> Tip: `.nojekyll` is a hidden file. On Mac press `Cmd + Shift + .` to see it, on Windows turn on "Hidden items" in File Explorer. If it doesn't upload, the site still works. That file just tells GitHub to serve the files exactly as they are.

## Changing the words
**All the text lives in `js/content.js`.** Open it in any text editor (VS Code, Notepad, TextEdit in plain-text mode) and change the lines inside the quotes.

- **The letter:** the lines inside `[[ ]]` are placeholders for your own memories. Any paragraph that still contains `[[ ]]` is hidden automatically, so she never sees an unfinished line. Replace the placeholder text, delete the brackets, and it shows up.
- **Photos:** put pictures in `assets/photos/` and list them in `photos: [ ]`, for example:
  `{ src: "assets/photos/us-1.jpg", caption: "That one evening" },`
  Keep photos under ~500 KB each so the site stays fast. Filenames are case-sensitive on GitHub (`Us-1.JPG` ≠ `us-1.jpg`).
- **Your own song:** put an `.mp3` in `assets/audio/` and set `song: "assets/audio/our-song.mp3"`. If it's left empty, a built-in music-box melody plays instead.

## What's inside
- `index.html`: the page
- `css/style.css`: all the visuals and animations
- `js/content.js`: all the words (edit this one)
- `js/main.js`: all the interactions
- `assets/scenes/`: illustrated SVG scenery
- `assets/fonts/`: fonts, bundled locally (SIL Open Font License)

## Little details
- Music and sounds never autoplay. They only start when she taps the buttons in the top corner.
- Her 11:11 wish is saved only in her own browser. Nothing is sent anywhere unless she taps "Share it with him".
- Open the site at exactly 11:11 (AM or PM) and a special message appears.
- There's a tiny hidden crystal in the ice kingdom.
- Animations are reduced automatically if her phone has "Reduce motion" turned on.
