# Nightly NPCs — December 5, 2026

Saturday; area: Wilderness Outposts. Fresh main89658b1c1a72d295b06bcc6d913584663f25780d. No date branch/PR or published pair existed;146-record inventory inspected. Exactly two entries: one varied non-sinister professional and one deliberately sinister NPC. Publication authorized.

## Selected concepts

- Hedra Frostpail — Friendly dwarf outpost ice cutter; Wilderness Outposts: finds a carved message inside delivered lake ice and asks the party to trace its sender before the undisturbed evidence melts. Varied honest professional.
- Marrava Thorncage — Hostile elf outpost cage maker, sinister; Wilderness Outposts: concealed enchanted cages capture speaking woodland birds for a collector who trades route secrets.

Independent secrets.choice draws from separate four-option pools, independent equal-probability3demeanor draws, no rerolls. Public-domain dwarf/elf archetypes with original names/content; no proprietary lore/stat blocks.146 existing names/IDs/professions and recent hooks inspected. New message provenance/ordinary sledge loan and concealed speaking-bird captivity differ from recent camp-boundary negotiation, insect sabotage, memory theft and outpost spirit tokens. No new location pages or broken links.

## Draft for independent review

GM spoilers: message sender/hand-sledge request, speaking-bird captivity, silencing latches, collector and intended raider trade. All workers/trappers are adults. No graphic harm. Hedra copies the words and accepts postponement; thaw threatens provenance rather than erasing the wooden message. Birds can be freed without revealing private routes. Public JSON unchanged pending contributor review.

```json
[
  {
    "id": "hedra-frostpail",
    "slug": "hedra-frostpail",
    "name": "Hedra Frostpail",
    "ancestry": "Dwarf",
    "role": "Outpost ice cutter",
    "group": "townsfolk",
    "subtitle": "A message inside the lake ice",
    "summary": "Hedra cuts and delivers lake ice to a wilderness outpost, greeting visitors with cheerful offers of help. A carved wooden message has appeared inside a clear block, and she wants its sender traced while the undisturbed ice still shows how it arrived.",
    "tableNote": "Wave visitors closer, offer a dry seat and talk through what you noticed with eager curiosity. Say, “Come look! I’ve copied the words, but you should see where they sit in the ice.” She is initially friendly, warm and talkative.",
    "personality": "Initially friendly and quick to share discoveries; observant about her work, patient with uncertainty and careful to distinguish a clue from a conclusion.",
    "motivations": "Find the message’s sender, keep a useful outpost favor from being overlooked and finish her deliveries without losing the evidence to the thaw.",
    "adventureHook": "Hedra asks the party to witness a message slat enclosed in an ice block before it melts and its undisturbed position can no longer be checked. The slat asks for the outpost’s spare hand-sledge at the west hunter’s cabin and bears a three-notch pine mark. Hedra has copied its wording and remembers cutting this block near the cabin’s inlet. The party can ask the stores keeper who uses that mark, compare it with trail signs or visit the cabin with an outpost guide. Its sender is an adult trapper whose returning crew cannot carry their packed blankets without the borrowed sledge; they left the slat in a shallow inlet that froze over before Hedra’s crew reached it. The party can arrange the loan, bring help or carry back a clearer request. Hedra accepts preserving notes and postponing the visit rather than sending anyone across unsafe ice, and offers ice-house shelter and introductions in thanks.",
    "locationIds": [
      "hunters-cabin",
      "forest-clearing",
      "campsite-with-fire"
    ],
    "locationFit": [
      "Wilderness outpost ice houses",
      "Remote lake supply landings",
      "Forest trapping cabins"
    ],
    "roleCategoryIds": [
      "workers-services"
    ],
    "locationFitCategoryIds": [
      "wilderness"
    ],
    "tags": [
      "quest-giver"
    ],
    "imageAlt": "Friendly adult dwarf ice cutter with warm brown skin, gray eyes and thick silver-brown braids, wearing a russet wool coat and cream scarf and holding wooden ice tongs beside a clear ice block at a forest outpost.",
    "portraitKey": "hedra-frostpail",
    "portraitFit": "contain",
    "image": "images/characters/hedra-frostpail.webp",
    "tokenImage": "images/tokens/hedra-frostpail-token.webp",
    "publishedAt": "2026-12-05T22:00:01-05:00"
  },
  {
    "id": "marrava-thorncage",
    "slug": "marrava-thorncage",
    "name": "Marrava Thorncage",
    "ancestry": "Elf",
    "role": "Outpost cage maker",
    "group": "townsfolk",
    "subtitle": "Quiet cages, stolen woodland voices",
    "summary": "Marrava builds transport cages at a wilderness outpost and treats curious visitors as intruders. She conceals enchanted traps in the woods to capture speaking birds for a collector who buys their knowledge of hidden routes.",
    "tableNote": "Keep a hand on a covered cage, inspect visitors without offering a seat and demand to know what they want. Say, “The workshop is private. Buy a cage or leave it alone.” She is initially hostile, defensive and suspicious.",
    "personality": "Initially hostile toward questions and mocking about concern for the birds; precise in her craft and willing to turn another creature’s trust into saleable property.",
    "motivations": "Earn enough from the collector to buy a permanent workshop and leave outpost commissions behind. She knowingly supplies captives whose route knowledge can be sold to raiders.",
    "adventureHook": "An outpost scout asks the party to investigate after a speaking thrush who once warned crews about flooded paths disappears near Marrava’s new trail cages. GM secret: the cages silence their captives while their brass latches are closed; she keeps the captured birds beneath plain cloth covers in her workshop until the collector’s next pickup. Their plaited willow supports match offcuts beside her bench, and a packing list names the collector’s meeting place. The party can trace the supports, watch the pickup or ask a willing woodland bird to identify the missing companions. Opening each latch ends its silencing charm and lets the birds speak and leave; a watcher should first confirm a safe place for their release. The captives can describe the traps without disclosing the routes the collector wants. Marrava offers the buyer’s location in exchange for keeping her capture trade quiet, but freeing the birds, securing the list and warning outpost crews can expose the trade and its intended use by raiders.",
    "locationIds": [
      "hunters-cabin",
      "forest-clearing",
      "abandoned-logging-camp"
    ],
    "locationFit": [
      "Wilderness outpost workshops",
      "Woodland trap clearings",
      "Remote collector camps"
    ],
    "roleCategoryIds": [
      "merchants-crafters",
      "underworld"
    ],
    "locationFitCategoryIds": [
      "wilderness"
    ],
    "tags": [
      "antagonist"
    ],
    "imageAlt": "Hostile adult elf cage maker with pale olive skin, hazel eyes, long pointed ears and straight dark auburn hair tied low, wearing a moss-green work tunic and charcoal apron beside a cloth-covered willow cage in a forest outpost workshop.",
    "portraitKey": "marrava-thorncage",
    "portraitFit": "contain",
    "image": "images/characters/marrava-thorncage.webp",
    "tokenImage": "images/tokens/marrava-thorncage-token.webp",
    "publishedAt": "2026-12-05T22:00:00-05:00"
  }
]
```

