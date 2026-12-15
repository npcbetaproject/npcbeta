# December 14 NPC batch

Monday setting: Taverns and Taprooms. Exactly one varied NPC and one developed sinister villain.

## Concepts and demeanor draws

- Dovella Cupstride — Friendly gnome taproom tray carrier; Taverns and Taprooms: negotiates a clear serving aisle during a crowded reunion.
- Pervin Wickerhush — Indifferent halfling taproom chair renter, sinister villain; Taverns and Taprooms: rents listening booths to sitting councillors seeking re-election and blackmails votes for control of a threatened neighborhood.

Python secrets.choice selected one concept from each four-item pool, then independently selected each demeanor from Friendly, Indifferent and Hostile with equal probability. No rerolls.

```json
{
  "varied": "Gnome taproom tray carrier negotiates a clear serving aisle during a crowded reunion",
  "sinister": "Halfling taproom chair renter builds listening booths to blackmail council candidates",
  "demeanors": [
    "Friendly",
    "Indifferent"
  ],
  "pools": {
    "varied": [
      "Gnome taproom tray carrier negotiates a clear serving aisle during a crowded reunion",
      "Troll tavern barrel roller helps return a misdelivered brewers sample cask",
      "Human tavern cloak dryer finds a dispute over a borrowed winter cloak",
      "Dwarf taproom door-hinge fitter solves access for a guest with a large cart"
    ],
    "sinister": [
      "Elf tavern trophy restorer uses glass-eyed mounts to sell sheltered workers routes to a press gang",
      "Orc taproom soundproofer sells silent private rooms to imprison guild petitioners",
      "Gnome tavern lost-property keeper steals official seals for forged confiscations",
      "Halfling taproom chair renter builds listening booths to blackmail council candidates"
    ]
  }
}
```

## Draft records

GM spoilers: Pervin’s covert listening and electoral blackmail are deliberately sinister. His goal, grievance, scheme, resources, physical weakness and exploitable contradiction are conveyed through supported fields. No new schema or proprietary lore.

```json
[
  {
    "id": "dovella-cupstride",
    "slug": "dovella-cupstride",
    "name": "Dovella Cupstride",
    "ancestry": "Gnome",
    "role": "Taproom tray carrier",
    "group": "townsfolk",
    "subtitle": "A path between the reunion tables",
    "summary": "Dovella carries crowded trays through a busy taproom and greets new arrivals with cheerful questions. A long-awaited reunion has pushed its tables across the serving aisle, leaving hot meals stranded at the kitchen door.",
    "tableNote": "Count cups on your fingers, ask after someone’s journey and offer to remember their order before they finish it. Say, “Come through, dears. I can remember twelve drinks if I can reach the table.” She is initially friendly, helpful and talkative.",
    "personality": "Initially friendly and eager to include newcomers; nimble with a tray, delighted by familiar faces and good at noticing who has been left without a meal.",
    "motivations": "Get everyone fed while keeping the reunion together, and persuade guests that a shared aisle helps the gathering rather than spoiling it.",
    "adventureHook": "Dovella asks the party to help clear a serving route before the kitchen’s next trays are ready. Reunion guests have joined their tables across the aisle; one family wants to stay beside an older relative, while another group has stacked travel chests under the only spare bench. The party can ask the innkeeper for temporary chest storage, help move the bench so everyone remains within conversation or arrange a short pause while the first hot meals pass through. Dovella can serve the room in two rounds if the guests agree on which tables need food first. She refuses to carry hot dishes over seated heads and welcomes a plan that leaves a clear route to the door. A workable arrangement earns a meal, introductions to returning travelers and a taproom contact who remembers the party’s usual order.",
    "locationIds": [
      "tavern",
      "inn",
      "courtyard"
    ],
    "locationFit": [
      "Busy reunion taprooms",
      "Inn dining rooms",
      "Courtyard overflow tables"
    ],
    "roleCategoryIds": [
      "hospitality-entertainment"
    ],
    "locationFitCategoryIds": [
      "settlements"
    ],
    "tags": [
      "quest-giver"
    ],
    "imageAlt": "Friendly adult female gnome taproom tray carrier with cinnamon-brown skin, freckles, lively green eyes and curly auburn hair tied under a red headscarf, wearing a cream blouse and forest-green apron and carrying a brass tray of cups below her face in a crowded but softly focused timber taproom.",
    "portraitKey": "dovella-cupstride",
    "portraitFit": "contain",
    "image": "images/characters/dovella-cupstride.webp",
    "tokenImage": "images/tokens/dovella-cupstride-token.webp",
    "publishedAt": "2026-12-14T22:00:01-05:00"
  },
  {
    "id": "pervin-wickerhush",
    "slug": "pervin-wickerhush",
    "name": "Pervin Wickerhush",
    "ancestry": "Halfling",
    "role": "Taproom chair renter",
    "group": "townsfolk",
    "subtitle": "The privacy he rents by the hour",
    "summary": "Pervin rents chairs and screened meeting booths to taprooms, treating customers with distracted professionalism. He secretly listens to sitting councillors seeking re-election through concealed speaking tubes and uses their conversations to force votes for control of a threatened neighborhood.",
    "tableNote": "Check a chair leg, quote the rental period and keep your eyes on a seating plan while visitors explain themselves. Say, “Four seats, one screen, payment before the meeting. The rest is your business.” He is initially indifferent, busy and strictly transactional.",
    "personality": "Initially indifferent to status and gossip in public; meticulous about furniture, patient about delayed ambitions and privately willing to turn other people’s fear into political authority.",
    "motivations": "Force a council lease that gives him control of the neighborhood where his family and former tenants face clearance. His grievance is understandable, but he means to secure the votes through blackmail and decide for himself who may return.",
    "adventureHook": "An incumbent councillor seeking re-election asks the party for help after receiving a demand that quotes a private conversation held in one of Pervin’s rented taproom booths. GM secret: he fits the screens over old speaking-tube mouths and pays two attendants to keep the adjoining service alcove clear while a copyist records the meetings. Before the next council sitting, he intends to make several of those councillors promise votes for a long lease that would put his threatened former neighborhood under his personal control. Rental plans, dated demands and the copyist’s payment tally connect the meetings to his scheme; the private conversations need not be published to establish the extortion. His practical weakness is the tube’s brass shutter beneath a removable booth seat: closing it stops further listening. His allies among the former tenants also expect open accounts and may withdraw their support if shown his secret intimidation expenses. The party can help a willing councillor document a new demand, inspect a rented booth with the taproom owner’s permission, secure the service alcove or offer the copyist protection for testimony. Pervin offers to destroy one councillor’s notes for a single vote, but protecting all the targets and recovering the copies can stop the immediate coercion. An honest neighborhood petition remains possible without granting him control through frightened votes.",
    "locationIds": [
      "tavern",
      "inn",
      "servants-passage"
    ],
    "locationFit": [
      "Taproom private meeting booths",
      "Inn furniture stores",
      "Back-room council gatherings"
    ],
    "roleCategoryIds": [
      "merchants-crafters",
      "underworld"
    ],
    "locationFitCategoryIds": [
      "settlements"
    ],
    "tags": [
      "antagonist",
      "merchant"
    ],
    "imageAlt": "Indifferent adult male halfling taproom chair renter with fair weathered skin, gray-blue eyes, thinning curly chestnut hair and a neat mustache, wearing a russet waistcoat over a slate-blue shirt and holding a folded seating plan beside a woven meeting screen and wooden chair in a taproom.",
    "portraitKey": "pervin-wickerhush",
    "portraitFit": "contain",
    "image": "images/characters/pervin-wickerhush.webp",
    "tokenImage": "images/tokens/pervin-wickerhush-token.webp",
    "publishedAt": "2026-12-14T22:00:00-05:00"
  }
]
```

