# December 11 NPC batch

Friday setting: Trade Roads. Exactly one varied NPC and one sinister NPC.

## Concepts and independent demeanor draws

- Erdrin Rimeweft — Hostile dwarf roadside snowshoe maker; Trade Roads: recognizes his repairs in a missing mountain caravan’s tracks.
- Vezzi Bucklefen — Indifferent goblin roadside harness inspector, sinister; Trade Roads: swaps sound traces to strand a guarded witness’s wagon for an abduction.

Random selection used Python secrets.choice once for each four-concept pool and independently once per three-item demeanor pool; no demeanor rerolls.

```json
{
  "varied": "Dwarf roadside snowshoe maker spots a vanished mountain caravan",
  "sinister": "Goblin roadside harness inspector swaps sound traces to strand targeted wagons",
  "demeanors": [
    "Hostile",
    "Indifferent"
  ],
  "pools": {
    "varied": [
      "Human caravan load balancer resolves a spoiled consignment dispute",
      "Orc roadside flint knapper discovers dangerous flint inclusions",
      "Elf pack-animal drover searches for missing lead mule",
      "Dwarf roadside snowshoe maker spots a vanished mountain caravan"
    ],
    "sinister": [
      "Human road burial collector robs the supposed dead before a smuggling transfer",
      "Dwarf caravan water seller uses a cursed dipper to mark travelers for night robbery",
      "Goblin roadside harness inspector swaps sound traces to strand targeted wagons",
      "Elf itinerant toll negotiator sells merchants routes through an ambush"
    ]
  }
}
```

## Draft records

GM spoilers: Vezzi’s freight thefts and abduction scheme are deliberately sinister. Both ancestries are familiar public-domain fantasy types; no proprietary lore is used.

