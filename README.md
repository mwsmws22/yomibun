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

## Build

Requires Node.js ≥ 22.

```bash
npm install
npm run build -- --all --version YY.MM.DD.0
```

Artifacts are written to `builds/` (`yomibun-chrome.zip`,
`yomibun-firefox.zip`, `yomibun-firefox-android.zip`, `yomibun-edge.zip`, …).

## Privacy

See [docs/privacy.html](./docs/privacy.html) (published at
<https://mwsmws22.github.io/yomitan/privacy.html>).

## Credits

YomiBun is based on [Yomitan](https://github.com/yomidevs/yomitan), the
successor to Yomichan, licensed under GPL-3.0. All credit to the Yomitan
authors and dictionary community. Upstream documentation: <https://yomitan.wiki>.