## Content review before JSON integration

Independent contributor content_review30 approved Dovella and requested one clarification to Pervin: candidates must already hold council votes for the imminent meeting. Before integration, the summary, hook and planning concept were clarified to incumbent councillors seeking re-election. The contributor then re-read both drafts and approved: “Pervin’s incumbent-councillor clarification resolves the voting-authority issue. Dovella remains approved. Markdown and JSON match; no further corrections required.” Other villain, demeanor, originality, schema and classification checks passed.

## Artwork creation

Built-in generation used Garran Vey as style reference. Both initial portraits met identity, style and complete-head framing requirements, and exported960px versions were visually reviewed before token generation. No image iterations required. Each token used its final native portrait plus approved Brakka frame and site dragon references. Four native1254px lossless sources retained in project/npc-packs/sources/nightly-2026-12-14/. No placeholders, enlarged thumbnails or repeatedly compressed source artwork.

```json
{
  "portraits": {
    "dovella-cupstride": "generated_images/exec-e7a8036c-5213-49f0-97fe-86b020fadab5.png",
    "pervin-wickerhush": "generated_images/exec-f45ed0be-8f08-44cd-8397-88321d951172.png"
  },
  "tokens": {
    "dovella-cupstride": "generated_images/exec-dfe4d6e6-1cbc-47e1-87c6-ec7267996884.png",
    "pervin-wickerhush": "generated_images/exec-f5401253-d6d2-4888-8579-1f2190309de6.png"
  },
  "portraitPrompts": {
    "dovella-cupstride": "Use case: stylized-concept. One standalone square NPC Beta fantasy RPG illustration. Image1 Garran Vey is STYLE ONLY, NOT identity. Dovella Cupstride, clearly ADULT female gnome taproom tray carrier, late middle age, compact short stature, expressive mature face. Cinnamon-brown skin, freckles, lively green eyes, curly auburn hair tied under a COMPLETE red headscarf. Cream blouse, forest-green apron, practical medieval clothes. Friendly helpful talkative demeanor, warm bright smile. Holds a brass serving tray carrying several plain cups BELOW face, hands natural. Soft secondary backdrop: warm timber taproom with tightly arranged reunion tables/chairs and kitchen door, NO OTHER CHARACTERS. Match expressive ink contours, selective crosshatching, rich gouache colour, graphic shadow shapes, believable anatomy. WIDER waist-up framing, BOTH shoulders and hands inside square; full head, scarf, all hair and ears visible. Topmost scarf/hair point20% below top edge: leave TOP FIFTH clear backdrop above head, face upper-middle. Sharp full-size ink/painted fantasy art, opaque edge-to-edge backdrop. Avoid tight closeup, cropped head, photographic skin pores/camera textures, exaggerated cartoon, childlike proportions, legible text/labels, frames, watermark, montage or additional people.",
    "pervin-wickerhush": "Use case: stylized-concept. One standalone square NPC Beta fantasy RPG illustration. Image1 Garran Vey is STYLE ONLY, NOT identity. Pervin Wickerhush, clearly ADULT male halfling taproom chair renter, late middle age, short sturdy proportions. Fair weathered skin, gray-blue eyes, thinning curly chestnut hair and a neat mustache. Russet waistcoat over slate-blue shirt, grounded medieval merchant clothes. Indifferent busy strictly professional demeanor, neutral mouth and mildly distracted eyes, no sinister smile or aggression. Holds a folded seating plan BELOW face with abstract plan lines only, no writing. Beside him a plain wooden chair and woven private meeting screen in a softly focused timber taproom. No other people. Match expressive ink contours, selective crosshatching, rich gouache colour, clear graphic shadows and believable anatomy. WIDER waist-up composition, BOTH shoulders and hands in frame, entire head/hair/ears intact. Highest hair point20% down from top; TOP FIFTH clear backdrop ABOVE head, face upper-middle. Sharp full-size painted/ink fantasy illustration, opaque background. No tight closeup, cropped hair/head, photographic skin pores/lens texture, exaggerated cartoon or childlike face, text/labels, frame, watermark, montage or additional characters."
  },
  "tokenPrompts": {
    "dovella-cupstride": "Use case: identity-preserve. Create one circular virtual tabletop token of Dovella Cupstride, friendly clearly adult female gnome with cinnamon-brown skin, freckles, green eyes, auburn curls and complete red headscarf, cream blouse and forest-green apron. Image1 FINAL PORTRAIT is exact identity reference: preserve recognizable face, expression, hair, ears, headwear and clothes in the same sharp Ink and colour fantasy style. Image2 approved Brakka token is FRAME/LAYOUT reference: restrained antique brass/burgundy/charcoal circular border, three small diamond accents and subtle bottom medallion. Image3 site logo supplies DRAGON HEAD ONLY for medallion. Readable centered head and upper chest, complete hair/ears/headscarf inside circle; entire border inside square with small transparent safety margin. Subdued inside background, genuinely TRANSPARENT exterior with NO exterior shadow or scenery. Bottom medallion contains only SMALL red dragon head, no lettering, NPC Beta text, nameplate or watermark. No prop needed. Keep ink contours, selective crosshatching, rich gouache and graphic shadows; not photographic or childlike. Sharp/readable at280px.",
    "pervin-wickerhush": "Use case: identity-preserve. Create one circular virtual tabletop token of Pervin Wickerhush, indifferent clearly adult male halfling with weathered fair skin, gray-blue eyes, thinning curly chestnut hair and neat mustache, russet waistcoat and slate-blue shirt. Image1 FINAL PORTRAIT is exact identity reference: preserve recognizable face, expression, hair, ears, headwear and clothes in the same sharp Ink and colour fantasy style. Image2 approved Brakka token is FRAME/LAYOUT reference: restrained antique brass/burgundy/charcoal circular border, three small diamond accents and subtle bottom medallion. Image3 site logo supplies DRAGON HEAD ONLY for medallion. Readable centered head and upper chest, complete hair/ears/headscarf inside circle; entire border inside square with small transparent safety margin. Subdued inside background, genuinely TRANSPARENT exterior with NO exterior shadow or scenery. Bottom medallion contains only SMALL red dragon head, no lettering, NPC Beta text, nameplate or watermark. No prop needed. Keep ink contours, selective crosshatching, rich gouache and graphic shadows; not photographic or childlike. Sharp/readable at280px."
  }
}
```

## Validation before PR

Generated pages check and public-page, token DOM, Saved filter, role and location category DOM checks passed. Exactly 166 unique records; all 164 previous records are unchanged. Exactly 15 intended files changed. Portrait mappings and supported classifications passed.

Both painted portraits were visually reviewed at 960px: sharp artwork, complete heads and generous headroom. Matching tokens were reviewed at 280px and small preview size: full heads, approved circular frame and subtle dragon-only emblem.

- Dovella: opaque RGB 960×960 WebP, 205,014 bytes; transparent RGBA 280×280 WebP token, 25,096 bytes.
- Pervin: opaque RGB 960×960 WebP, 175,486 bytes; transparent RGBA 280×280 WebP token, 25,434 bytes.
- Portrait export quality 75/method 6; token export quality 80/method 6. All files fully decode; token alpha spans 0–255 with transparent exterior edges.
- Four native 1254×1254 lossless WebP artwork sources retained. No enlarged thumbnails or placeholder art.

Native desktop/mobile card/profile, download and Session checks will run in the existing PR CI. Merge only after required CI success; verify the exact production deployment and actual live responses after merging.