## Contributor review

Independent contributor content_review30 approved before JSON integration. Both fit Wilderness Outposts with distinct actionable hooks. Hedra’s wooden message survives thaw, copied notes/postponement remain valid; Marrava’s captives retain agency and can be freed without disclosing private routes. Friendly Hedra remains honest; Hostile Marrava is sinister. Names/IDs, fields, classifications, tags, published locations, originality and ancestry treatment pass. Markdown/JSON match; no required corrections.

## Artwork and prompts

Built-in image generation with approved Garran style reference, Brakka frame and dragon-only emblem. Hedra identity-preserving reframe adds headroom. Both final portraits/tokens retain identity, clothing and demeanor. Four full1254-square lossless source WebPs retained under project/npc-packs/sources/nightly-2026-12-05/. Final960 opaque portraits quality75/method6 and280 true-alpha tokens quality80/method6 exported from full sources, no enlarged thumbnails.

```json
{
  "portraitprompt:hedra-frostpail": "Create one standalone square NPC Beta painted fantasy portrait of Hedra Frostpail, adult female DWARF outpost ice cutter, sturdy compact build, warm brown skin, gray eyes, thick silver-brown hair in two practical braids, no hat. FRIENDLY warm helpful smile, eager curious gaze. Russet medieval wool coat and cream scarf, grounded working clothes. Holds simple wooden ice tongs BELOW face beside a clear ice block on a bench; no readable message in ice. Remote forest outpost ice house with timber beams, stacked ice and distant pines, soft secondary background, no other people. Supplied Garran portrait STYLE ONLY: expressive ink contours, selective crosshatching, rich gouache colour and graphic shadows, believable anatomy, crisp painted fantasy RPG art. Avoid photographic skin pores/camera textures, cartoon exaggeration. IMPORTANT wide centered waist-up composition: both shoulders and complete head/braids/ears visible, highest hair ONE FIFTH down square canvas,20% clear background above, face upper-middle and tools low. Sharp original opaque square artwork for960px export. No tight closeup/cropped hair, text, labels, frames, watermarks or extra characters.",
  "reframeprompt:hedra-frostpail": "Use case: identity-preserve. Slightly widen this exact Hedra portrait to add natural ice-house background above her entire hair: highest hair18–20% down square canvas. Preserve exact adult dwarf woman identity, warm brown skin, gray eyes, silver-brown braids, friendly smile, russet coat, cream scarf, wooden ice tongs and clear ice block, timber outpost and snowy pines. Entire head/braids/ears and both shoulders visible. Keep sharp expressive ink/gouache painted fantasy style, no photography. Change only framing with natural expanded scene, no padding. Opaque square, no text, borders, extra people or excessive zoom out.",
  "tokenprompt:hedra-frostpail": "Use case: compositing. Create one circular fantasy VTT token of Hedra from image1 preserving exact adult dwarf woman identity, warm brown skin, gray eyes, thick silver-brown braids, friendly warm smile, russet wool coat and cream scarf. Sharp painted expressive ink-and-gouache style. Head and upper chest with COMPLETE hair/braids/ears safely inside circle with breathing room, face readable at70px. Image2 exact approved Brakka frame: restrained thin antique brass rings, burgundy/charcoal accents, three little diamonds top/left/right and small round bottom medallion. Image3 supplies ONLY red dragon silhouette for subtle emblem, no letters/name plaque. Subdued brown inner backdrop. Complete centered circular border with small transparent safety margin, genuinely transparent alpha outside frame. No exterior shadow/scenery, text, cropped braids/head/frame or photography.",
  "portraitprompt:marrava-thorncage": "Create one standalone square NPC Beta painted fantasy portrait of Marrava Thorncage, adult female ELF outpost cage maker. Pale olive skin, hazel eyes, LONG pointed elf ears, straight dark auburn hair tied low, no hat. HOSTILE defensive suspicious frown, cool mocking gaze, closed mouth. Moss-green medieval work tunic and charcoal apron. One hand rests on a cloth-covered willow cage below chest; simple willow offcuts and brass latch on bench. No visible captive or animal harm. Forest outpost workshop with rough timber, soft distant pines and canvas roof, background secondary, no other people. Supplied Garran image STYLE ONLY: expressive ink contours, selective crosshatching, rich gouache colour, graphic shadows, believable anatomy, sharp painted fantasy RPG art, not photographic or exaggerated cartoon. IMPORTANT wide centered waist-up: head relatively small within square, highest hair ONE FIFTH down canvas leaving20% clear background above, COMPLETE head/hair/long ears and both shoulders in frame, props below face. Opaque full-size square artwork for960px export, no tight closeup, cropped ears/head, readable writing, text, frames, watermark or other characters.",
  "tokenprompt:marrava-thorncage": "Use case: compositing. Create one circular fantasy VTT character token of Marrava from image1 preserving exact adult elf woman identity, pale olive skin, hazel eyes, LONG pointed ears, straight dark auburn hair tied low, HOSTILE defensive suspicious frown, moss-green work tunic and charcoal apron. Sharp painted expressive ink-and-gouache style. Head and upper chest with complete hair/ponytail/long ears safely inside circle and breathing room, face readable at70px. Image2 exact approved Brakka frame: restrained thin antique brass rings, burgundy/charcoal accents, small diamonds top/left/right and small round bottom medallion. Image3 supplies ONLY red dragon silhouette for subtle emblem, no letters/name plaque. Subdued brown inner background, genuinely transparent alpha outside complete circular border, small transparent safety margin. No exterior shadow/scenery, text, cropped ears/head/frame or photography."
}

```

