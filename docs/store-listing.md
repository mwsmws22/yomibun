# YomiBun store listing copy

Copy for the Chrome Web Store / Firefox AMO product pages.

## Short description (manifest / store summary, 125 chars)

> Japanese pop-up dictionary with Bunpro built in: see review status, add words to Bunpro reviews, and remove them as you read.

## Full product description

```text
YomiBun puts Bunpro inside your Japanese reading.

Look up any Japanese word on a web page and YomiBun shows its Bunpro level and whether it is already in your Bunpro reviews — right in the dictionary popup. Add a word to Bunpro reviews with one click. Remove it just as fast. Jump to the matching Bunpro page when you want to study it in full. Reading practice and review management become one habit.

BUNPRO IN THE POPUP

• See Bunpro level and review status for every matched word.
• Add to or remove from Bunpro reviews with one click.
• Open the matching Bunpro vocabulary page directly.
• Optional study-style colors for Cloze, sentence-based, or translation-only items.
• Connect with your own Bunpro API key (Settings → Bunpro). Stored locally, sent only to api.bunpro.jp. Off by default — YomiBun never contacts Bunpro unless you enable it.

Everything else is a solid Japanese pop-up dictionary underneath: importable dictionaries, audio, Anki export, and offline lookup.

No ads, no tracking, no author-side servers. Free and open source (GPL-3.0).

YomiBun is an independent project, not affiliated with Yomitan or Bunpro Inc.

Source (bunpro-release branch): https://github.com/mwsmws22/yomitan/tree/bunpro-release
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