```json
[
  {
    "id": "erdrin-rimeweft",
    "slug": "erdrin-rimeweft",
    "name": "Erdrin Rimeweft",
    "ancestry": "Dwarf",
    "role": "Roadside snowshoe maker",
    "group": "townsfolk",
    "subtitle": "A familiar patch in the wrong tracks",
    "summary": "Erdrin repairs snowshoes at a mountain trade-road stopping place and treats hurried customers with blunt suspicion. He recognizes his own crooked willow splice in tracks from a caravan that never reached its next shelter.",
    "tableNote": "Turn a snowshoe over, test its binding twice and make visitors wait until you finish. Say, “You can complain about my pace after we find the people who made these tracks.” He is initially hostile, defensive and curt.",
    "personality": "Initially hostile toward strangers and careless promises; meticulous about his craft, impatient with boasting and quietly generous to people who do the work they offer.",
    "motivations": "Find the missing travelers before another snowfall hides their route, and make equipment that gets its wearer home rather than merely looking sound on a stall.",
    "adventureHook": "A caravan overdue at the next shelter bought repairs from Erdrin that morning. Beside the mountain trade road he finds the print of his distinctive willow splice turning toward an old quarry hollow instead of the marked shelter. He asks the party to follow while the tracks remain visible and lends spare snowshoes once everyone learns to fasten them. The travelers took cover after a pack animal slipped; one adult has an injured ankle, and the others refuse to leave the animal or their wool bales. Erdrin can identify the party’s return route from the repaired print and organize warm food at the roadside camp. The party can bring a sled and extra hands from the caravanserai, persuade the travelers to cache their bales under a marked cover or lead the uninjured back while arranging help for the remaining pair. Moving everyone before the next snowfall matters more than recovering every bale. Erdrin rewards a safe return with repairs and an introduction to mountain carters.",
    "locationIds": [
      "mountain-trail",
      "roadside-campsite",
      "caravanserai"
    ],
    "locationFit": [
      "Snowbound mountain trade roads",
      "Roadside equipment stalls",
      "Caravan shelter approaches"
    ],
    "roleCategoryIds": [
      "merchants-crafters"
    ],
    "locationFitCategoryIds": [
      "roads-travel"
    ],
    "tags": [
      "quest-giver",
      "merchant"
    ],
    "imageAlt": "Suspicious adult male dwarf roadside snowshoe maker with weathered brown skin, dark eyes, a broad nose and a short braided iron-gray beard, wearing a complete rust-red wool cap, ochre wool coat and leather apron and holding a willow-framed snowshoe at a snowy mountain trade-road stall.",
    "portraitKey": "erdrin-rimeweft",
    "portraitFit": "contain",
    "image": "images/characters/erdrin-rimeweft.webp",
    "tokenImage": "images/tokens/erdrin-rimeweft-token.webp",
    "publishedAt": "2026-12-11T22:00:01-05:00"
  },
  {
    "id": "vezzi-bucklefen",
    "slug": "vezzi-bucklefen",
    "name": "Vezzi Bucklefen",
    "ancestry": "Goblin",
    "role": "Roadside harness inspector",
    "group": "townsfolk",
    "subtitle": "The wagon she means to leave behind",
    "summary": "Vezzi inspects caravan harnesses at a trade-road staging yard with a bored, strictly professional manner. She quietly replaces one guarded wagon’s sound traces with weak leather so accomplices can abduct the adult witness traveling inside.",
    "tableNote": "Keep your eyes on a leather gauge, answer without looking up and quote a fee before offering an opinion. Say, “Set the harness here. You talk; I measure.” She is initially indifferent, busy and transactional.",
    "personality": "Initially indifferent to travelers’ stories and status; orderly, patient and careful with tools, but willing to put a stranger in danger to conceal her own crimes.",
    "motivations": "Prevent a former accomplice from testifying about the freight thefts she arranged. She plans to deliver the witness to her former gang in exchange for destroying the records that implicate her.",
    "adventureHook": "A guard asks the party to investigate when Vezzi insists on inspecting the same wagon twice before a trade-road departure. GM secret: she has exchanged its sound traces for weak leather that should part on the first steep rise. The wagon carries an adult witness who can identify her role in earlier freight thefts; two accomplices wait beyond the rise to seize the witness while the escort steadies the wagon. Vezzi keeps the original traces rolled beneath her bench, and a short route sketch marks the waiting place. A competent harness maker can compare the replacements with the originals; preserving both sets and warning the escort lets the party replace the weak traces and change the witness’s transport. They can also watch the waiting place, confront Vezzi before departure or arrange a guarded meeting that exposes the abductors. Vezzi offers the accomplices’ names if the party lets her flee, but the witness can identify her independently. Securing the witness and notifying the escort stops the planned abduction without deliberately breaking a harness or putting passengers on the dangerous rise.",
    "locationIds": [
      "caravanserai",
      "stables",
      "roadside-campsite"
    ],
    "locationFit": [
      "Trade-road caravan staging yards",
      "Roadside harness inspection benches",
      "Steep caravan-road approaches"
    ],
    "roleCategoryIds": [
      "workers-services",
      "underworld"
    ],
    "locationFitCategoryIds": [
      "roads-travel"
    ],
    "tags": [
      "antagonist"
    ],
    "imageAlt": "Indifferent adult female goblin roadside harness inspector with olive-green skin, pale amber eyes, a long narrow nose, large pointed ears and dark hair tied in a low knot, wearing a plum work jacket and a worn leather apron and measuring a harness strap with a brass gauge in a trade-road staging yard.",
    "portraitKey": "vezzi-bucklefen",
    "portraitFit": "contain",
    "image": "images/characters/vezzi-bucklefen.webp",
    "tokenImage": "images/tokens/vezzi-bucklefen-token.webp",
    "publishedAt": "2026-12-11T22:00:00-05:00"
  }
]
```

## Content review before JSON integration

Independent contributor content_review30 approved both final drafts before integration: “Hostile Erdrin remains honest and protective; Indifferent Vezzi’s targeted witness-abduction scheme differs from Vesrik’s repair fraud and Nestra’s robbery signals. Both fit Trade Roads with coherent, actionable hooks. Originality against 158 records, names/IDs, supported fields, classifications, tags and published locations pass. Markdown records and JSON match. No required corrections.”

## Artwork creation

Built-in image generation used the approved Garran Vey style reference, then one wider-framing correction for each portrait to provide roughly 22% clear headroom. Final 960px portraits were visually reviewed before token generation. Tokens used the final native portrait, Brakka frame and site dragon references. No placeholders, thumbnail enlargement or lossy re-export source. Four native 1254px lossless WebP sources retained in project/npc-packs/sources/nightly-2026-12-11/.

