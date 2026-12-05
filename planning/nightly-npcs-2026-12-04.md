# Nightly NPCs — December 4, 2026

Friday; area: Trade Roads. Fresh mainfde0e2f9e130884b04453b8cd0fe8d33ddab9f79. No date branch/PR or published pair existed;144-record inventory inspected. Exactly two entries, one varied non-sinister professional and one deliberately sinister NPC. Publication authorized.

## Selected concepts

- Pellova Pegbasket — Friendly halfling caravan tent peg maker; Trade Roads: helps a convoy choose a camp layout that leaves old burial markers undisturbed. Varied honest professional.
- Vesrik Sootaxle — Hostile gnome roadside axle greaser, sinister; Trade Roads: puts iron-eating beetles into grease to cripple wagons and send paid repair work to his accomplice.

Independent secrets.choice draws from separate four-option pools; independent equal-probability3demeanor draws, no rerolls. Public-domain halfling/gnome archetypes with original names/content; no proprietary lore/stat blocks. No duplicate names/IDs or exact professions among144 records. Prior traveling cooper, whistle seller, saddler and roadside cook inspected; new hooks concern negotiated memorial boundaries and deliberate insect sabotage rather than barrel repair, convoy signals or relief-fund theft. No new location entries or broken links.

## Draft for independent review

GM spoilers: black-thread grease pots, contained iron-eating beetles, resin bait, repair-partner payments. All workers/travelers are adults. No graphic harm. Burial markers are respected without requiring intrusion or disclosure. Fictional insect feeding/bait behavior is story material; competent wheelwright inspection precedes travel. No real mechanical repair or pest-control instructions. Public JSON unchanged pending contributor review.

```json
[
  {
    "id": "pellova-pegbasket",
    "slug": "pellova-pegbasket",
    "name": "Pellova Pegbasket",
    "ancestry": "Halfling",
    "role": "Caravan tent peg maker",
    "group": "townsfolk",
    "subtitle": "Room for tents, room for old markers",
    "summary": "Pellova shapes wooden tent pegs beside a trade-road campsite and welcomes visitors with cheerful practical advice. A newly arrived convoy wants to pitch its largest tent across a line of old burial markers, so she offers to help find another layout.",
    "tableNote": "Offer a spare peg, make room on your bench and describe every workable patch of ground with enthusiasm. Say, “Welcome! Hold this cord with me and we’ll find room for everyone.” She is initially friendly, helpful and talkative.",
    "personality": "Initially friendly and eager to include newcomers; resourceful about awkward spaces, respectful of places other people remember and careful to ask before moving a marker.",
    "motivations": "Keep the convoy sheltered, sell sound pegs and preserve the burial boundary without turning a practical camp dispute into a quarrel.",
    "adventureHook": "Pellova asks the party to help measure a camp before the convoy drives its first pegs. The largest tent would cross three worn burial stones, while a clear strip beside the caravanserai is reserved for unloaded carts. The party can ask the cart owners about a temporary move, divide the large tent’s occupants among smaller shelters or speak with the caretaker about another usable patch. Pellova provides cord, spare pegs and her labor, and offers to mark the burial line with loose ribbon until its extent is agreed. Nobody needs to disturb a grave or prove who lies there to choose a respectful layout. A plan that keeps tents, carts and markers clear earns a welcoming road contact and help replacing lost camp fittings.",
    "locationIds": [
      "roadside-campsite",
      "caravanserai",
      "wayside-shrine"
    ],
    "locationFit": [
      "Trade-road camping grounds",
      "Caravan rest yards",
      "Wayside memorial boundaries"
    ],
    "roleCategoryIds": [
      "merchants-crafters"
    ],
    "locationFitCategoryIds": [
      "roads-travel"
    ],
    "tags": [
      "merchant",
      "quest-giver"
    ],
    "imageAlt": "Friendly adult halfling tent peg maker with deep brown skin, dark eyes and chestnut curls held by a cream cloth band, wearing a peach linen shirt and dark teal apron and holding a wooden peg beside a basket of pegs at a caravan campsite.",
    "portraitKey": "pellova-pegbasket",
    "portraitFit": "contain",
    "image": "images/characters/pellova-pegbasket.webp",
    "tokenImage": "images/tokens/pellova-pegbasket-token.webp",
    "publishedAt": "2026-12-04T22:00:01-05:00"
  },
  {
    "id": "vesrik-sootaxle",
    "slug": "vesrik-sootaxle",
    "name": "Vesrik Sootaxle",
    "ancestry": "Gnome",
    "role": "Roadside axle greaser",
    "group": "townsfolk",
    "subtitle": "Grease that brings the wagons back",
    "summary": "Vesrik services wagon axles at a trade-road stopping place and meets questions with a defensive scowl. He hides iron-eating beetles in selected grease pots to create breakdowns that send travelers to his repair partner.",
    "tableNote": "Shield a closed grease pot with your elbow, inspect a visitor’s wheels and answer questions with a challenge. Say, “Buying a service, or teaching me my trade? Keep your fingers off the pots.” He is initially hostile, suspicious and mocking.",
    "personality": "Initially hostile and quick to belittle objections; meticulous about ordinary servicing but willing to endanger other people’s journeys for repeat business.",
    "motivations": "Take a share of his accomplice’s repair fees and force independent drivers to depend on their roadside workshop. He calls the sabotage a way to keep work local, while concealing the risk he creates.",
    "adventureHook": "A carter asks the party to investigate fresh pits in iron fittings after two wagons serviced by Vesrik break down along the same trade road. GM secret: he mixes small iron-eating beetles into the pots marked with a black thread; the creatures feed only on exposed iron and retreat toward the scented resin bait he keeps in a sealed glass jar. His repair partner pays him for each stranded driver sent to the workshop. The party can compare service receipts, watch the partner collect a marked pot or ask a willing carter to let a competent wheelwright inspect the damage. Securing the marked pots and bait lets the wheelwright draw out the beetles and check each wagon before it travels again; the insects do not need to be released into the countryside. Vesrik’s fee tally records payments from the repair partner. He offers the jar and remaining stock in exchange for silence, but warning drivers, keeping the insects contained and preserving receipts can expose both participants and prevent further sabotage.",
    "locationIds": [
      "caravanserai",
      "stables",
      "bridge-tollhouse"
    ],
    "locationFit": [
      "Trade-road wagon stops",
      "Roadside servicing pitches",
      "Caravan repair yards"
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
    "imageAlt": "Hostile adult gnome axle greaser with olive-brown skin, amber-brown eyes, short dark hair streaked gray and a close charcoal beard, wearing an olive work coat and brown leather apron and holding a closed grease pot beside wagon fittings at a roadside servicing bench.",
    "portraitKey": "vesrik-sootaxle",
    "portraitFit": "contain",
    "image": "images/characters/vesrik-sootaxle.webp",
    "tokenImage": "images/tokens/vesrik-sootaxle-token.webp",
    "publishedAt": "2026-12-04T22:00:00-05:00"
  }
]
```

