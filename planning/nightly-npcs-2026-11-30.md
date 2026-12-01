# Nightly NPCs — November 30, 2026

Monday America/Toronto; area: Taverns and Taprooms. Fresh main `bc672dbecd9124a960aed64fe245c0d822dde4a3`. No date branch/PR or published batch; 136 records inspected. Exactly two NPCs; merge/publication authorized.

## Selected concepts

- Tikka Bottlefern — Hostile goblin bottle collector; Taverns and Taprooms: needs a misplaced returnable-bottle crate released before the cart leaves. Varied non-sinister professional.
- Ulvren Blackchalk — Indifferent elf alehouse tally keeper, sinister developed villain; Taverns and Taprooms: forges drink debts to seize independent taverns.

Separate four-option pools and independent equal-probability demeanor draws used secrets.choice, no rerolls. Initial attitude is distinct from morality. Monday requires a developed villain: Ulvren has a tavern-network goal, loyalty-to-a-disgraced-mentor motivation, false-account scheme, server/collectors/supplier resources and a split-tally contradiction the party can expose. Tikka’s location is known; her hook concerns competing uses and negotiating collection, rather than yesterday’s missing supply search. Public-domain goblin/elf ancestries; professions and recent schemes checked against inventory.

## Draft for independent review

GM spoilers: unmatched forged charges, bribed server, supplier’s funding condition and intended tavern seizures. All workers and guests are adults. Drafts reviewed before JSON integration.

```json
[
  {
    "id": "tikka-bottlefern",
    "slug": "tikka-bottlefern",
    "name": "Tikka Bottlefern",
    "ancestry": "Goblin",
    "role": "Bottle collector",
    "group": "townsfolk",
    "subtitle": "The empties are still upstairs",
    "summary": "Tikka collects returnable bottles from taverns and challenges strangers who get in the way of her loading work. A crate set aside for her cart has been taken upstairs to serve as decoration at a private taproom gathering.",
    "tableNote": "Plant your hands on your hips, eye a visitor’s boots near the bottles and speak in sharp practical demands. Say, “Mind where you stand. Are you carrying that crate, or just blocking the door?” She is initially hostile and defensive, but accepts useful help.",
    "personality": "Initially hostile, suspicious of careless guests and quick to snap; scrupulous about counting other people’s property and unwilling to break bottles merely to hurry a job.",
    "motivations": "Return the glass intact, receive the agreed collection fee and finish before the delivery cart leaves without her load.",
    "adventureHook": "Tikka asks the party to recover her bottle crate from an upstairs tavern gathering before the delivery cart departs. The host borrowed the empties as candle holders, unaware that they were reserved for collection, and wants to keep the room lit until guests leave. The party can arrange replacement lamps with the innkeeper, negotiate a later pickup with the driver or help carry the bottles down as each table finishes. Tikka provides padded dividers and accepts a revised collection time if everyone agrees. Resolving the competing needs without broken glass earns a reliable collection contact, though her thanks stay blunt.",
    "locationIds": [
      "tavern",
      "inn",
      "courtyard"
    ],
    "locationFit": [
      "Tavern bottle-loading doors",
      "Taproom private gathering rooms",
      "Inn collection yards"
    ],
    "roleCategoryIds": [
      "workers-services"
    ],
    "locationFitCategoryIds": [
      "settlements"
    ],
    "tags": [
      "quest-giver"
    ],
    "imageAlt": "Defensive adult goblin bottle collector with moss-green skin, amber eyes, broad pointed ears and short dark curls beneath a rust-brown kerchief, wearing a patched blue work coat and holding an empty padded bottle crate in a tavern loading doorway.",
    "portraitKey": "tikka-bottlefern",
    "portraitFit": "contain",
    "image": "images/characters/tikka-bottlefern.webp",
    "tokenImage": "images/tokens/tikka-bottlefern-token.webp",
    "publishedAt": "2026-11-30T22:00:01-05:00"
  },
  {
    "id": "ulvren-blackchalk",
    "slug": "ulvren-blackchalk",
    "name": "Ulvren Blackchalk",
    "ancestry": "Elf",
    "role": "Alehouse tally keeper",
    "group": "townsfolk",
    "subtitle": "A tavern network bought with false debts",
    "summary": "Ulvren keeps drink accounts for several alehouses, answering questions with detached efficiency. He inflates those accounts and sends hired collectors to pressure independent tavern owners into surrendering their businesses.",
    "tableNote": "Continue sorting tally sticks while visitors speak, quote an amount without emphasis and treat objections as routine paperwork. Say, “The balance is recorded. Pay it or discuss a transfer of the premises.” He is initially indifferent and strictly transactional.",
    "personality": "Initially indifferent, precise and professionally bored; proud of orderly accounts, yet willing to fabricate them when another person’s independence obstructs his plans.",
    "motivations": "Control a chain of taverns and use its meeting-room income to restore the disgraced guild leader who trained him to office. Loyalty to that mentor drives him to treat independent owners as expendable, though he knows they have done nothing to deserve coercion.",
    "adventureHook": "A taproom owner asks the party for help after Ulvren’s collectors arrive with an impossible drink bill and a prepared transfer agreement. GM secret: he plans to seize three taverns before the next fair, then sell private meeting access to finance his mentor’s return to guild office. A paid server adds false charges, two hired collectors intimidate owners, and a wealthy supplier finances the transfers. His weakness is the rule that made his service trusted: every charge must match a split wooden tally, with one half held by the customer. His fabricated entries have no matching customer halves, and the supplier’s funding agreement requires that proof. The party can gather the owners’ retained tallies, secure the ledger, question the server or ask the supplier to witness a public comparison before another transfer. Ulvren offers a share in the planned network for silence, but exposing the unmatched charges can stop the immediate seizures and cost him his backer. Recovering the forged agreements and protecting the witnesses prevents him simply reopening the same scheme at another taproom.",
    "locationIds": [
      "tavern",
      "inn",
      "storeroom"
    ],
    "locationFit": [
      "Alehouse accounting tables",
      "Taproom back offices",
      "Tavern meeting rooms"
    ],
    "roleCategoryIds": [
      "workers-services",
      "underworld"
    ],
    "locationFitCategoryIds": [
      "settlements"
    ],
    "tags": [
      "antagonist"
    ],
    "imageAlt": "Detached adult elf alehouse tally keeper with deep brown skin, gray eyes, long pointed ears and black hair tied in a low knot, wearing a plum waistcoat over cream linen and holding split wooden tally sticks above a closed ledger at a taproom account table.",
    "portraitKey": "ulvren-blackchalk",
    "portraitFit": "contain",
    "image": "images/characters/ulvren-blackchalk.webp",
    "tokenImage": "images/tokens/ulvren-blackchalk-token.webp",
    "publishedAt": "2026-11-30T22:00:00-05:00"
  }
]
```

