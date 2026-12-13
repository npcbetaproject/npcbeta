# December 12 NPC batch

Saturday setting: Wilderness Outposts. Exactly one varied NPC and one deliberately sinister NPC.

## Concepts and demeanor draws

- Ilyna Mossdapple — Friendly human outpost lichen dyer; Wilderness Outposts: negotiates a protected harvesting arrangement for visible winter cloaks.
- Dorrava Wickvault — Friendly dwarf outpost lantern-oil merchant, sinister; Wilderness Outposts: plans the burning of communal supplies to force debt contracts.

Python secrets.choice selected one concept from each four-item pool, then independently selected each demeanor from Friendly, Indifferent and Hostile with equal probability. No rerolls.

```json
{
  "varied": "Human outpost lichen dyer needs a protected harvesting arrangement",
  "sinister": "Dwarf outpost lantern oil merchant burns supplies to force debt contracts",
  "demeanors": [
    "Friendly",
    "Friendly"
  ],
  "pools": {
    "varied": [
      "Orc outpost charcoal sieve maker needs help settling a shared workshop dispute",
      "Gnome outpost weather observer discovers a dangerous storm pattern",
      "Human outpost lichen dyer needs a protected harvesting arrangement",
      "Halfling outpost dry-stone waller helps animals return through a blocked gate"
    ],
    "sinister": [
      "Human outpost firewood factor hides stolen tools inside hollow logs",
      "Elf outpost echo collector steals voices for false distress calls",
      "Dwarf outpost lantern oil merchant burns supplies to force debt contracts",
      "Goblin outpost mushroom dryer diverts valuable fungus to a forbidden ritual"
    ]
  }
}
```

## Draft records

GM spoilers: Dorrava’s planned arson and coercive credit scheme are deliberately sinister. No real-world fire-setting procedure is supplied. Familiar public-domain fantasy ancestries; no proprietary lore.