## Contributor review

Independent contributor content_review30 approved before JSON integration. Both fit Trade Roads with distinct playable hooks. Friendly Pellova remains honest; Hostile Vesrik’s sabotage/kickbacks are sinister, with evidence and containment options. Originality against144records, names/IDs, supported fields, classifications, tags, published locations, ancestry treatment and spoilers pass. Markdown/JSON match; no required corrections.

## Artwork and prompts

Built-in image generation with approved Garran style reference, Brakka frame and dragon-only emblem. Pellova identity-preserving reframe adds headroom. Both final portraits and tokens retain identity/clothing/demeanor. Four full1254-square lossless source WebPs retained under project/npc-packs/sources/nightly-2026-12-04/. Final960 opaque portraits quality75/method6 and280 true-alpha tokens quality80/method6 exported from full sources, no enlarged thumbnails.

```json
{
  "portraitprompt:pellova-pegbasket": "Create one standalone square NPC Beta fantasy portrait of Pellova Pegbasket, an adult female halfling caravan tent peg maker. Deep brown skin, dark eyes, chestnut curls held back by plain cream cloth band (no hat), small rounded ears. Warm FRIENDLY helpful smile and welcoming attentive gaze. Peach medieval linen shirt, dark teal work apron. Hold a carved wooden tent peg below face; woven basket of wooden tent pegs and cord on modest workbench. Trade-road campsite beside caravan rest yard, soft secondary canvas tents and parked wagon, no other people. Supplied Garran image is STYLE ONLY: expressive ink contours, selective crosshatching, rich gouache colour and clear graphic shadows, believable anatomy, sharp painted fantasy RPG illustration. No photographic skin pores/camera textures or cartoon exaggeration. IMPORTANT centered wide waist-up framing, both shoulders visible, entire curls/band/ears in frame. Highest curl ONE FIFTH down square canvas leaving20% background above head, face upper-middle, props low. Opaque square, no tight closeup, cropping, text, writing, borders, watermarks or additional characters. Full sharp original artwork for960px export.",
  "reframeprompt:pellova-pegbasket": "Use case: identity-preserve. Slightly widen this exact Pellova portrait so highest curl is18–20% down square canvas, with more natural campsite background above the whole head. Preserve exact adult halfling identity, deep brown skin, dark eyes, chestnut curls/cream cloth band, warm friendly smile, peach shirt, teal apron, wooden peg/basket/cord and caravan campsite. Entire curls/band/ears and both shoulders visible. Keep sharp expressive ink and rich gouache painted fantasy style, no photography. Change only framing with naturally expanded background, not padding. Opaque square, no text, borders or other people, no excessive zoom out.",
  "tokenprompt:pellova-pegbasket": "Use case: compositing. Create one circular fantasy VTT character token of Pellova from image1 preserving exact adult halfling identity, deep brown skin, dark eyes, chestnut curls, plain cream cloth band, FRIENDLY helpful smile, peach linen shirt and dark teal apron. Sharp painted expressive ink-and-gouache style. Head and upper chest, all curls/band/ears safely inside circle, breathing room, readable face at70px. Image2 Brakka supplies exact approved frame: restrained thin antique brass concentric rings, burgundy/charcoal accents, little diamonds top/left/right, small bottom round medallion. Image3 supplies ONLY red dragon silhouette for subtle emblem, no letters/name plaque. Subdued brown inner backdrop. Complete centered circular border with small transparent safety margin, genuinely transparent alpha OUTSIDE frame. No exterior shadow/scenery, text, cropped head/frame or photography.",
  "portraitprompt:vesrik-sootaxle": "Create one standalone square NPC Beta fantasy portrait of Vesrik Sootaxle, adult male GNOME roadside axle greaser. Olive-brown skin, amber-brown eyes, short dark hair streaked gray, close charcoal beard, small rounded ears, no hat. Hostile defensive suspicious scowl, mocking raised brow, mouth closed, no violence. Olive medieval work coat and brown leather apron with ordinary grease smudges. One hand holds a CLOSED dark grease pot below face; other rests near simple wagon fittings. Modest roadside servicing bench by parked wagon and trade road, background soft and secondary, no insects visible or other people. Supplied Garran portrait STYLE ONLY: expressive ink contours, selective crosshatching, rich gouache colour and graphic shadows, believable anatomy, sharp painted fantasy RPG illustration. No photographic skin pores, camera textures or cartoon exaggeration. IMPORTANT wide waist-up, BOTH shoulders visible, COMPLETE head/hair/ears, highest hair sits ONE FIFTH down square canvas leaving20% clear background ABOVE head. Face upper-middle and props low. Square opaque original full-size art for960px export. No tight closeup, cropped head, readable writing, labels, frames, watermark or extra characters.",
  "tokenprompt:vesrik-sootaxle": "Use case: compositing. Create one circular fantasy VTT character token of Vesrik from image1 preserving exact adult male gnome identity, olive-brown skin, amber-brown eyes, short dark-gray hair, close charcoal beard, small round ears, HOSTILE defensive suspicious frown and mocking brow, olive work coat and brown leather apron. Sharp painted expressive ink-and-gouache style. Head and upper chest, complete hair and ears inside circle with breathing room, readable at70px. Image2 exact Brakka frame: restrained thin antique brass rings with burgundy/charcoal accents, small diamonds top/left/right, small round bottom medallion. Image3 supplies ONLY red dragon silhouette for subtle emblem, no letters/name plaque. Muted brown inside backdrop, genuinely transparent alpha outside circular frame. Complete centered border and small transparent safety margin. No exterior shadow/scenery, text, cropped head/frame or photography."
}

```