```json
{
  "portraits": {
    "erdrin-rimeweft": "/workspace/scratch/3d23ceef525e/generated_images/exec-414d37d6-c4b4-4c05-a7bc-baffb1e3feb4.png",
    "vezzi-bucklefen": "/workspace/scratch/3d23ceef525e/generated_images/exec-2682dad1-d361-41f2-981b-297c6466ecd8.png"
  },
  "tokens": {
    "erdrin-rimeweft": "/workspace/scratch/3d23ceef525e/generated_images/exec-9bc72e0a-7201-4ef6-a655-90542f706a05.png",
    "vezzi-bucklefen": "/workspace/scratch/3d23ceef525e/generated_images/exec-5ab5bbc0-8e3c-4ac1-b0c2-8cbed630607e.png"
  },
  "originals": {
    "erdrin-rimeweft": "/workspace/scratch/3d23ceef525e/generated_images/exec-6bed5ab1-4048-4418-8430-ab3bafb3d00f.png",
    "vezzi-bucklefen": "/workspace/scratch/3d23ceef525e/generated_images/exec-fc5cb8ab-6b55-42a5-8424-2afd14c302ed.png"
  },
  "prompts": {
    "erdrin-rimeweft": "Use case: stylized-concept. Create one standalone square NPC Beta fantasy RPG illustration of Erdrin Rimeweft, an adult male dwarf roadside snowshoe maker. Reference image is Garran Vey, STYLE ONLY, not identity. Match expressive ink contours, selective crosshatching, rich gouache colour and clear graphic shadow shapes; believable anatomy, grounded medieval clothing. Erdrin has weathered brown skin, dark eyes, broad nose, a short braided iron-gray beard, and a complete rust-red wool cap. Ochre wool coat and worn leather apron. Hostile initial demeanor: suspicious frown, tight mouth, wary direct eyes, not attacking. Holds a willow-framed snowshoe below his face, with a visible practical splice in its frame. Secondary softly focused background: snowy mountain trade road and modest roadside repair stall, no other people. Centered waist-up, BOTH shoulders fully inside canvas. Entire head, cap, ears and beard visible; leave a full 18–20% of the square as CLEAR background above highest cap point, face upper-middle, profession prop below face. Sharp full-size illustration details, not a photo, no photographic pores or lens effects, no exaggerated cartoon. Opaque edge-to-edge background. No crop, text, labels, watermark, frame, montage or additional characters.",
    "vezzi-bucklefen": "Use case: stylized-concept. Create one standalone square NPC Beta fantasy RPG illustration of Vezzi Bucklefen, adult female goblin roadside harness inspector. Reference image Garran Vey is STYLE ONLY, not identity. Match expressive ink contours, selective crosshatching, rich gouache colour and graphic shadows with believable anatomy and grounded medieval clothing. Olive-green skin, pale amber eyes, long narrow nose, large pointed ears, dark hair tied in a low knot. Plum work jacket, worn leather apron, simple practical clothes. Indifferent initial demeanor: calm, bored and absorbed in work, mouth neutral, eyes lifting slightly from her work; no evil grin. She measures a harness strap with a small brass gauge BELOW her face. Soft secondary background of a trade-road caravan staging yard, timber bench, an indistinct parked wagon, no people. Centered waist-up, BOTH shoulders fully inside canvas. Entire head, hair knot and both pointed ears visible. Leave 18–20% clear background above highest head point, face upper-middle, hands and prop below face. Sharp detailed full-size artwork. Opaque background. Avoid photorealism, photographic pores, lens textures, exaggerated cartoon, tight closeup, cropped ears/head, text, labels, frame, watermark, montage and additional characters."
  },
  "reframes": {
    "erdrin-rimeweft": "Use case: identity-preserve. Reframe this exact approved character portrait to a WIDER square waist-up composition. Only change framing and extend the same background. Reduce the character enough that the TOPMOST point of the entire cap/hair is 20% down from the TOP canvas edge (a full one fifth of the square clear background ABOVE the head). This is essential: current headroom is too tight. Keep both shoulders fully visible and all ears, cap, hair, beard, hands and profession prop intact. Keep the identical face, expression, anatomy, clothing, colours, tool, medieval setting and sharp Ink and colour illustration style. No new objects/characters/text/frame, no blur, no photorealism, no cropped head. Opaque background.",
    "vezzi-bucklefen": "Use case: identity-preserve. Reframe this exact approved character portrait to a WIDER square waist-up composition. Only change framing and extend the same background. Reduce the character enough that the TOPMOST point of the entire cap/hair is 20% down from the TOP canvas edge (a full one fifth of the square clear background ABOVE the head). This is essential: current headroom is too tight. Keep both shoulders fully visible and all ears, cap, hair, beard, hands and profession prop intact. Keep the identical face, expression, anatomy, clothing, colours, tool, medieval setting and sharp Ink and colour illustration style. No new objects/characters/text/frame, no blur, no photorealism, no cropped head. Opaque background."
  },
  "tokenPrompts": {
    "erdrin-rimeweft": "Use case: identity-preserve. Create one circular virtual tabletop portrait token of Erdrin Rimeweft, the hostile dwarf snowshoe maker from image 1 FINAL IDENTITY reference. Preserve identical recognizable face, complexion, expression, hair, ears, beard/headwear and clothing, and the sharp Ink and colour fantasy illustration style. Image 2 is the approved Brakka FRAME/LAYOUT reference; image 3 provides only the site's small DRAGON HEAD logo. Match Brakka's restrained antique brass, burgundy and charcoal circular frame, the three small diamond accents and subtle bottom dragon medallion. Center head and upper chest at readable size; all cap/hair, ears and beard INSIDE circle. Entire border fully inside square with transparent safety margin. Subdued interior background. Genuinely TRANSPARENT exterior, no exterior shadow or extra scenery. Bottom medallion contains only small red dragon-head emblem, no NPC Beta letters, no lettering, nameplate or watermark. No new props. Designed to remain sharp/readable reduced to280px.",
    "vezzi-bucklefen": "Use case: identity-preserve. Create one circular virtual tabletop portrait token of Vezzi Bucklefen, the indifferent goblin harness inspector from image 1 FINAL IDENTITY reference. Preserve identical recognizable face, complexion, expression, hair, ears, beard/headwear and clothing, and the sharp Ink and colour fantasy illustration style. Image 2 is the approved Brakka FRAME/LAYOUT reference; image 3 provides only the site's small DRAGON HEAD logo. Match Brakka's restrained antique brass, burgundy and charcoal circular frame, the three small diamond accents and subtle bottom dragon medallion. Center head and upper chest at readable size; all cap/hair, ears and beard INSIDE circle. Entire border fully inside square with transparent safety margin. Subdued interior background. Genuinely TRANSPARENT exterior, no exterior shadow or extra scenery. Bottom medallion contains only small red dragon-head emblem, no NPC Beta letters, no lettering, nameplate or watermark. No new props. Designed to remain sharp/readable reduced to280px."
  }
}
```