```json
[
  {
    "id": "ilyna-mossdapple",
    "slug": "ilyna-mossdapple",
    "name": "Ilyna Mossdapple",
    "ancestry": "Human",
    "role": "Outpost lichen dyer",
    "group": "townsfolk",
    "subtitle": "Colour without stripping the wood",
    "summary": "Ilyna dyes the bright cloak panels worn by crews at a remote woodland outpost, greeting visitors with eager questions and stained hands. Her next commission depends on agreeing where she may gather lichen without stripping the protected trees around the camp.",
    "tableNote": "Offer a dry swatch, compliment a visitor’s travelling clothes and explain three shades before remembering to ask their name. Say, “Come warm your hands; then tell me which colour you could spot through the trees.” She is initially friendly, helpful and talkative.",
    "personality": "Initially friendly and curious, enthusiastic about practical colour and quick to share her workspace; she likes a clear agreement more than winning an argument.",
    "motivations": "Finish visible winter cloak panels for outpost crews while keeping the woodland that supplies her craft healthy and respected.",
    "adventureHook": "The outpost needs bright cloak panels before its next forest survey, but the warden has closed the usual lichen-gathering patch after crews stripped several living trees. Ilyna asks the party to help agree a different supply. Windfallen branches at an abandoned logging camp carry usable lichen, but the camp’s remaining wood is claimed as fuel by a hunter who has not heard about the survey. The party can visit with Ilyna, separate lichen-bearing branches from sound fuel and arrange a measured share, or offer the hunter a repaired cloak and help stacking the remaining wood. Ilyna can finish a smaller set of panels first if both parties agree to postpone the rest. A witnessed collection limit and marked branch pile give the warden a practical alternative to reopening the protected patch. The party’s work earns conspicuous cloth patches and a welcoming contact at the wilderness outpost.",
    "locationIds": [
      "hunters-cabin",
      "abandoned-logging-camp",
      "forest-clearing"
    ],
    "locationFit": [
      "Remote woodland outpost dye sheds",
      "Forest survey base camps",
      "Protected woodland supply clearings"
    ],
    "roleCategoryIds": [
      "merchants-crafters"
    ],
    "locationFitCategoryIds": [
      "wilderness"
    ],
    "tags": [
      "quest-giver",
      "merchant"
    ],
    "imageAlt": "Friendly adult human outpost lichen dyer with warm brown skin, hazel eyes, curly dark hair tied in a loose bun and violet-stained fingers, wearing a moss-green wool tunic and undyed linen apron and holding a bright violet cloth swatch beside a dye tub at a woodland outpost.",
    "portraitKey": "ilyna-mossdapple",
    "portraitFit": "contain",
    "image": "images/characters/ilyna-mossdapple.webp",
    "tokenImage": "images/tokens/ilyna-mossdapple-token.webp",
    "publishedAt": "2026-12-12T22:00:01-05:00"
  },
  {
    "id": "dorrava-wickvault",
    "slug": "dorrava-wickvault",
    "name": "Dorrava Wickvault",
    "ancestry": "Dwarf",
    "role": "Outpost lantern-oil merchant",
    "group": "townsfolk",
    "subtitle": "Relief with a claim on next season",
    "summary": "Dorrava welcomes wilderness crews to her oil store with hot drinks and cheerful offers of credit. She has hired an accomplice to burn the outpost’s communal reserve so its workers must accept her private supplies on punishing debt terms.",
    "tableNote": "Pull up a spare stool, remember what a customer drinks and talk warmly about getting everyone through the season. Say, “Sit down, friend. We will find a way to keep your lamps lit.” She is initially friendly, helpful and reassuring.",
    "personality": "Initially friendly and attentive, generous with small comforts and patient with questions; privately acquisitive, convinced that desperate customers are easier to bind than willing ones.",
    "motivations": "Control next season’s outpost earnings through debt. She intends to destroy the crews’ shared reserve, then secure repayment claims against their future work rather than compete for ordinary sales.",
    "adventureHook": "A storekeeper asks the party why Dorrava has prepared emergency credit contracts before anyone has reported a shortage. GM secret: she has paid an accomplice to burn the outpost’s communal supply shed while its keeper attends an evening meeting. Her own sealed reserve waits in a separate store, and the contracts claim a large share of the workers’ next season of earnings. A signed payment note in her accounts and a worker who overheard the arrangement connect her to the planned fire. Before the meeting, the party can warn the keeper, guard the shed, ask the witness to speak to the crews or confront the hired accomplice away from the supplies. Dorrava offers cheap oil if the party treats the plot as a private dispute; her prices do not undo the intended coercion. Keeping the communal reserve safe and making her terms public lets the crews refuse the debt and organize an honest purchase. The accomplice may testify in exchange for protection from her retaliation.",
    "locationIds": [
      "hunters-cabin",
      "storeroom",
      "forest-clearing"
    ],
    "locationFit": [
      "Wilderness outpost supply stores",
      "Remote forestry base camps",
      "Seasonal expedition depots"
    ],
    "roleCategoryIds": [
      "merchants-crafters",
      "underworld"
    ],
    "locationFitCategoryIds": [
      "wilderness"
    ],
    "tags": [
      "antagonist",
      "merchant"
    ],
    "imageAlt": "Friendly adult female dwarf outpost lantern-oil merchant with copper-brown skin, dark eyes, a broad face and long auburn hair in two thick braids, wearing a dark teal wool coat and burgundy scarf and holding a small sealed brass oil flask at a timber wilderness supply store.",
    "portraitKey": "dorrava-wickvault",
    "portraitFit": "contain",
    "image": "images/characters/dorrava-wickvault.webp",
    "tokenImage": "images/tokens/dorrava-wickvault-token.webp",
    "publishedAt": "2026-12-12T22:00:00-05:00"
  }
]
```

## Content review before JSON integration

Independent contributor content_review30 approved the final drafts: “Both fit Wilderness Outposts and consistently portray Friendly demeanors with distinct morality. Ilyna’s negotiated lichen supply differs from earlier dyer and resin hooks; Dorrava’s planned shortage-for-debt scheme differs from Tavrith’s evidence-burning plot. Names/IDs, supported fields, classifications, tags, published locations and actionable hooks pass. Markdown and JSON match. No required corrections.”

