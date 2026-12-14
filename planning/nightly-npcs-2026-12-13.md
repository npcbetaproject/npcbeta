# December 13 NPC batch

Sunday setting: Ancient Dungeon Ruins. Exactly one varied NPC and one deliberately sinister NPC.

## Concepts and demeanor draws

- Kordra Knotscale — Indifferent orc ruin rope measurer; Ancient Dungeon Ruins: finds the expedition’s rope cannot reach the mapped landing and seeks a safer lower-hall approach.
- Thalen Ashcenser — Hostile human dungeon incense merchant, sinister; Ancient Dungeon Ruins: feeds visitors’ route memories to a shrine for treasure-vault directions.

Python secrets.choice selected one concept from each four-item pool, then independently selected each demeanor from Friendly, Indifferent and Hostile with equal probability. No rerolls.

```json
{
  "varied": "Orc ruin rope measurer discovers an expedition rope is too short for the mapped shaft",
  "sinister": "Human dungeon incense merchant secretly feeds a memory-eating shrine",
  "demeanors": [
    "Indifferent",
    "Hostile"
  ],
  "pools": {
    "varied": [
      "Orc ruin rope measurer discovers an expedition rope is too short for the mapped shaft",
      "Gnome dungeon mosaic recorder needs help preserving a floor pattern before debris is cleared",
      "Dwarf ruin bell conservator hears a missing expedition signal through an ancient shaft",
      "Human ruin seed cataloguer negotiates access to an overgrown burial garden"
    ],
    "sinister": [
      "Halfling ruin inscription broker forges escape directions to lead rivals into captivity",
      "Elf dungeon mirror polisher trades stolen reflections to a hidden patron",
      "Goblin ruin salvage appraiser sells binding ownership marks on living guardians",
      "Human dungeon incense merchant secretly feeds a memory-eating shrine"
    ]
  }
}
```

## Draft records

GM spoilers: Thalen’s magical memory theft is deliberately sinister; captured memories can be returned through the beads. Familiar public-domain ancestries; no proprietary setting lore.

