# Nightly NPCs — November 28, 2026

Saturday America/Toronto; area: Wilderness Outposts. Fresh main `54183116aba2bd9e30097f194d420c123f04365b`. No date branch/PR or published batch; 132 records inspected. Exactly two NPCs; merge and publication explicitly authorized.

## Selected concepts

- Marwen Stonepace — Hostile human trail keeper; Wilderness Outposts: needs a safe supply route around a damaged footbridge. Varied non-sinister professional.
- Grenna Paleclasp — Hostile orc outpost mortician, sinister; Wilderness Outposts: sells stolen burial tokens that let a collector command restless dead.

Separate four-option concept pools and independent equal-probability demeanor draws used secrets.choice. Both yielded Hostile; no rerolls. Initial attitude is separate from morality. Saturday has no monster or expanded villain requirement. Human and orc are recognizable public-domain fantasy ancestries. Distinct from recent resin tapper/paymaster and from older vampire mortuary keeper’s living-captive feeding route. No new location pages or unsupported fields.

## Draft for independent content review

GM spoilers: stolen bronze tokens, clay substitutes, keepsake box, buyer’s camp and release by return to the named grave. All workers, porters and deceased are adults; no graphic remains depicted. Restless spirits are victims with voices and a nonviolent route to release. Drafts reviewed before public index integration.

```json
[
  {
    "id": "marwen-stonepace",
    "slug": "marwen-stonepace",
    "name": "Marwen Stonepace",
    "ancestry": "Human",
    "role": "Trail keeper",
    "group": "townsfolk",
    "subtitle": "A safer way to the supply hut",
    "summary": "Marwen maintains the paths serving a remote forest outpost and treats unfamiliar travelers with open suspicion. A damaged footbridge has cut off the usual route to the supply hut, and she refuses to let anyone hurry across it.",
    "tableNote": "Fold your arms, look critically at muddy boots and interrupt boasts with a practical question. Say, “Another expert, are you? Keep off that bridge and tell me what you can actually carry.” She is initially hostile and scornful, but listens to a useful plan.",
    "personality": "Initially hostile, suspicious and bluntly dismissive of careless confidence; conscientious about her work and willing to share credit when someone proves dependable.",
    "motivations": "Keep the outpost supplied without another preventable injury, mark a usable alternate path and finish repairs before the next delivery arrives.",
    "adventureHook": "Marwen asks the party to inspect an old ridge path with her while the outpost’s porters wait beside a damaged footbridge. A fallen tree obstructs the ridge, but a narrow dry shelf leads around it and may allow smaller loads through. The party can check that passage, arrange a relay of light packs or negotiate use of a forester’s longer track. Marwen provides route markers and labor; she accepts delaying supplies rather than gambling with an unsafe crossing. Establishing a reliable route earns a capable outpost contact, though her praise remains grudging.",
    "locationIds": [
      "ravine-crossing",
      "mountain-trail",
      "hunters-cabin"
    ],
    "locationFit": [
      "Remote forest outpost paths",
      "Outpost supply footbridges",
      "Ridge-side supply huts"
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
    "imageAlt": "Stern middle-aged human trail keeper with weathered brown skin, gray eyes and cropped iron-gray hair, wearing a russet wool coat and moss-green scarf and holding wooden trail markers beside a forest outpost footbridge.",
    "portraitKey": "marwen-stonepace",
    "portraitFit": "contain",
    "image": "images/characters/marwen-stonepace.webp",
    "tokenImage": "images/tokens/marwen-stonepace-token.webp",
    "publishedAt": "2026-11-28T22:00:01-05:00"
  },
  {
    "id": "grenna-paleclasp",
    "slug": "grenna-paleclasp",
    "name": "Grenna Paleclasp",
    "ancestry": "Orc",
    "role": "Outpost mortician",
    "group": "townsfolk",
    "subtitle": "Burial tokens missing from their places",
    "summary": "Grenna prepares burials at an isolated wilderness outpost and snaps at visitors who question her closed keepsake box. She secretly removes the dead’s bronze burial tokens and sells them to a collector who uses them to command restless spirits.",
    "tableNote": "Keep one hand on the closed box, answer in clipped phrases and challenge anyone who asks about its contents. Say, “That is burial work. You have no business pawing through it.” She is initially hostile and defensive, not merely reserved.",
    "personality": "Initially hostile, suspicious and quick to mock an outsider’s questions; meticulous in public duties but willing to betray the dead’s trust for private profit.",
    "motivations": "Buy a well-appointed house far from the outpost by selling its burial tokens. She knows the collector uses them to bind spirits and continues because the payments offer a quicker escape than honest work.",
    "adventureHook": "An outpost worker asks the party to investigate after a dead colleague’s spirit is seen carrying crates from the burial ground toward the collector’s camp. GM secret: Grenna has replaced several bronze tokens with plain clay discs; the originals wait in her keepsake box for the next collection. Each stolen token lets its holder command the spirit whose burial it marked, but returning it to that grave ends the binding. The party can compare burial records with the clay substitutes, watch the collection or recover the box before it leaves. The bound spirits can describe their missing tokens if approached without threats. Grenna offers the buyer’s camp location in exchange for keeping her theft quiet; recovering tokens already sold and returning them to the named graves frees the spirits and provides evidence of the theft and the collector’s coercion.",
    "locationIds": [
      "cemetery",
      "hunters-cabin",
      "forest-clearing"
    ],
    "locationFit": [
      "Wilderness outpost burial grounds",
      "Remote mortuary cabins",
      "Outpost funeral clearings"
    ],
    "roleCategoryIds": [
      "workers-services",
      "underworld"
    ],
    "locationFitCategoryIds": [
      "wilderness"
    ],
    "tags": [
      "antagonist",
      "mysterious"
    ],
    "imageAlt": "Defensive older orc outpost mortician with muted olive-green skin, amber eyes, small lower tusks and white hair in a compact braid, wearing a charcoal coat over cream linen and gripping a closed wooden keepsake box outside a forest burial cabin.",
    "portraitKey": "grenna-paleclasp",
    "portraitFit": "contain",
    "image": "images/characters/grenna-paleclasp.webp",
    "tokenImage": "images/tokens/grenna-paleclasp-token.webp",
    "publishedAt": "2026-11-28T22:00:00-05:00"
  }
]
```