## Artwork creation

Built-in generation used Garran Vey as style reference. One targeted wider-framing correction gave Ilyna generous clear headroom; Dorrava’s initial portrait met framing requirements. Both exported portraits were visually reviewed before their tokens. Tokens used each final native portrait plus approved Brakka frame and dragon references. Four native1254px lossless sources retained in project/npc-packs/sources/nightly-2026-12-12/. No placeholders or enlarged thumbnails.

```json
{
  "portraits": {
    "ilyna-mossdapple": "generated_images/exec-2a7331c7-1164-49ae-b715-59ca85936ddd.png",
    "dorrava-wickvault": "generated_images/exec-2d89790c-a977-462b-bbcc-d5faf247a524.png"
  },
  "tokens": {
    "ilyna-mossdapple": "generated_images/exec-bd0e231c-e045-4dbc-b35d-08486126437d.png",
    "dorrava-wickvault": "generated_images/exec-f959b5c3-0e37-455e-99ef-8467d8ee2dd0.png"
  },
  "originalIlyna": "generated_images/exec-6e0ed488-744b-45e1-9140-76dfb797b639.png",
  "portraitPrompts": {
    "ilyna-mossdapple": "Use case: stylized-concept. One standalone square NPC Beta fantasy RPG illustration. Input image is Garran Vey for STYLE ONLY. Subject: Ilyna Mossdapple, adult human woman about forty, outpost lichen dyer. Warm brown skin, hazel eyes, curly dark hair gathered into a loose bun, violet-stained fingers. Friendly helpful talkative demeanor, warm open smile. Moss-green wool tunic and undyed linen apron; she holds a BRIGHT VIOLET cloth swatch below her face. Woodland wilderness outpost dye shed, a dye tub and timber posts with softly focused pine woods beyond; no other people. Match expressive ink contours, selective crosshatching, rich gouache colours and clear graphic shadow shapes; grounded medieval clothing and believable anatomy. This is painted/ink fantasy illustration, NOT photographic. COMPOSITION: wider waist-up, both shoulders and hands fully inside square. Entire hair bun/head/ears visible. Put highest hair point at y=20% of canvas, leaving the TOP FIFTH clear background above head. Face upper-middle, props below face. Sharp full-size detail, opaque edge-to-edge backdrop. No tight closeup, cropped head, photographic skin pores or lens texture, exaggerated cartoon, labels, text, frames, watermark, montage or additional characters.",
    "dorrava-wickvault": "Use case: stylized-concept. One standalone square NPC Beta fantasy RPG illustration. Input image Garran Vey is STYLE ONLY. Dorrava Wickvault, adult female dwarf in late middle age, outpost lantern-oil merchant. Copper-brown skin, dark eyes, broad sturdy face, long auburn hair in two thick braids, no beard. Friendly helpful reassuring demeanor: warm approachable smile and attentive eyes; not sinister grin. Dark teal wool coat, burgundy scarf, practical medieval merchant clothes. Holds a small SEALED BRASS OIL FLASK below her face. Secondary softly focused setting: timber wilderness outpost supply store, oil containers and unlit lanterns on shelves, forest visible through an open doorway. No fire, no other people. Match expressive ink contours, selective crosshatching, rich gouache colour and clear graphic shadows, believable anatomy and stocky dwarf proportions. COMPOSITION: wider waist-up, both shoulders and hands inside square. Entire head, hair and braids in frame. Highest hair point exactly one fifth down from top, TOP20% clear background above head, face upper-middle. Sharp full-size illustration. Opaque background. Avoid tight closeup, cropped hair/head, photography, skin pores/lens texture, exaggerated cartoon, text/labels, frames, watermark, montage, extra characters."
  },
  "reframePrompt": "Use case: identity-preserve. Reframe this exact Ilyna Mossdapple portrait slightly wider and lower within the square, changing only composition and extending the same background. Leave a full20% clear background ABOVE the highest hair bun point, rather than the current12%. Keep complete head, loose bun, ears, shoulders, hands, purple-stained fingers and violet cloth intact. Preserve identical friendly face, moss-green tunic, linen apron, dye tub and woodland outpost setting and sharp Ink and colour style. No text/frame, no extra characters, no blur or photographic texture. Opaque square.",
  "tokenPrompts": {
    "ilyna-mossdapple": "Use case: identity-preserve. Create one circular virtual tabletop token of Ilyna Mossdapple from image1 FINAL PORTRAIT. Preserve identical friendly smiling adult human woman's face, warm brown complexion, hazel eyes, dark curly loose bun, moss-green tunic, linen apron and same sharp Ink and colour fantasy illustration style. Image2 approved Brakka token is the FRAME/LAYOUT reference: restrained antique brass/burgundy/charcoal circular border, three small diamond accents, subtle bottom medallion. Image3 site logo supplies DRAGON HEAD ONLY for medallion. Center readable head and upper chest; all hair/bun/ears inside circle, complete border within square with small transparent safety margin. Subdued interior backdrop; genuinely TRANSPARENT exterior, no exterior shadow/scenery. Bottom medallion contains only a SMALL red dragon-head, no lettering, nameplate, NPC Beta text or watermark. No prop needed. Keep expressive ink contours, crosshatching and gouache, sharp face at280px.",
    "dorrava-wickvault": "Use case: identity-preserve. Create one circular virtual tabletop token of Dorrava Wickvault from image1 FINAL PORTRAIT identity reference. Preserve identical friendly adult female dwarf face, copper-brown complexion, auburn two braids, burgundy scarf and dark teal coat, in the same sharp ink-contour/crosshatching/gouache fantasy style. Image2 Brakka token is FRAME/LAYOUT reference: antique brass, burgundy and charcoal border, three small diamond accents, subtle bottom medallion. Image3 site logo provides DRAGON HEAD ONLY for medallion. Head and upper chest centered/readable; all hair/braids inside circle, whole border inside square with small transparent safety margin. Subdued interior background, genuinely TRANSPARENT exterior with NO exterior shadow/scenery. Only a SMALL red dragon head at bottom; no letters, NPC Beta text, names, plaque or watermark. No new prop; sharp/readable at280px."
  }
}
```