## Final asset and integration validation

Both final 960×960 opaque RGB WebP portraits and 280×280 RGBA WebP tokens decode successfully. Portrait exports use quality 75/method 6; tokens use quality 80/method 6. Every token exterior edge and corner is fully transparent. Full 1254×1254 lossless artwork sources are retained. Final full-size portraits, tokens, and 70-pixel token previews were visually inspected: complete heads and ears, generous portrait headroom, matching identities, readable expressions, circular Brakka-style frames, and subtle dragon-only emblems.

| NPC | Portrait bytes | Token bytes | Lossless portrait bytes | Lossless token bytes |
| --- | ---: | ---: | ---: | ---: |
| Hedra Frostpail | 216678 | 25390 | 2459330 | 1814208 |
| Marrava Thorncage | 179806 | 22614 | 2299516 | 1716556 |

Hedra's detailed winter artwork exceeds the approximate portrait size target while retaining the required encoding and sharp full-size detail; the target is not a hard cap.

Validation passed: generated permanent pages build and check (148 NPCs); public NPC page tests; token DOM tests; Saved filters; occupational role categories; location-fit categories; portrait mapping JavaScript syntax; unique IDs/slugs; valid published location references and classifications; exactly one portrait mapping per addition; all 146 previous records preserved byte-for-byte in parsed data; exactly 15 intended changed files. No storage or shared UI behavior changes.

Local Chromium is unavailable. Required native desktop/mobile card, profile, token download, and Session checks will run in the existing PR CI before merge. Production deployment and actual live records, pages, mappings, directory, sitemap, and image responses must be verified after merge.