## Validation before PR

146 unique IDs/slugs, exactly2 new records; previous144 records exactly preserved. Valid published locations, occupational/location filters and portrait mappings.146 permanent pages generated and deterministic check passed; directory/sitemap included. Public-page DOM, token DOM, Saved-filter, role-category, location-fit and portrait-mapping syntax checks passed. Existing assets copied with current-main Git blob SHA verification; no old artwork modified.

Pellova portrait233892 bytes; token23724 bytes. Vesrik portrait152606 bytes; token23526 bytes. Both portraits decode960x960 opaque RGB WebP; tokens280x280 RGBA, alpha0 at exterior edges and range0–255. Four sources decode1254x1254 losslessVP8L. Final960 artwork,280 tokens and70 previews visually reviewed for sharp detail, consistent identities/demeanor, intact heads/hair/ears, generous headroom, readable faces and complete frames with subtle dragon-only emblem. Pellova’s detailed scene exceeds approximate portrait-size target while preserving required quality75.

Local Chromium unavailable; required existing PR CI supplies native desktop1440/mobile375 card/profile containment/no-hover-crop, sharing/Session and actual token download checks. Merge gated on success. Production deployment and actual live pages/records/assets verified afterward in PR audit. Exactly15 intended files, no shared UI/storage changes.