```json
[
  {
    "id": "kordra-knotscale",
    "slug": "kordra-knotscale",
    "name": "Kordra Knotscale",
    "ancestry": "Orc",
    "role": "Ruin rope measurer",
    "group": "townsfolk",
    "subtitle": "The landing beyond the last measure",
    "summary": "Kordra measures and accounts for the ropes used by crews exploring an ancient dungeon, greeting interruptions with distracted professionalism. Her tally shows that the expedition’s longest rope cannot reach the landing marked on its copied map.",
    "tableNote": "Keep counting wooden measure pegs, raise one finger for silence and finish the count before answering. Say, “One moment. The rope will not grow because you are in a hurry.” She is initially indifferent, busy and matter-of-fact.",
    "personality": "Initially indifferent to titles and adventure stories; patient with careful questions, exact about shared equipment and dryly amused by confident guesses.",
    "motivations": "Get the expedition into the lower halls with an honest equipment plan, and keep an attractive map from becoming a promise nobody can safely fulfill.",
    "adventureHook": "Kordra asks the party to delay a descent after comparing the expedition’s rope tally with a copied dungeon plan. The rope is sound but too short, and the plan’s marked landing was a temporary work platform removed years ago. An older floor sketch shows a service stair behind the former guardroom instead. The party can compare that sketch with surviving wall marks, ask the crew who copied the newer plan or explore the stair approach with Kordra before anyone commits to the shaft. A survey team using the guardroom as a work space will clear its stacked drawing boards if the party helps move them to a dry alcove. If the stair is impassable, Kordra accepts postponing the lower survey and borrowing properly measured equipment from a later expedition. Correcting the shared map and agreeing a usable approach earn her help accounting for equipment recovered elsewhere in the ruins.",
    "locationIds": [
      "guardroom",
      "servants-passage",
      "forgotten-storeroom"
    ],
    "locationFit": [
      "Ancient dungeon survey camps",
      "Ruined service stair approaches",
      "Excavation equipment alcoves"
    ],
    "roleCategoryIds": [
      "workers-services"
    ],
    "locationFitCategoryIds": [
      "dungeons-ruins"
    ],
    "tags": [
      "quest-giver"
    ],
    "imageAlt": "Indifferent adult female orc ruin rope measurer with slate-olive skin, brown eyes, short lower tusks and dark hair in two practical braids, wearing a muted blue wool work coat and leather shoulder harness and holding a coiled rope and wooden measure pegs in an ancient dungeon survey alcove.",
    "portraitKey": "kordra-knotscale",
    "portraitFit": "contain",
    "image": "images/characters/kordra-knotscale.webp",
    "tokenImage": "images/tokens/kordra-knotscale-token.webp",
    "publishedAt": "2026-12-13T22:00:01-05:00"
  },
  {
    "id": "thalen-ashcenser",
    "slug": "thalen-ashcenser",
    "name": "Thalen Ashcenser",
    "ancestry": "Human",
    "role": "Dungeon incense merchant",
    "group": "townsfolk",
    "subtitle": "Directions bought with someone else’s way home",
    "summary": "Thalen sells incense beside a shrine deep in an ancient dungeon, answering visitors with suspicious, cutting remarks. He secretly feeds their recent route memories to the shrine in return for directions toward a hidden treasure vault.",
    "tableNote": "Draw the censer closer, look visitors over and answer a simple question as though it were an accusation. Say, “If you distrust my stock, keep your coins and stop wasting my air.” He is initially hostile, defensive and mocking.",
    "personality": "Initially hostile toward scrutiny and interruptions; proud of his stock, quick to notice uncertainty and willing to rob other people of their bearings for a private advantage.",
    "motivations": "Locate a sealed treasure vault by paying an ancient shrine with memories taken from dungeon visitors. He knows his customers may lose their way, but values the shrine’s answers above their return journeys.",
    "adventureHook": "An adult explorer asks the party for help after buying Thalen’s incense and forgetting the last hour of the route back to camp. GM secret: smoke offered in the shrine’s stone bowl draws a nearby visitor’s recent route memory into a black glass bead; the shrine then gives Thalen one spoken clue toward its hidden vault. He advertises the offering as a harmless custom and keeps the beads in a divided cedar box. Covering the bowl stops further theft. Holding a bead lets its original owner recognize and recover the missing memory, leaving the bead clear; labels on the box record the crews he served. The party can compare willing customers’ accounts, inspect the bowl during a demonstration or secure the box before another crew arrives. Thalen offers his collected vault clues for silence, but the affected explorers still need their memories restored and a checked route home. Recovering the beads, warning later crews and exposing the false custom stop his immediate trade without requiring anyone else to make an offering.",
    "locationIds": [
      "ritual-chamber",
      "burial-vault",
      "ruined-archive"
    ],
    "locationFit": [
      "Ancient dungeon shrine chambers",
      "Ruined underground pilgrimage halls",
      "Abandoned vault antechambers"
    ],
    "roleCategoryIds": [
      "merchants-crafters",
      "scholars-magic",
      "underworld"
    ],
    "locationFitCategoryIds": [
      "dungeons-ruins"
    ],
    "tags": [
      "antagonist",
      "merchant"
    ],
    "imageAlt": "Hostile adult male human dungeon incense merchant with deep brown skin, narrow gray eyes, close-cropped graying black hair and a short trimmed beard, wearing a burnt-ochre wool robe and charcoal scarf and holding an unlit bronze censer beside an ancient stone shrine.",
    "portraitKey": "thalen-ashcenser",
    "portraitFit": "contain",
    "image": "images/characters/thalen-ashcenser.webp",
    "tokenImage": "images/tokens/thalen-ashcenser-token.webp",
    "publishedAt": "2026-12-13T22:00:00-05:00"
  }
]
```

## Content review before JSON integration

