# YomiBun store listing copy

Copy for the Chrome Web Store / Firefox AMO product pages.

## Short description (manifest / store summary, 95 chars)

> Japanese pop-up dictionary with Bunpro sync: see, add and remove Bunpro reviews while you read.

## Full product description

```text
YomiBun is a Japanese pop-up dictionary that keeps your Bunpro reviews one click away while you read.

Look up any word on a web page and YomiBun shows what it means — and, right beside the definition, where that word stands in your Bunpro studies. If a word is worth learning, add it to your Bunpro reviews without opening another tab. If it is already there and you want it gone, remove it just as fast. YomiBun turns reading practice and Bunpro review management into one habit.

WHAT YOMIBUN ADDS

• Bunpro review status in the popup — every matched Japanese entry shows its Bunpro level badge and whether it is already in your Bunpro reviews.
• One-click add / remove — add a word to Bunpro reviews or take it back out directly from the dictionary popup. Changes go straight to your own Bunpro account.
• Open in Bunpro — jump to the matching Bunpro vocabulary page when you want the full study view.
• Study-style coloring (optional) — tint the Bunpro icon green, orange or white to show whether an item is Cloze, has sentences but no Cloze, or is translation-only. A fast way to choose what to read next.
• Your own API key — enter your Bunpro API key in Settings → Bunpro. It is stored locally in your browser and sent only to api.bunpro.jp. The integration is off by default; when disabled (or with no key saved), YomiBun never contacts Bunpro.

THE DICTIONARY UNDERNEATH

YomiBun is built on the open-source Yomitan engine, so the underlying dictionary experience is mature and well-tested:

• Instant pop-up definitions on the web pages you read.
• Importable dictionaries from thousands of community sources — JMdict/Jitendex, kanji, frequency, pitch-accent and pronunciation dictionaries.
• Dedicated search page, omnibox keyword and clipboard lookup.
• Native pronunciation audio plus custom audio sources.
• AnkiConnect flashcard export, so you can use Bunpro, Anki, or both together.
• Fully offline dictionary lookups. Dozens of languages are supported by the dictionary engine; the Bunpro integration itself is Japanese-only.

PRIVACY AND OPEN SOURCE

• No ads, no tracking, no author-operated servers.
• Bunpro data is exchanged only with Bunpro, using the API key you save locally.
• Free and open source (GPL-3.0), with a public privacy policy.

CREDITS AND INDEPENDENCE

YomiBun is an independent project. It is not affiliated with the Yomitan project, yomidevs, or Bunpro Inc. "Yomitan" and "Bunpro" are named only to describe the open-source codebase YomiBun builds on and the service YomiBun optionally connects to.

Source code (bunpro-release branch): https://github.com/mwsmws22/yomitan/tree/bunpro-release
Upstream Yomitan: https://yomitan.wiki
Privacy policy: https://mwsmws22.github.io/yomitan/privacy.html
```

## AMO reviewer note (resubmission / appeal)

```text
Thanks for reviewing YomiBun. I'd like to explain how this add-on differs from
Yomitan, since the rejection cites "Clone or Fork".

YomiBun is not a re-upload of Yomitan. Its entire delta over upstream is a new
optional Bunpro account integration that Yomitan does not have:

- Background Bunpro API client (Bunpro frontend API, user-supplied API token,
  import/search + hydrate + add/remove review flows).
- New per-entry popup controls: Bunpro level badge, in-reviews status,
  one-click add to / remove from Bunpro reviews, and a deep link to the
  matching Bunpro vocabulary page.
- Optional study-mode coloring (Cloze / sentences / translation-only) derived
  from the user's Bunpro data.
- New Settings → Bunpro panel for connecting an API key, with the key stored
  locally and integration off by default.
- New options migrations and unit tests covering the Bunpro client, protocol,
  control view and dictionary entry sequencing.

The store listing and marketing copy have been rewritten to lead with this
unique feature set instead of restating Yomitan's description. Store-facing
branding (name YomiBun, icons, extension IDs, privacy policy) is separate so
users cannot confuse the two add-ons. All source, including the exact fork
delta on the bunpro-release branch, is public:
https://github.com/mwsmws22/yomitan/tree/bunpro-release

We believe the Bunpro workflow is a unique set of features not available in
Yomitan and ask that the add-on be reconsidered. We're happy to adjust the
listing or split anything that would make review easier.
```