## Local validation

- Exactly 162 unique public records and stable slugs; all 160 prior records preserved exactly. New release timestamps sort deterministically first under Most Recent.
- Supported nonempty role/location classifications, published location references and exactly one shared full-resolution portrait mapping per new NPC validated.
- Generated all 162 permanent pages and deterministic --check passed; only the two new pages, directory and sitemap differ from main outputs.
- Public-page DOM, token DOM, Saved/search/combined-filter, role-category and location-fit-category DOM suites pass; portrait mapping JavaScript syntax passes.
- Existing published portrait/token assets were downloaded and checked against current main Git blob hashes. One transient incomplete HTTP read was retried successfully; no asset substitute was used.
- Local Chromium is unavailable. Existing PR CI must pass native 375/1440 layout, uncropped full-size portrait, token download and Session checks before merge; production and live response verification follow merge.
- Visually inspected sharp 960px portraits, complete heads/shoulders and generous headroom (Ilyna wider after one correction, Dorrava initial framing). Both matching token faces, complete approved border and subtle dragon read at 280px and 70px.
- Exactly 15 intended changed files; no UI/storage changes or unrelated record edits.

| NPC | Portrait bytes (960px opaque, q75/m6) | Token bytes (280px RGBA, q80/m6) | Lossless portrait source bytes (1254px) | Lossless token source bytes (1254px) |
| --- | ---: | ---: | ---: | ---: |
| Ilyna Mossdapple | 210404 | 24410 | 2458904 | 1755356 |
| Dorrava Wickvault | 185642 | 25862 | 2262324 | 1905028 |

All files decode as WebP. Token alpha ranges 0–255 with every edge and corner transparent; native source WebPs are VP8L lossless. Portraits exceed the advisory size target slightly while retaining standard quality 75 and sharp full-size detail.