Independent contributor content_review30 approved the final drafts: “Kordra’s map-and-equipment mismatch differs from rotten-rope fraud. Thalen’s route-memory exchange differs from Nethrisa’s staged visions and includes clear restoration and intervention options. Both fit Ancient Dungeon Ruins with consistent Indifferent/Hostile demeanors. Names/IDs, supported fields, classifications, tags, published locations and originality against 162 records pass. Markdown and JSON match. No required corrections.”

## Artwork creation

Built-in generation used Garran Vey as style reference. Both initial portraits met identity, style and complete-head framing requirements and their exported960px versions were visually reviewed before token generation. No image iterations were required. Each token used its final native portrait plus approved Brakka frame and site dragon references. Four native1254px lossless sources retained in project/npc-packs/sources/nightly-2026-12-13/. No placeholders, enlarged thumbnails or repeatedly compressed source artwork.

```json
{
  "portraits": {
    "kordra-knotscale": "generated_images/exec-6db03fcf-c262-4144-9299-2759bb5525ba.png",
    "thalen-ashcenser": "generated_images/exec-f111142e-1477-44a5-92c8-f13d15c2f4b3.png"
  },
  "tokens": {
    "kordra-knotscale": "generated_images/exec-238364fc-ba33-4861-8a53-ff2428ca152a.png",
    "thalen-ashcenser": "generated_images/exec-d5458c46-eec1-44c3-8a67-31bc08cf48d0.png"
  },
  "portraitPrompts": {
    "kordra-knotscale": "Use case: stylized-concept. Create one standalone square NPC Beta fantasy illustration. Image1 Garran Vey is STYLE ONLY. Subject Kordra Knotscale, adult female orc ruin rope measurer. Slate-olive skin, brown eyes, SHORT lower tusks, dark hair in two practical braids; no beard. Muted blue wool work coat and leather shoulder harness, medieval work clothes. Indifferent busy professional expression: neutral mouth, focused distracted eyes, no scowl or smile. Holds a coiled rope and several wooden measure pegs BELOW her face. Secondary softly focused backdrop: ancient dungeon survey alcove, weathered stone blocks and a faint old service stair, warm lantern light, no other people. Match expressive ink contours, selective crosshatching, rich gouache colour, clear graphic shadow shapes, believable anatomy. WIDER waist-up composition, BOTH shoulders, whole head, hair/braids, ears and hands completely inside square. Topmost hair point at20% down from top: leave TOP FIFTH clear backdrop above her head, face upper-middle. Sharp full-size painted/ink artwork, opaque edge-to-edge background. No tight closeup/cropped head, photo pores/lens textures, exaggerated cartoon, labels, text, frames, watermark, montage or extra characters.",
    "thalen-ashcenser": "Use case: stylized-concept. Create one standalone square NPC Beta fantasy illustration. Image1 Garran Vey is STYLE ONLY, not identity. Subject Thalen Ashcenser, adult male human dungeon incense merchant in late middle age. Deep brown skin, narrow gray eyes, close-cropped graying black hair, short trimmed beard. Burnt-ochre wool robe and charcoal scarf, grounded medieval clothes. Hostile initial demeanor: defensive suspicious gaze and tight dismissive mouth, not attacking. Holds an UNLIT bronze censer below his face. Secondary softly focused backdrop: ancient dungeon stone shrine, carved stone bowl, dim lantern illumination, no other people, no visible smoke. Match expressive ink contours, selective crosshatching, rich gouache colour and clear graphic shadows with believable anatomy. WIDER waist-up, BOTH shoulders and hands inside square; entire head/hair/ears/beard intact. Highest hair point20% below top, TOP FIFTH clear backdrop above head, face upper-middle. Sharp full-size ink/painted fantasy art, opaque background. No tight closeup, cropped head, photorealism/skin pores/camera texture, exaggerated cartoon, text, labels, frame, watermark, montage or extra characters."
  },
  "tokenPrompts": {
    "kordra-knotscale": "Use case: identity-preserve. Create one circular virtual tabletop token of Kordra Knotscale, indifferent adult female orc with slate-olive skin, brown eyes, short lower tusks, dark practical braids, muted blue work coat and leather harness. Image1 FINAL PORTRAIT is the exact identity reference: preserve recognizable face, expression, hair, ears, clothing and sharp Ink and colour style. Image2 approved Brakka token is FRAME/LAYOUT reference: restrained antique brass/burgundy/charcoal circular border, three small diamond accents and subtle bottom medallion. Image3 site logo provides DRAGON HEAD ONLY for medallion. Center readable head and upper chest; all hair, ears, braids/beard and tusks entirely inside circle. Whole border fully inside square with transparent safety margin. Subdued interior backdrop, genuinely TRANSPARENT exterior, no exterior shadow/scenery. Only SMALL red dragon head in bottom medallion; no letters, nameplate, NPC Beta text, watermark or prop. Preserve expressive ink contours, selective crosshatching and rich gouache/graphic shadows, not photographic. Sharp face at280px.",
    "thalen-ashcenser": "Use case: identity-preserve. Create one circular virtual tabletop token of Thalen Ashcenser, hostile adult male human with deep brown skin, narrow gray eyes, short graying black hair and trimmed beard, burnt-ochre robe and charcoal scarf. Image1 FINAL PORTRAIT is the exact identity reference: preserve recognizable face, expression, hair, ears, clothing and sharp Ink and colour style. Image2 approved Brakka token is FRAME/LAYOUT reference: restrained antique brass/burgundy/charcoal circular border, three small diamond accents and subtle bottom medallion. Image3 site logo provides DRAGON HEAD ONLY for medallion. Center readable head and upper chest; all hair, ears, braids/beard and tusks entirely inside circle. Whole border fully inside square with transparent safety margin. Subdued interior backdrop, genuinely TRANSPARENT exterior, no exterior shadow/scenery. Only SMALL red dragon head in bottom medallion; no letters, nameplate, NPC Beta text, watermark or prop. Preserve expressive ink contours, selective crosshatching and rich gouache/graphic shadows, not photographic. Sharp face at280px."
  }
}
```