## Independent content review

Another contributor approved Tikka and requested a more original motive for Ulvren, since creditor-loss/security repeated an older entry. His purpose was changed to funding the disgraced mentor who trained him, with his tally-fraud concept, resources and split-tally weakness retained. Reviewer approved both revised complete records before index integration; originality against136 records, IDs, schema, references/classes/tags, Monday area/villain brief, demeanor consistency, spoilers and Markdown/JSON match pass.

## Artwork and prompts

Built-in image generation used Garran Vey style reference. Tikka received one targeted headroom correction before token creation. Matching tokens use finalized portraits, Brakka frame and site dragon-only emblem. Full-resolution lossless sources retained in `project/npc-packs/sources/nightly-2026-11-30/`.

```json
[{"id":"tikka-bottlefern","portrait":"Create one standalone square NPC Beta fantasy RPG painted portrait. Input image Garran Vey is Ink and colour STYLE reference ONLY, not identity. Subject: Tikka Bottlefern, adult female goblin bottle collector, moss-green skin, amber eyes, broad pointed ears, short dark curls under a rust-brown kerchief. Patched blue medieval work coat, cream shirt, practical belt. Hostile initial attitude: defensive skeptical glare, tight closed mouth, no smile, firm grounded posture. Holds an EMPTY wooden bottle crate with padded dividers BELOW face at waist; ordinary craft not weapon. Setting: tavern loading doorway, softly secondary timber taproom wall, courtyard and delivery cart, NO other people. Expressive ink contours, selective crosshatching, rich gouache colour, graphic shadows, believable anatomy and grounded medieval clothing. Painted fantasy illustration, no photographic pores/camera textures or exaggerated cartoon. Composition: centered WAIST-UP both shoulders in frame, full head/kerchief/curls/both ears. HIGHEST kerchief point20percent DOWN from top; broad clear background band above head; character occupies lower80percent; face upper-middle, crate below. Square full-resolution opaque artwork; no cropping/stretching. No text, border, labels, watermark, montage or extra characters.","headroomCorrection":"Identity-preserving headroom correction ONLY. Zoom this exact completed square portrait out slightly so highest kerchief point is20percent down from top, leaving generous doorway/sky background above full head. Naturally extend same tavern loading doorway background. Preserve EXACT female goblin face, moss-green skin, amber eyes, defensive Hostile glare, pointed ears, dark curls, rust kerchief, patched blue coat, empty padded bottle crate, hands, color palette and ink/gouache painted style. Both shoulders full, props below face. No redesign, new people, text or frame.","token":"Create circular tabletop RPG token. Image1 is exact final identity/style: Tikka Bottlefern, adult female goblin bottle collector, moss-green skin, amber eyes, broad pointed ears, dark short curls under rust-brown kerchief, patched blue coat/cream shirt. Preserve EXACT face and HOSTILE defensive skeptical closed-mouth glare, no smile. Image2 approved Brakka FRAME: restrained antique brass/burgundy/charcoal thin circular border, tiny diamonds top/left/right, small bottom medallion. Image3 ONLY dragon-head emblem for medallion, no NPC Beta lettering. Preserve painted Ink and colour style with contours/crosshatching/gouache/graphic shadows. Head and upper chest, complete kerchief/curls/both broad ears/chin INSIDE circle with breathing room, full frame inside square with narrow transparent safety margin. Subdued tavern doorway background insidecircle. True transparent alpha exterior, no exterior shadow, text, label, nameplate or otherpeople. High-resolution square source for280x280 export, readable face at70px."},{"id":"ulvren-blackchalk","portrait":"Create one standalone square NPC Beta fantasy RPG painted portrait. Input image Garran Vey is Ink and colour STYLE reference ONLY, not identity. Subject: Ulvren Blackchalk, adult male elf alehouse tally keeper, deep brown skin, gray eyes, long pointed ears, black hair tied in a low knot. Plum medieval waistcoat over cream linen, plain bronze buttons. Indifferent initial attitude: detached professionally bored expression, neutral closed mouth, eyes assessing a routine transaction, no smile or theatrical villain glare. Holds a few plain split wooden tally sticks BELOW face above a CLOSED ledger on a taproom account table. Setting: softly secondary timber alehouse back office and warm-lit taproom doorway, no other people. Expressive ink contours, selective crosshatching, rich gouache colour, clear graphic shadows, believable anatomy and medieval clothing. Painted fantasy illustration, no photographic pores/camera textures or exaggerated cartoon. Composition: centered waist-up BOTH shoulders, full head/low hair knot/both long ears inside canvas. IMPORTANT highest head point20percent DOWN from top, broad clear timber background ABOVE entire head, face upper-middle, props below. Square high-resolution opaque artwork, no cropping/stretching. No readable writing, text, frame, labels, watermark, montage or extra characters.","headroomCorrection":null,"token":"Create circular tabletop RPG token. Image1 exact final identity/style: Ulvren Blackchalk, adult male elf alehouse tally keeper, deep brown skin, gray eyes, long pointed ears, black hair low knot, plum waistcoat over cream linen. Preserve EXACT face and INDIFFERENT detached professionally bored closed-mouth expression, no smile or villain glare. Image2 approved Brakka FRAME: restrained antique brass/burgundy/charcoal thin circular border, tiny diamonds top/left/right, small bottom medallion. Image3 ONLY dragon-head emblem for medallion, no NPC Beta lettering. Preserve painted Ink and colour contours/crosshatching/gouache/graphic shadows. Head and upper chest, complete hair/knot/both ears/chin INSIDE circle with breathing room, full frame inside square with narrow transparent safety margin. Subdued timber taproom office background insidecircle. True transparent alpha exterior, no exterior shadow, text, label, nameplate or otherpeople. High-resolution square source for280x280 export, readable face at70px."}]
```

## Validation before PR

PASS:138 unique records/slugs;136 old records exact; valid classifications/published references; one portrait mapping each; page build/check, public-page DOM, token DOM, Saved/role/location-fit DOM and JS syntax checks. No shared UI/storage changes.

Full-size portrait/token exports and70px token previews visually inspected: intact heads/ears/hair/kerchief, clear headroom, sharp faces, complete frame and dragon-only emblem. Opaque960x960RGB portraits quality75/method6; transparent280x280RGBA tokens quality80/method6 with alpha0–255 and clear corners/edge midpoints. Actual bytes: Tikka portrait181,174/token27,180; Ulvren portrait189,854/token24,466. Four1254x1254 lossless VP8L sources retained: Tikka portrait2,343,648/token1,892,364; Ulvren portrait2,364,006/token1,781,434 bytes.

Local Chromium unavailable; existing PR CI must pass native375/1440 card/profile, Session and actual download checks before merge. Production/live checks pending; results will be recorded on PR.
