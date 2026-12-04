# Nightly NPCs — December 3, 2026

Thursday; area: Royal Courts and Noble Estates. Fresh main03c49261f1b8dd399499e63bd9466c5a37d8730d. No date branch/PR or published pair existed;142-record inventory inspected. Exactly two monster/adversary NPCs; one varied non-sinister professional and one developed sinister villain. Publication authorized.

## Selected concepts

- Orrath Slatewing — Hostile gargoyle estate roof sentinel; Royal Courts and Noble Estates: guards a storm-damaged roof walk, negotiates inspection and confronts forced entry. Non-sinister adversary.
- Sareth Goldriddle — Friendly sphinx court oath examiner, sinister developed villain; Royal Courts and Noble Estates: rigs oath trials to steal witnesses’ memories and secure her patron’s succession.

Independent secrets.choice draws from separate four-option pools, independent equal-probability3demeanor choices, no rerolls. Original gargoyle/sphinx concepts use public-domain monster archetypes without proprietary lore/stat blocks. Sareth has a succession goal, gratitude motive, memory-theft scheme, secretary/guards/patron resources, public full-wording contradiction and disc rescue mechanism. Both can negotiate or oppose the party; hostility trigger is explicit. Initial demeanor is independent of morality. No new location pages or broken links. Stable IDs/names/professions checked against142 records; no sphinx/oath-memory or gargoyle roof sentinel entry. Prior harpy herald, dryad maze steward, minotaur fencing master and vampire chamberlain inspected for distinctiveness.

## Draft for independent review

GM spoilers: altered oath, stolen memories, gilded disc and patron’s promise. All petitioners, witnesses and officials are adults. No graphic harm. Memories can be restored privately without exposing testimony. Monster anatomy retained in artwork: stone gargoyle head/horns/ears/wings; sphinx human head, lion forequarters and feathered wings. Public JSON unchanged pending review.

```json
[
  {
    "id": "orrath-slatewing",
    "slug": "orrath-slatewing",
    "name": "Orrath Slatewing",
    "ancestry": "Gargoyle",
    "role": "Estate roof sentinel",
    "group": "townsfolk",
    "subtitle": "A roof walk closed for good reason",
    "summary": "Orrath guards a noble estate’s roof walk with a stone scowl and curt challenges. Storm damage has loosened its parapet, and he refuses to let guests cross until a mason can inspect it.",
    "tableNote": "Fold your wings tightly, put a claw over the roof-door latch and demand a practical reason to enter. Say, “Your invitation does not mend stone. Tell me who is checking the parapet.” He is initially hostile, defensive and suspicious.",
    "personality": "Initially hostile and quick to challenge rank or entitlement; conscientious about the people below his post, literal about safety promises and willing to accept a sound inspection plan.",
    "motivations": "Keep guests and servants clear of falling stone, get the parapet assessed and retain a useful place in the household after years spent mistaken for an ornament.",
    "adventureHook": "A household steward asks the party to resolve a standoff before guests assemble for a rooftop reception. Orrath points out fresh cracks and a loose coping stone above the courtyard; a mason’s access ladder is locked in the stable yard. The party can find the keyholder, arrange an inspection from the secured inner landing or persuade the steward to move the reception into the great hall. Orrath offers to hold the roof door and warn workers below while the mason assesses the damage, and accepts relocation without insisting on an immediate repair. If strangers force the door or pull away the temporary braces, he bars the passage with his stone body and uses claws and beating wings to drive them back; he lets retreating people leave. A witnessed inspection and agreed closure end the confrontation without requiring anyone to destroy or deceive him.",
    "locationIds": [
      "great-hall",
      "courtyard",
      "stables"
    ],
    "locationFit": [
      "Noble estate roof walks",
      "Household roof-door landings",
      "Estate reception courts"
    ],
    "roleCategoryIds": [
      "military-authority"
    ],
    "locationFitCategoryIds": [
      "castles-estates"
    ],
    "tags": [
      "quest-giver"
    ],
    "imageAlt": "Animated slate-gray gargoyle estate sentinel with a broad carved face, amber eyes, short swept-back horns, pointed stone ears and tightly folded batlike wings, wearing a burgundy household sash with a plain brass clasp on a noble roof landing.",
    "portraitKey": "orrath-slatewing",
    "portraitFit": "contain",
    "image": "images/characters/orrath-slatewing.webp",
    "tokenImage": "images/tokens/orrath-slatewing-token.webp",
    "publishedAt": "2026-12-03T22:00:01-05:00"
  },
  {
    "id": "sareth-goldriddle",
    "slug": "sareth-goldriddle",
    "name": "Sareth Goldriddle",
    "ancestry": "Sphinx",
    "role": "Court oath examiner",
    "group": "townsfolk",
    "subtitle": "A warm welcome to a false hearing",
    "summary": "Sareth welcomes petitioners to a noble court’s oath chamber with patient questions and flattering reassurance. She secretly strips selected witnesses of the memories that could defeat her patron’s claim to succession.",
    "tableNote": "Offer a comfortable seat, praise a witness’s care and explain each question in a warm, helpful voice. Say, “Take your time, dear guest. We shall make certain the court understands you.” She is initially friendly and encouraging.",
    "personality": "Initially friendly, attentive and generous with reassurance; proud of orderly hearings but willing to erase inconvenient testimony while presenting herself as its protector.",
    "motivations": "Place the patron who rescued her from a ruined sanctuary in power and secure a permanent court office. She mistakes personal gratitude for a duty to control the succession, knowing that the witnesses have not consented to lose their memories.",
    "adventureHook": "An adult petitioner asks the party for help after a witness leaves Sareth’s private hearing unable to recall the estate’s earlier succession agreement. GM secret: her altered oath asks speakers to yield the memory behind any contested answer. Their recollections collect in a gilded oath disc beneath her forepaw while she sends the court a misleading transcript. A patron’s secretary selects witnesses, household guards enforce the hearing schedule, and the patron promises Sareth a permanent office. Her contradiction is her insistence that every oath be heard in full by all parties: reading her complete altered wording aloud before a public hearing reveals the concealed surrender clause and lets the party demand its removal. The original agreement survives in the household archive, and discarded transcript drafts name the targeted witnesses. Removing the disc from her carved hearing plinth and turning it face down releases the stored memories to their owners without revealing them to bystanders. The party can secure the archive copy, bring an independent witness or recover the disc before another hearing. Sareth offers a private restoration in exchange for silence, but only returning every memory and preserving the original testimony ends the scheme. If someone seizes the disc or threatens her patron, she blocks the chamber with her lion body and attacks with claws and wings; presenting the patron’s written promise alongside evidence of the harm can also force a negotiation about her loyalty.",
    "locationIds": [
      "great-hall",
      "private-residence",
      "gatehouse"
    ],
    "locationFit": [
      "Royal court oath chambers",
      "Noble succession hearings",
      "Household archive antechambers"
    ],
    "roleCategoryIds": [
      "scholars-magic",
      "military-authority",
      "underworld"
    ],
    "locationFitCategoryIds": [
      "castles-estates"
    ],
    "tags": [
      "antagonist"
    ],
    "imageAlt": "Friendly adult sphinx court examiner with a copper-brown human face, bronze eyes and short black curls, tawny lion forequarters and folded dark feathered wings, wearing a blue court mantle and resting a forepaw beside a gilded oath disc in a noble hearing chamber.",
    "portraitKey": "sareth-goldriddle",
    "portraitFit": "contain",
    "image": "images/characters/sareth-goldriddle.webp",
    "tokenImage": "images/tokens/sareth-goldriddle-token.webp",
    "publishedAt": "2026-12-03T22:00:00-05:00"
  }
]
```