## Local validation

- Exactly 164 unique public records and stable slugs; all 162 prior records preserved exactly. New release timestamps sort deterministically first under Most Recent.
- Valid nonempty role/location classifications and published location references; exactly one shared full-resolution portrait mapping per new NPC.
- Generated all 164 permanent pages and deterministic --check passed; only the two new pages, directory and sitemap differ from main outputs.
- Public-page DOM, token DOM, Saved/search/combined-filter, role-category and location-fit-category DOM suites pass; portrait-map JavaScript syntax passes.
- Existing published assets were downloaded and verified against current main Git blob hashes. No asset substitutes, enlarged thumbnails or placeholders.
- Local Chromium unavailable. Required PR CI supplies native 375/1440 layouts, uncropped full-size card portraits, token download bytes/names and cross-tab Sessions before merge. Production and actual live response verification follow authorized merge.
- Visually inspected full-size sharp portraits with complete heads, hair, shoulders and clear headroom; both matching tokens read at 280px and70px, with complete approved frame and subtle dragon-only emblem.
- Exactly 15 intended changed files; no UI/storage changes or unrelated edits.

| NPC | Portrait bytes (960px opaque, q75/m6) | Token bytes (280px RGBA, q80/m6) | Lossless portrait source bytes (1254px) | Lossless token source bytes (1254px) |
| --- | ---: | ---: | ---: | ---: |
| Kordra Knotscale | 195038 | 24438 | 2317122 | 1868578 |
| Thalen Ashcenser | 158724 | 23568 | 2098456 | 1741184 |

All files decode as WebP. Token alpha ranges0–255 with every edge/corner transparent. Native source files use VP8L lossless compression. Kordra’s portrait is slightly above the advisory size target while retaining standard quality75 and visible detail.