## Independent content review

Another contributor approved both complete drafts before JSON integration. Originality against 132 records, IDs, supported fields, classifications, tags, published locations, spoiler handling, Wilderness Outposts setting and Hostile demeanor consistency passed. No corrections required. Marwen remains conscientious; Grenna deliberately binds spirits, distinct from the older vampire mortuary keeper’s captive-feeding scheme. Investigation and release options are clear.

## Artwork and prompts

Built-in image generation produced painted portraits using Garran Vey as the style reference. Both initial portraits met full-head/headroom requirements without further iteration. Matching tokens used final portraits for identity, Brakka for the frame and site logo for the dragon-only medallion. Art visually inspected. Full-resolution lossless WebP sources retained in `project/npc-packs/sources/nightly-2026-11-28/`. Production portraits: opaque 960x960 quality 75/method 6. Tokens: 280x280 RGBA quality 80/method 6 with transparent exterior and safety margin.

```json
[{"id":"marwen-stonepace","portrait":"Use case: stylized-concept. Create one standalone square NPC Beta fantasy RPG portrait. Input image: Garran Vey is STYLE reference ONLY, not identity. Subject: Marwen Stonepace, middle-aged adult human woman trail keeper, weathered brown skin, gray eyes, cropped iron-gray hair, strong practical build. Russet wool coat, moss-green scarf, leather work belt; holds a small bundle of plain wooden trail markers BELOW her face. Hostile initial demeanor: skeptical narrowed eyes, stern closed mouth, chin slightly raised, scornful and suspicious, not smiling, not attacking. Setting: remote forest outpost supply path, softly secondary timber hut, evergreen trees and a damaged wooden footbridge; NO other people. Style: expressive ink contours, selective crosshatching, rich gouache colour, clear graphic shadows, believable anatomy, grounded medieval clothes. Painted fantasy illustration, no photographic pores/camera textures, no exaggerated cartoon. Composition: square full-resolution opaque artwork; centered waist-up BOTH shoulders fully visible. IMPORTANT place the HIGHEST hair point at 20 percent down from top, leaving a broad band of forest background ABOVE the entire head. Character occupies lower 80 percent of canvas; face upper-middle, props below face. Complete head, hair, ears and scarf. No tight closeup. No text, frame, label, watermark, montage or extra characters; no cropping/stretching.","token":"Create a circular tabletop RPG token. Image1 is exact final identity/style: Marwen Stonepace, stern middle-aged human woman trail keeper, weathered brown skin, gray eyes, cropped iron-gray hair, russet coat and moss-green scarf. Preserve exact face and skeptical HOSTILE narrowed eyes, closed mouth and raised chin, no smile. Image2 is approved Brakka FRAME/layout reference: restrained antique brass, burgundy and charcoal circular rim, three tiny diamond ornaments top/left/right, small bottom medallion. Image3 provides ONLY dragon-head emblem for bottom medallion, no lettering. Ink-and-colour illustration with expressive ink contours, crosshatching, rich gouache and graphic shadows. Head and upper chest, complete hair/ears/chin/scarf INSIDE rim with breathing room. Face readable at 280 and70px. Subdued painted forest background INSIDE circle. Entire circular frame inside square with narrow transparent safety margin. True alpha exterior, no exterior shadow, text, labels, nameplate, people or extra scenery. High-resolution square source for 280x280 export."},{"id":"grenna-paleclasp","portrait":"Use case: stylized-concept. Create one standalone square NPC Beta fantasy RPG portrait. Input image: Garran Vey is STYLE reference ONLY, not identity. Subject: Grenna Paleclasp, older adult female orc outpost mortician, muted olive-green skin, amber eyes, small lower tusks, prominent pointed ears, white hair gathered in a compact braid. Charcoal wool coat over cream linen, simple bronze clasp. Both hands firmly grip a CLOSED plain wooden keepsake box BELOW face at waist. Hostile initial demeanor: defensive suspicious glare, knitted brows, tight mouth, stern, no smile, no attacking pose. Setting: isolated forest outpost burial cabin, softly secondary timber cabin, evergreen clearing and a few distant simple grave markers; no people, spirits, skeletons or bodies. Style: expressive ink contours, selective crosshatching, rich gouache colour, clear graphic shadows, believable anatomy and grounded medieval clothes. Painted fantasy illustration, no photographic pores/camera textures or exaggerated cartoon. Composition: square full-resolution opaque artwork; centered waist-up BOTH shoulders fully visible. IMPORTANT highest hair point 20 percent down from top, broad band of forest background ABOVE whole head. Character occupies lower80 percent; face upper-middle and prop below. Complete hair, braid, tusks and both ears inside canvas. No tight closeup. No text, frame, labels, watermark, montage, extra people, graphic remains or skull decoration. No cropping/stretching.","token":"Create a circular tabletop RPG token. Image1 is exact final identity/style: Grenna Paleclasp, older female orc outpost mortician, muted olive-green skin, amber eyes, small lower tusks, pointed ears, white hair in compact braid, charcoal coat over cream linen with simple bronze clasp. Preserve exact face and HOSTILE defensive suspicious glare, knitted brows, tight mouth, no smile. Image2 is approved Brakka FRAME/layout reference: restrained antique brass, burgundy and charcoal circular rim, three tiny diamond ornaments top/left/right, small bottom medallion. Image3 provides ONLY dragon-head emblem for bottom medallion, no lettering. Ink-and-colour illustration with expressive ink contours, crosshatching, rich gouache and graphic shadows. Head and upper chest, COMPLETE white hair/braid/ears/tusks/chin INSIDE rim with breathing room. Face readable at280 and70px. Subdued painted forest cabin background INSIDE circle. Entire circular frame inside square with narrow transparent safety margin. True alpha exterior, no exterior shadow, text, labels, nameplate, people, corpses or skull decoration. High-resolution square source for280x280 export."}]
```

## Validation before PR

PASS: 134 unique IDs/slugs; all 132 previous records unchanged; valid classifications and published location references; one portrait mapping per new NPC; permanent pages, directory and sitemap built and checked. Public-page, token DOM, Saved-filter, role/location-fit DOM and JavaScript syntax checks passed.

Final 960x960 opaque RGB portraits and 280x280 RGBA tokens decode as WebP; token alpha spans 0–255 with transparent corners/edge midpoints. Full-size exports and 70px token previews visually inspected: complete heads, ears, braid and tusks; generous portrait headroom; readable faces and full dragon-only frame. Actual sizes: Marwen portrait 259,468 bytes / token 26,752 bytes; Grenna portrait 197,460 bytes / token 28,904 bytes. Fine forest and fabric detail retained at standard quality 75 despite portraits exceeding the approximate size target. Four full 1254x1254 lossless VP8L sources retained: Marwen portrait 2,698,518 bytes / token 2,004,880 bytes; Grenna portrait 2,403,818 bytes / token 2,021,318 bytes.

Local Chromium executable unavailable; existing PR CI must pass native 375/1440 card/profile, Session and actual token-download checks before merge. Production deployment and live HTTP/record/asset verification pending; results will be recorded on PR. No shared UI or storage code changed.
