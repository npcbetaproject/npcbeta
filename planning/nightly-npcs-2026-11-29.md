# Nightly NPCs — November 29, 2026

Sunday America/Toronto; area: Ancient Dungeon Ruins. Fresh main `3313a18d8ea20412894ef352e48a03029f7c0581`. No date branch/PR or published batch; 134 records inspected. Exactly two NPCs; merge and publication explicitly authorized.

## Selected concepts

- Pennel Dustwick — Friendly halfling excavation lamp keeper; Ancient Dungeon Ruins: finds a missing oil crate before a survey crew enters the lower halls. Varied non-sinister professional.
- Sella Gloamvein — Hostile elf ruin expedition medic, sinister; Ancient Dungeon Ruins: steals and withholds a needed remedy to extort a stranded expedition.

Separate four-option concept pools and independent equal-probability demeanor draws used secrets.choice; no rerolls. Initial attitude is separate from morality. Sunday has no monster or expanded villain requirement. Halfling and elf are recognizable public-domain fantasy ancestries. Roles and hooks compared against inventory and recent batches; Pennel maintains expedition lighting rather than town lamps, and Sella’s stolen counter-charm ransom differs from prior schemes.

## Draft for independent review

GM spoilers: the oil was relocated rather than stolen; red satchel contains stolen counter-charm; packing/inventory records establish the theft. All crew members are adults. The stone-dust curse and prepared counter-charm are fictional, with no real treatment instructions. Drafts reviewed before JSON index integration.

```json
[
  {
    "id": "pennel-dustwick",
    "slug": "pennel-dustwick",
    "name": "Pennel Dustwick",
    "ancestry": "Halfling",
    "role": "Excavation lamp keeper",
    "group": "townsfolk",
    "subtitle": "Light for the lower survey halls",
    "summary": "Pennel tends the lamps used by a survey crew working through ancient dungeon ruins and welcomes newcomers with cheerful practical advice. An oil crate has gone missing just before the crew’s planned descent into the lower halls.",
    "tableNote": "Offer to check a visitor’s lamp, ask about their journey and explain one useful habit with delighted enthusiasm. Say, “Welcome down! Put your lamp here and tell me where you are headed. We will see you properly lit.” He is initially friendly, helpful and talkative.",
    "personality": "Initially friendly and eager to help; proud of reliable equipment, generous with newcomers and inclined to turn a simple inspection into a lively conversation.",
    "motivations": "Keep the survey crew properly equipped, find the missing oil without blaming someone unfairly and earn enough steady work to maintain a small workshop of his own.",
    "adventureHook": "Pennel asks the party to trace a crate marked with his lamp symbol before the crew enters the lower dungeon halls. Its delivery tally lists the old storeroom, but a porter remembers moving supplies away from a leaking ceiling toward a dry guardroom. The party can follow that route, compare the crew’s tallies or arrange to postpone the survey while Pennel checks the remaining lamps. The crate is intact behind stacked survey poles; nobody has stolen it. Recovering it and agreeing on clearer storage marks earns a welcoming expedition contact and help maintaining ordinary lamps.",
    "locationIds": [
      "forgotten-storeroom",
      "guardroom",
      "cistern-chamber"
    ],
    "locationFit": [
      "Ancient dungeon survey camps",
      "Ruined storeroom supply benches",
      "Lower-hall expedition staging areas"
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
    "imageAlt": "Smiling adult halfling excavation lamp keeper with warm reddish-brown skin, brown eyes and short black curls, wearing an ochre work vest over a dark blue shirt and holding a small hooded lantern below his face in an ancient stone dungeon supply alcove.",
    "portraitKey": "pennel-dustwick",
    "portraitFit": "contain",
    "image": "images/characters/pennel-dustwick.webp",
    "tokenImage": "images/tokens/pennel-dustwick-token.webp",
    "publishedAt": "2026-11-29T22:00:01-05:00"
  },
  {
    "id": "sella-gloamvein",
    "slug": "sella-gloamvein",
    "name": "Sella Gloamvein",
    "ancestry": "Elf",
    "role": "Ruin expedition medic",
    "group": "townsfolk",
    "subtitle": "A stolen remedy with a ransom price",
    "summary": "Sella works as a medic for expeditions entering ancient dungeon ruins and mocks anyone who questions her fees. She has stolen a prepared remedy for a dungeon curse and demands an expedition’s recovered treasure before returning it to the afflicted crew.",
    "tableNote": "Rest a hand on your closed satchel, dismiss objections with a short laugh and repeat the price. Say, “You found the treasure. You can find my fee. Until then, keep your hands off my bag.” She is initially hostile, arrogant and openly contemptuous.",
    "personality": "Initially hostile and mocking; capable of careful medical work but willing to exploit people who depend on it, and quick to call deliberate cruelty a professional entitlement.",
    "motivations": "Take the expedition’s best finds without sharing its risks and finance a private practice through the ransom. She knows the remedy belongs to the crew and that withholding it prolongs their suffering.",
    "adventureHook": "An expedition porter asks the party to recover the crew’s remedy after enchanted dust in the lower ruins begins turning their hands to stone. GM secret: Sella removed the prepared counter-charm from the communal supply chest and hid it in her red satchel, then claimed the chest arrived empty. A signed packing list and the porter’s earlier inventory contradict her account. The party can secure the satchel, confront her with witnesses or bargain for the remedy while arranging help for the crew. Its sealed containers carry the expedition healer’s instructions; the party need not invent a treatment. Sella offers to surrender it if her theft is kept quiet, but returning the crew’s property and preserving the records can stop the extortion and prevent her repeating it with another expedition.",
    "locationIds": [
      "ritual-chamber",
      "forgotten-storeroom",
      "dungeon-prison-cells"
    ],
    "locationFit": [
      "Ancient dungeon expedition infirmaries",
      "Ruined ritual-hall survey camps",
      "Lower-ruin supply stations"
    ],
    "roleCategoryIds": [
      "faith-healing",
      "underworld"
    ],
    "locationFitCategoryIds": [
      "dungeons-ruins"
    ],
    "tags": [
      "antagonist"
    ],
    "imageAlt": "Scornful adult elf ruin expedition medic with pale olive skin, green eyes, pointed ears and ash-gray hair in a compact braid, wearing a dark teal coat and cream collar with a red leather medical satchel in an ancient dungeon camp.",
    "portraitKey": "sella-gloamvein",
    "portraitFit": "contain",
    "image": "images/characters/sella-gloamvein.webp",
    "tokenImage": "images/tokens/sella-gloamvein-token.webp",
    "publishedAt": "2026-11-29T22:00:00-05:00"
  }
]
```