## Final local validation

- Exactly 160 unique public records: the approved pair plus all 158 prior records unchanged. Stable slugs and deterministic descending release timestamps validated.
- Valid nonempty role/location classifications and published location IDs; both portrait mappings point to the same full-resolution artwork used by Library, Saved and Session.
- Generated all 160 permanent pages and passed deterministic --check. Only the two new pages, directory and sitemap differ from current main outputs.
- Public-page DOM, token DOM, Saved/search/combined filters, role-category and location-fit-category DOM suites pass; portrait-map JavaScript syntax passes. Existing token assets were downloaded and verified against main Git blob hashes to complete the local token suite.
- Native Chromium is not installed locally. Required PR CI supplies desktop/mobile browser checks, token download bytes/names and cross-tab Session checks; merge waits for success.
- Visual review: sharp full-size portraits with complete heads, cap/ears, both shoulders and roughly 22% clear headroom. Matching token faces and complete approved borders read at 280px and 70px. No UI or storage code changes.

| NPC | Portrait bytes (960px opaque, q75/m6) | Token bytes (280px RGBA, q80/m6) | Lossless portrait source bytes (1254px) | Lossless token source bytes (1254px) |
| --- | ---: | ---: | ---: | ---: |
| Erdrin Rimeweft | 185218 | 24722 | 2385148 | 1812498 |
| Vezzi Bucklefen | 175952 | 23672 | 2391634 | 1770264 |

All final files decode as WebP; token alpha ranges 0–255, with every edge/corner transparent. Native sources use VP8L lossless compression. Erdrin's portrait is slightly above the advisory size target while retaining standard quality 75 and sharp detail. Exactly 15 intended changed files, preserving the complete remote main tree otherwise.
