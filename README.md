# YomiBun

**Japanese pop-up dictionary with Bunpro review sync.**

YomiBun shows you what a word means while you read, and — right beside the
definition — where that word stands in your Bunpro studies. See your Bunpro
level and review status in the popup, add words to Bunpro reviews with one
click, remove them just as easily, and jump to the matching Bunpro page when
you want the full study view.

YomiBun is an independent project, built on the open-source
[Yomitan](https://yomitan.wiki) dictionary engine. It is **not affiliated with**
the Yomitan project, yomidevs, or Bunpro Inc.

## What YomiBun adds

- **Bunpro status in the popup** — each matched Japanese entry shows its Bunpro
  level badge and whether it is already in your Bunpro reviews.
- **One-click add / remove** — manage Bunpro reviews directly from the
  dictionary popup.
- **Open in Bunpro** — jump to the matching Bunpro vocabulary page.
- **Study-mode coloring (optional)** — tint the Bunpro icon green / orange /
  white for Cloze, sentence-based, or translation-only items.
- **Your own API key** — stored locally in Settings → Bunpro, sent only to
  `api.bunpro.jp`. The integration is off by default.

## Underlying dictionary features

YomiBun keeps the full Yomitan-style dictionary experience: pop-up definitions
on web pages, importable dictionaries (JMdict/Jitendex, kanji, frequency,
pitch-accent, pronunciation and more), a dedicated search page, clipboard and
omnibox lookup, pronunciation audio with custom sources, AnkiConnect flashcard
export, and offline dictionary lookups. Dozens of languages are supported by
the dictionary engine; the Bunpro integration itself is Japanese-only.

## Install

- **Chrome:** [YomiBun on the Chrome Web Store](https://chromewebstore.google.com/detail/yomibun/edilkgjmgbfggmgdeoipafoijliipann)
- **Firefox:** build from source (below) until the AMO listing is live.

## Store copy

Product page copy and the reviewer note live in
[`docs/store-listing.md`](./docs/store-listing.md).

## Build from source

These instructions produce an exact copy of the submitted add-on.

### Requirements

- **Operating system:** Linux (tested on Linux; upstream CI also uses
  Ubuntu). macOS should behave the same; Windows is untested.
- **Node.js:** version 22.x. Tested with **v22.23.1** (minimum is
  `>=22.0.0`, see `engines` in `package.json`). Install from
  <https://nodejs.org/en/download> or with a version manager such as `nvm`:
  `nvm install 22 && nvm use 22`.
- **npm:** version 10.x. Tested with **10.9.8** (bundled with Node.js 22).
- **git:** required, because `package-lock.json` pins one dependency
  (`yomitan-handlebars`) to a GitHub commit; `npm ci` uses git to fetch it.
- **Network access** during `npm ci` to `registry.npmjs.org` and `github.com`.
- About 1 GB free disk space.

All other build tools (esbuild, TypeScript, etc.) are installed locally by
`npm ci` from `package-lock.json`.

### Build steps

1. Extract the source archive and open a terminal in the extracted directory
   (the one containing `package.json`).
2. Install the exact dependency versions pinned in `package-lock.json`:

   ```bash
   npm ci
   ```

   Do not use `npm install`; `npm ci` respects the lockfile exactly.

3. Build the extension zips, passing the release version `26.12.16.1`:

   ```bash
   # Firefox
   npm run build -- --target firefox --version 26.12.16.1

   # Firefox for Android
   npm run build -- --target firefox-android --version 26.12.16.1

   # Chrome
   npm run build -- --target chrome --version 26.12.16.1

   # All targets
   npm run build -- --all --version 26.12.16.1
   ```

The build script (`dev/bin/build.js`, run via `npm run build`) performs every
required step: it bundles the third-party libraries from `dev/lib` and
`node_modules` into `ext/lib` (`dev/build-libs.js`, esbuild with
`minify: false`), generates `ext/manifest.json` from
`dev/data/manifest-variants.json`, and writes the zip packages into `builds/`
(`builds/yomibun-firefox.zip`, `builds/yomibun-chrome.zip`,
`builds/yomibun-firefox-android.zip`, `builds/yomibun-edge.zip`, …).

Notes:

- JavaScript source in `ext/`, `dev/`, `types/`, and `test/` is plain
  unminified, unbundled source. `ext/lib/*` and `ext/manifest.json` are
  generated during the build and are intentionally absent from the source
  archive.
- The versions above were used for the submitted release: Node.js v22.23.1,
  npm 10.9.8, on Linux, with `--version 26.12.16.1`.

## Privacy

See [docs/privacy.html](./docs/privacy.html) (published at
<https://mwsmws22.github.io/yomibun/privacy.html>).

## Credits

YomiBun is based on [Yomitan](https://github.com/yomidevs/yomitan), the
successor to Yomichan, licensed under GPL-3.0. All credit to the Yomitan
authors and dictionary community. Upstream documentation: <https://yomitan.wiki>.