## Independent content review

Another contributor approved both complete drafts before integration: originality against134 records, names/IDs, supported fields, classifications, tags, published references, Ancient Dungeon Ruins setting, demeanor consistency, spoiler handling and Markdown/JSON match passed. No corrections required. Pennel is honest and Friendly; Sella is Hostile and deliberately sinister with evidence/recovery options.

## Artwork and prompts

Built-in image generation produced both painted portraits with Garran Vey style reference. Sella received one targeted headroom correction before token creation. Each token uses its final portrait for identity, Brakka for the frame and site logo for the dragon-only emblem. Full-resolution lossless sources retained in `project/npc-packs/sources/nightly-2026-11-29/`.

```json
[{"id":"pennel-dustwick","portrait":"Create one square NPC Beta fantasy RPG painted portrait. Reference is Garran Vey for Ink and colour STYLE ONLY, not his identity. Subject: Pennel Dustwick, adult male halfling excavation lamp keeper, short compact build, warm reddish-brown skin, brown eyes, short black curls, rounded ears, clean shaven. Ochre work vest over dark blue linen shirt, simple leather belt. Friendly welcoming smile and open helpful posture; holds a small medieval hooded oil lantern BELOW face at waist level. Setting: ancient dungeon supply alcove, softly secondary old stone arches, plain oil crate, survey poles and warm lamplight, no other people. Expressive ink contours, selective crosshatching, rich gouache colour, graphic shadows, believable anatomy and medieval clothing. Painted illustration, no photographic pores/camera effects or exaggerated cartoon. Centered waist-up BOTH shoulders, complete head/hair/ears. HIGHEST hair point at20 percent DOWN from top, broad background band above entire head; character occupies lower80percent; face upper-middle, props below. Square full-resolution opaque artwork, no cropping/stretching. No text, frames, labels, watermark, montage or extra characters.","headroomCorrection":null,"token":"Create circular tabletop RPG token. Image1 exact identity/style: Pennel Dustwick, adult male halfling lamp keeper, warm reddish-brown skin, brown eyes, short black curls, rounded ears, clean-shaven, ochre vest over dark blue shirt. Preserve exact face and FRIENDLY welcoming smile. Image2 approved Brakka frame: thin antique brass/burgundy/charcoal circular rim, three tiny diamond ornaments top/left/right and small bottom medallion. Image3 ONLY dragon-head emblem for bottom medallion, no lettering. Ink and colour painted style, ink contours/crosshatching/rich gouache/graphic shadows. Head and upper chest; COMPLETE curls, ears and chin inside rim with breathing room. Subdued stone alcove background inside circle only. Full border inside square with narrow transparent safety margin. True alpha exterior; no exterior shadow, text, label, nameplate or extra people. Sharp high-resolution source for280x280 token, readable face at70px."},{"id":"sella-gloamvein","portrait":"Create one square NPC Beta fantasy RPG painted portrait. Reference is Garran Vey for Ink and colour STYLE ONLY, not identity. Subject: Sella Gloamvein, adult female elf ruin expedition medic, pale olive skin, sharp green eyes, pointed ears and ash-gray hair in a compact braid. Dark teal medieval wool coat, cream linen collar, closed red leather medical satchel with bronze clasp held BELOW her face. Hostile initial expression: arrogant mocking sneer, narrowed eyes, raised eyebrow, no welcoming smile; guarded posture with hand on satchel. Setting: ancient dungeon expedition infirmary alcove, softly secondary ruined stone arch, folded blankets, plain ceramic supplies and a warm lamp, no people or patients. Expressive ink contours, selective crosshatching, rich gouache colour, clear graphic shadows, believable anatomy and grounded medieval clothes. Painted fantasy illustration, no photographic skin/camera effects or exaggerated cartoon. Centered waist-up BOTH shoulders, complete head/braid/both ears. HIGHEST hair point at20percent DOWN from top, broad band of stone background ABOVE whole head; character occupies lower80percent; face upper-middle, satchel below. Square full-resolution opaque artwork, no cropping/stretching. No text, frames, labels, watermark, montage, medical symbols, modern equipment, wounds or extra characters.","headroomCorrection":"Identity-preserving headroom correction ONLY. Zoom this exact finished portrait out slightly so highest hair point is20percent down from top with generous stone background above the full head. Naturally extend the same dungeon background. Preserve EXACT face, elf identity, pale olive skin, green eyes, scornful hostile expression, gray braid, ears, teal coat, cream collar, red satchel, hand anatomy, palette and ink/gouache painted style. Square composition, both shoulders visible, props below face. No redesign, new people, text or frames.","token":"Create circular tabletop RPG token. Image1 exact final identity/style: Sella Gloamvein, adult female elf medic, pale olive skin, green eyes, pointed ears, ash-gray compact braid, dark teal coat, cream collar. Preserve exact face and HOSTILE arrogant mocking expression, narrowed eyes and raised chin, no welcoming smile. Image2 approved Brakka frame: thin antique brass/burgundy/charcoal circular rim, three tiny diamond ornaments top/left/right and small bottom medallion. Image3 ONLY dragon-head emblem for bottom medallion, no lettering. Ink and colour painted style, ink contours/crosshatching/rich gouache/graphic shadows. Head and upper chest; COMPLETE hair, braid, both ears and chin inside rim with breathing room. Subdued dungeon alcove background inside circle only. Full border inside square with narrow transparent safety margin. True alpha exterior; no exterior shadow, text, label, nameplate or extra people. Sharp high-resolution source for280x280 token, readable face at70px."}]
```

## Validation before PR

PASS: 136 unique records/slugs; all134 old records exact; valid references/classifications; one mapping per new NPC; page build/check, public-page DOM, token DOM, Saved/role/location-fit DOM and JS syntax checks. The token suite initially found prior token files missing from the restored scratch checkout; original GitHub bytes were restored and SHA-verified, and the suite then passed. No placeholders or old asset changes.

Full-size exports and70px token previews visually inspected: sharp faces, intact heads/ears/braid, portrait headroom, complete frame and dragon-only emblem. Portraits opaque960x960 RGB WebP quality75/method6; tokens280x280 RGBA quality80/method6, alpha0–255 and transparent corners/edge midpoints. Pennel portrait176,482 bytes/token25,764 bytes; Sella portrait193,432 bytes/token26,702 bytes. Four1254x1254 lossless VP8L sources: Pennel portrait2,323,536/token1,829,532 bytes; Sella portrait2,387,178/token1,888,434 bytes.

Local Chromium unavailable; required native375/1440 cards/profiles, Session and actual download checks will run in existing PR CI before merge. Production/live verification pending; final results to be recorded on PR. Shared UI/storage unchanged.
