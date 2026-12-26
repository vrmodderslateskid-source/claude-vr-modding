# Claude VR Modding website

A simple GitHub Pages site with a full-screen animated water background, pointer-reactive ripples, a Home tab, and a Features tab for game mod showcases.

## Files

- `index.html` — the website.
- `ambient.mp3` — original, locally hosted ambient music composed for this page. No YouTube embed, external music service, or ad player is used.

## Update your existing GitHub Pages site

1. Open your repository: https://github.com/vrmodderslateskid-source/claude-vr-modding
2. Upload the new `index.html` to the repository root, replacing the old one.
3. Upload `ambient.mp3` to the repository root too. Do not put it in a subfolder.
4. Commit the changes to the `main` branch.
5. Keep GitHub Pages set to deploy from `main` and `/(root)`.
6. Open https://vrmodderslateskid-source.github.io/claude-vr-modding/ and refresh. If the old page remains, hard-refresh with Ctrl+F5 or wait for Pages to finish deploying.

## Music autoplay note

The site attempts to start the locally hosted music automatically. Modern browsers often block autoplay with sound until the visitor interacts with the page. When that happens, the music button in the header starts playback with one click. The music file is included in this repository, so the page does not load a YouTube player or third-party ad player.

## Edit the feature list

The Gold's Spooky Terror features are listed in the `category-grid` section of `index.html`. Each feature is a `.feature-item` inside its category card. The search box filters this list automatically.