## Contributor review

Independent contributor content_review30 approved before JSON integration: both Thursday monsters/adversaries fit Royal Courts and Noble Estates, consistent Hostile Orrath/Friendly Sareth, clear negotiation and combat triggers. Sareth has a distinct developed villain scheme with private memory restoration. Originality, names/IDs, supported fields, classifications, tags, published locations and spoilers pass. Markdown/JSON match; no required corrections.

## Artwork and prompts

Built-in image generation with approved Garran style reference, Brakka token frame and dragon-only site emblem. Sareth identity-preserving reframe increases headroom. Portraits and matching tokens retain monster anatomy and distinct demeanor. Four full1254-square lossless source WebPs retained under project/npc-packs/sources/nightly-2026-12-03/. Final960 opaque portraits quality75/method6 and280 true-alpha tokens quality80/method6 exported from full sources, no enlarged thumbnails.

```json
{
  "portraitprompt:orrath-slatewing": "Create one standalone square NPC Beta fantasy portrait of Orrath Slatewing, an animated GARGOYLE estate roof sentinel, recognizably a living carved stone monster, not a human in armour. Slate-gray stone skin with subtle weathering, broad squared carved face, amber eyes, short swept-back stone horns and pointed stone ears, tightly folded batlike stone wings rising no higher than horns. Hostile defensive suspicious scowl, closed mouth, no attack pose. Burgundy household livery sash with plain brass clasp crossing his stone torso. One claw rests on a simple roof-door latch below chest. Noble estate roof landing, distant sloped rooftops and parapet, secondary soft background. Match supplied Garran portrait STYLE ONLY: expressive ink contours, selective crosshatching, rich gouache colour, clear graphic shadows, believable stone-creature anatomy. Sharp PAINTED fantasy RPG illustration, not photographic, no cartoon. IMPORTANT wide centered waist-up framing: highest horn20% down square canvas, generous clear sky ABOVE head, complete horns/head/ears/folded wings and both shoulders safely within image. Props below face. Opaque square artwork, no border, text, labels, watermark, extra characters or enlarged thumbnail. Original full-size artwork for960px export.",
  "tokenprompt:orrath-slatewing": "Use case: compositing. Create one circular fantasy VTT character token of Orrath from image1, preserving exact slate-gray living stone gargoyle identity, broad carved face, amber eyes, short swept-back horns, pointed stone ears, hostile defensive scowl and burgundy sash/brass clasp. Sharp painted ink-and-gouache style. Frame HEAD and upper chest with complete horns/ears safely inside circle, breathing room; folded stone wing shoulders may appear behind but never protrude beyond circular border. Image2 Brakka token is exact frame reference: restrained thin antique brass concentric rings with burgundy/charcoal accents, three little diamond studs top/left/right and a small bottom round medallion. Image3 supplies ONLY red dragon silhouette for subtle bottom emblem, no letters. Subdued brown inner background; readable face at70px. Complete circle centered with transparent safety margin. Genuinely transparent alpha outside frame. No exterior shadows/scenery, text, name plaques, cropped horns/head/frame or photography.",
  "portraitprompt:sareth-goldriddle": "Create one standalone square NPC Beta painted fantasy portrait of Sareth Goldriddle, an adult female SPHINX court oath examiner. Clearly mythic sphinx anatomy: kindly copper-brown HUMAN WOMAN'S FACE with bronze eyes and short black curls, tawny LION forequarters and large lion forepaws, folded dark FEATHERED WINGS, no human arms. Warm friendly reassuring smile and attentive eyes, no sinister grimace; she appears welcoming. Blue medieval court mantle draped over shoulders/forequarters, unadorned without real religious symbols, no headdress. One lion forepaw rests beside a gilded round oath disc on a carved hearing plinth below face. Noble hearing chamber with distant stone arches and softly focused blue hangings, no other people. Match supplied Garran portrait STYLE ONLY: sharp expressive ink contours, selective crosshatching, rich gouache colour, clear graphic shadows, believable mythic anatomy, no photographic skin pores or camera textures or cartoon exaggeration. Wide centered upper-body/forequarters composition for quadruped, full face/curls/ears/folded wings visible; highest head point ONE FIFTH down square canvas,20% clear wall background ABOVE, both shoulders visible, props below face. Opaque square, no tight closeup, text, readable writing, labels, border, watermark or other characters. Full sharp original artwork for960px export.",
  "reframeprompt:sareth-goldriddle": "Use case: identity-preserve. Reframe this exact Sareth sphinx portrait slightly wider to provide18–20% clear wall ABOVE highest black curl, with complete head and more breathing room around folded feathered wings. Preserve this exact warm friendly copper-brown female human face, bronze eyes, short curls, tawny lion forequarters/forepaws, blue mantle, gilded oath disc, hearing plinth and noble chamber. No human hands or arms. Keep sharp expressive ink and rich gouache painted fantasy style, no photography. Only composition/background expansion changes, naturally expanded scene not padding. Opaque square artwork, no text, frame, extra characters or tight close-up.",
  "tokenprompt:sareth-goldriddle": "Use case: compositing. Create one circular fantasy VTT character token of Sareth from image1. Preserve exact friendly adult female sphinx identity: copper-brown human face, bronze eyes, short black curls, warm reassuring smile, tawny lion chest/forequarters, blue mantle, folded dark feathered wings. No human arms or hands. Sharp expressive ink-and-gouache painted fantasy style. Head and upper chest, all curls and ears inside circle with breathing room; feathered shoulders may show behind. Image2 Brakka token supplies exact approved frame: restrained thin antique brass rings with burgundy/charcoal accents, little diamonds top/left/right, small bottom round medallion. Image3 supplies only red dragon silhouette for subtle emblem, no lettering. Subdued brown inner background, face readable at70px. Complete centered circle and small transparent safety margin; genuinely transparent alpha outside. No text, name plaque, exterior shadow/scenery, cropped head/frame or photography."
}

```

## Validation before PR

144 unique IDs/slugs, exactly2 new entries, previous142 records exactly preserved. Valid published locations, occupational/location filters and portrait mappings.144 permanent pages generated and deterministic check passed; directory/sitemap included. Public-page DOM, token DOM, Saved-filter, role-category, location-fit and portrait-mapping syntax checks passed. Old assets copied with current-main Git blob SHA verification; no existing artwork modified.

Orrath portrait158810 bytes; token25200 bytes. Sareth portrait163040 bytes; token25786 bytes. Both portraits decode960x960 opaque RGB WebP; tokens280x280 RGBA, alpha0 at exterior edges and range0–255. Four sources decode1254x1254 losslessVP8L. Final960 artwork,280 tokens and70 previews visually reviewed for sharp painted detail, recognizable identities, complete heads/ears/horns, headroom, readable faces and intact circular frames with subtle dragon-only emblem.

Local Chromium unavailable; required existing PR CI supplies native desktop1440/mobile375 card/profile containment/no-hover-crop, sharing/Session and actual token download checks. Merge gated on required success. Production deployment and actual live profile/JSON/asset verification follow merge in PR audit. Exactly15 intended files; no shared UI or storage changes.
