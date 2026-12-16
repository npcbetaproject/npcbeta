# December 15, 2026 NPC batch

Area: Open-Air Marketplaces. Exactly one varied NPC and one developed sinister villain.

## Random selection

Python secrets.choice chose one concept from each four-item pool and independently drew each demeanor from Friendly, Indifferent and Hostile with equal probability. No rerolls.

```json
{
  "varied": "Human market snail seller needs help returning escaped breeding snails without harming nearby produce",
  "sinister": "Elf market moth breeder secretly releases cloth-eating moths to ruin rival cloth stalls and monopolize protective charms",
  "demeanors": [
    "Hostile",
    "Friendly"
  ],
  "pools": {
    "varied": [
      "Dwarf market nut roaster settles a dispute over a borrowed roasting pan",
      "Elf market sieve mender finds a wedding ring caught in a customer\u2019s flour sieve",
      "Goblin market button sorter reunites a ceremonial coat with its missing fasteners",
      "Human market snail seller needs help returning escaped breeding snails without harming nearby produce"
    ],
    "sinister": [
      "Elf market moth breeder secretly releases cloth-eating moths to ruin rival cloth stalls and monopolize protective charms",
      "Human market bird dealer traps singers\u2019 voices to stock valuable talking birds",
      "Gnome market toy boat seller uses moving miniatures to map homes for a kidnapping ring",
      "Dwarf market mirror polisher replaces reflections with obedient spies for a mercenary buyer"
    ]
  }
}
```

## Concepts

- Mirella Sedgepot — Hostile human market snail seller; Open-Air Marketplaces: recover escaped breeding snails without damaging neighboring produce.
- Eldren Velvetwing — Friendly elf market moth breeder, sinister villain; Open-Air Marketplaces: secretly ruins cloth stalls with bred moths, then sells the protective charms needed to keep them away.

## Drafts for independent review

GM spoilers: Eldren’s sabotage, methods and weakness below are intended for the game master.

### Mirella Sedgepot

- **id:** mirella-sedgepot
- **slug:** mirella-sedgepot
- **name:** Mirella Sedgepot
- **ancestry:** Human
- **role:** Market snail seller
- **group:** townsfolk
- **subtitle:** Small escapees beneath the stalls
- **summary:** Mirella sells edible snails from covered earthenware pots at an open-air produce market. She greets unfamiliar hands with suspicion after a loose lid lets her prized breeding snails escape beneath neighboring stalls.
- **tableNote:** Hold a pot close, inspect offered hands and interrupt anyone who reaches toward the stock. Say, “Mind your boots. You can help when you stop poking at everything.” She is initially hostile and defensive; careful work earns her grudging trust.
- **personality:** Initially hostile, sharp-tongued and suspicious of careless strangers; painstaking with her animals and quietly proud of remembering which customers prefer the smallest snails.
- **motivations:** Recover her breeding stock, protect her neighbors’ produce and prove that her modest stall deserves as much care as the expensive booths beside it.
- **adventureHook:** Mirella asks the party to watch their feet while she searches for six large, pale-shelled breeding snails. A cracked lid has let them follow a wet trail from her pot to the shaded undersides of two produce stalls. With the stallholders’ permission, the party can lift empty crates, place damp cabbage leaves beside the trail or hold back a handcart until the snails are gathered. Mirella recognizes her stock by the small blue dots painted on their shells; ordinary unmarked snails belong in the market garden, not her breeding pot. One marked snail clings beneath a melon crate due to leave with a customer, giving the party a reason to catch up with the cart and ask for a look. She snaps at anyone who drags a full crate through the trail, but accepts a careful plan and apologizes gruffly if she blamed the wrong person. Returning the six earns a savory supper, a sturdy covered pot and a market contact who notices where carts go.
- **locationIds:** market-square, general-store, courtyard
- **locationFit:** Open-air produce markets, Shaded stall rows, Market courtyard stalls
- **roleCategoryIds:** merchants-crafters
- **locationFitCategoryIds:** settlements
- **tags:** merchant, quest-giver
- **imageAlt:** Suspicious older human market snail seller with olive-brown skin, dark eyes and a gray-streaked dark braid, wearing a faded blue waistcoat, cream sleeves and mustard neckcloth, holding a lidded earthenware pot below her face at an open-air produce stall.
- **portraitKey:** mirella-sedgepot
- **portraitFit:** contain
- **image:** images/characters/mirella-sedgepot.webp
- **tokenImage:** images/tokens/mirella-sedgepot-token.webp
- **publishedAt:** 2026-12-15T22:00:01-05:00

### Eldren Velvetwing

- **id:** eldren-velvetwing
- **slug:** eldren-velvetwing
- **name:** Eldren Velvetwing
- **ancestry:** Elf
- **role:** Market moth breeder
- **group:** townsfolk
- **subtitle:** A welcome that comes with a ward
- **summary:** Eldren breeds decorative moths and sells cedar protection charms from a cheerful booth in an open-air cloth market. He secretly releases spell-bred wool moths into rival stalls so frightened traders will buy his exclusive protection contracts.
- **tableNote:** Welcome newcomers by name if possible, offer a seat and admire the weave of a cloak before showing a charm. Say, “Lovely cloth. Let me help you keep it that way.” He is initially friendly, helpful and eager to explain his craft.
- **personality:** Initially friendly and attentive, delighted by delicate wing patterns and generous with useful advice; he treats the livelihoods he destroys as an acceptable price for making his own workshop indispensable.
- **motivations:** Win exclusive moth-protection contracts across the cloth market and finance a permanent breeding house after a wealthy patron withdrew support. He wants his craft respected, but chooses sabotage and dependency rather than earning the traders’ trust.
- **adventureHook:** A cloth seller asks the party why fresh holes appear only in stalls that refuse Eldren’s protection contract. GM secret: his spell-bred adult wool moths can consume woven cloth overnight. A paid runner hides release boxes beneath sample tables, while Eldren keeps the breeding cages in a rented storeroom and records each targeted stall beside the next sales visit. He plans a larger release before the seasonal cloth fair, when traders cannot afford to close. His genuine cedar-core charms repel the moths, but that is also his weakness: a continuous line of fresh cedar shavings keeps them from crossing it. The party can borrow a charm, compare it with shavings from a woodcarver and surround an affected table before collecting the moths in a covered box. A runner’s delivery list, matching release boxes and the marked sales book connect the damage to his booth. Securing the breeding cages prevents another release without harming the ordinary decorative moths he also raises. Eldren offers free protection to one stall for silence; the party can instead demand every release box, protect the runner’s testimony and arrange independent cedar supplies for the market. His wish to exhibit his finest harmless moths at the fair gives him a reason to negotiate, though admiration does not repair the cloth he destroyed.
- **locationIds:** market-square, storeroom, woodcarvers-workshop
- **locationFit:** Open-air cloth markets, Moth display booths, Market breeding storerooms
- **roleCategoryIds:** merchants-crafters, underworld
- **locationFitCategoryIds:** settlements
- **tags:** merchant, antagonist
- **imageAlt:** Welcoming mature male elf market moth breeder with deep brown skin, amber eyes, long pointed ears and silver hair swept into a low braid, wearing a teal coat with ochre trim and holding a small closed mesh-sided moth case below his face at an open-air cloth market.
- **portraitKey:** eldren-velvetwing
- **portraitFit:** contain
- **image:** images/characters/eldren-velvetwing.webp
- **tokenImage:** images/tokens/eldren-velvetwing-token.webp
- **publishedAt:** 2026-12-15T22:00:00-05:00

## Review

Independent review by content_review30 approved both entries before JSON index integration: demeanor consistency, developed villain, originality against 166 records, names/IDs, supported fields, classifications, tags, published location references and portrait descriptions passed. Markdown and JSON match. No required corrections.

## Artwork

Built-in image generation used. Final portraits and tokens inspected for identity, demeanor, complete heads and matching approved style/frame. One framing correction per portrait added generous clear headroom. Exact exports derive from native 1254×1254 PNGs; four lossless WebP sources retained.

Final source paths:

```json
{
  "portraits": {
    "mirella-sedgepot": "generated_images/exec-3ff7efb8-ef24-43a5-b48e-7f6e59879f2c.png",
    "eldren-velvetwing": "generated_images/exec-df5f8dc9-1d9a-4d50-9076-865f8ee8ce78.png"
  },
  "tokens": {
    "mirella-sedgepot": "generated_images/exec-f2c2ef63-636a-430c-a4cf-c59ead0e3848.png",
    "eldren-velvetwing": "generated_images/exec-cd0afd48-2cb3-4908-a59a-27875dc8e972.png"
  }
}
```

Prompts:

```json
{"portraits":{"mirella-sedgepot":"Use case: stylized-concept. Asset: one standalone square NPC Beta fantasy RPG portrait. Image1 Garran Vey is STYLE REFERENCE ONLY, not identity. Mirella Sedgepot, older adult human female market snail seller, olive-brown skin, dark eyes, gray-streaked dark hair in one complete braid. Faded blue waistcoat, cream sleeves, mustard neckcloth, practical medieval clothes. Initially HOSTILE: suspicious guarded sideways look, firm closed mouth, defensive protective posture, not smiling or violent. Holds a lidded earthenware snail pot BELOW her face, hands natural. Soft secondary backdrop of outdoor produce market stalls, cloth awnings, baskets and damp paving; NO OTHER CHARACTERS. Expressive ink contours, selective crosshatching, rich gouache colour, clear graphic shadow shapes and believable anatomy matching Garran style. Wider WAIST-UP square framing, both shoulders and hands within frame; full head, hair, braid and ears intact. Highest hair point 20% below top edge, top fifth clear background ABOVE head, face upper-middle. Sharp full-size painted fantasy illustration, opaque edge-to-edge. No photographic pores/camera texture, exaggerated cartoon, cropped hair/head, tight closeup, text, labels, border, watermark or montage.","eldren-velvetwing":"Use case: stylized-concept. One standalone square NPC Beta fantasy RPG illustration. Image1 Garran Vey is STYLE ONLY, NOT identity. Eldren Velvetwing, clearly mature adult male elf market moth breeder, deep brown skin, amber eyes, LONG complete pointed ears, silver hair swept back into low braid. Teal coat with ochre trim, grounded medieval craft clothing. Friendly warm welcoming smile, helpful attentive expression, not sinister or aggressive. Holds a small closed mesh-sided wooden moth case below his face. Soft secondary open-air cloth-market setting with folded fabrics, awnings and a few subdued decorative moth displays, NO OTHER CHARACTERS. Match expressive ink contours, selective crosshatching, rich gouache colour and graphic shadow shapes, believable anatomy. WIDE waist-up framing, BOTH shoulders and hands within square. Entire head, all hair and both ear tips intact. CRITICAL: topmost hair point at 20% down from top canvas edge; entire TOP FIFTH is clear market backdrop above head. Face upper-middle, not huge closeup. Sharp painted fantasy art with opaque edge-to-edge background. No photographic pores/lens texture, exaggerated cartoon, crop, labels, text, frame, watermark or montage."},"framingEdits":{"eldren":"Use case: identity-preserve. Correct only composition of this exact Eldren Velvetwing portrait. Preserve recognizable mature elf face, warm welcoming smile, deep brown skin, amber eyes, entire long pointed ears, silver low braid, teal/ochre coat, mesh moth case and ink/gouache illustration style. Make figure slightly SMALLER and LOWER in square so highest hair point lies 20% below top edge, leaving top fifth clear outdoor-market backdrop ABOVE him. Full head/hair/ears/shoulders/hands and case remain within square. Extend coherent cloth-market background naturally, opaque edge-to-edge. No text, border, people, photorealism or identity changes.","mirella":"Preserve exact identity and suspicious expression; recompose wider/lower with entire top fifth background above head, full shoulders/hands/pot inside square."},"tokens":{"mirella-sedgepot":"Use case: identity-preserve. Create one circular virtual tabletop token of Mirella Sedgepot. Image1 FINAL PORTRAIT is exact identity reference: older human female, olive-brown skin, dark eyes, gray-streaked dark braid, suspicious hostile expression, faded blue waistcoat, cream sleeves, mustard neckcloth. Preserve recognizable face, expression, hair and clothes in the same sharp ink/gouache fantasy style. Image2 approved Brakka token is FRAME/LAYOUT reference: restrained antique brass, burgundy and charcoal circular border, three diamond accents, small bottom medallion. Image3 site logo supplies DRAGON HEAD ONLY for medallion. Center readable head and upper chest with complete head, hair, ears, braid inside circle. Entire border inside square with small transparent safety margin. Subdued interior background; genuinely TRANSPARENT exterior with no shadow or scenery. Bottom emblem only SMALL red dragon head, no lettering, NPC Beta text, nameplate or watermark. No pot needed. No photo texture or cartoon exaggeration; sharp at280px.","eldren-velvetwing":"Use case: identity-preserve. Create one circular virtual tabletop token of Eldren Velvetwing. Image1 FINAL PORTRAIT exact identity reference: friendly mature male elf, deep brown skin, amber eyes, LONG complete pointed ears, silver low braid and neat silver beard, warm welcoming smile, teal coat with ochre trim. Preserve recognizable identity, expression and clothes in the same expressive ink contours, selective crosshatching, rich gouache fantasy style. Image2 approved Brakka token frame/layout: restrained antique brass, burgundy and charcoal circular border, three diamond accents and subtle bottom medallion. Image3 site logo DRAGON HEAD ONLY in that medallion. Readable centered head and upper chest, complete hair/ears/braid within circle; do not clip long ear tips. Entire border within square with small transparent safety margin. Subdued interior background; genuinely transparent exterior with NO exterior shadow/scenery. Only SMALL red dragon head at bottom, no text, lettering, NPC Beta name, nameplate or watermark. No prop needed. Sharp at280px, not photographic/cartoon."}}

```

## Validation before PR

Generated pages check, JavaScript syntax, public-page, token DOM, Saved filter, role and location category DOM checks passed. Exactly 168 unique records; all 166 previous records unchanged. Exactly 15 intended files changed. Classifications, published location IDs and shared portrait mappings passed.

Both portraits visually reviewed at 960px: sharp full artwork, complete heads and generous clear headroom. Both tokens reviewed at native 280px and 70px preview: recognizable faces, full head/hair/ear tips, complete circular border and subtle dragon-only emblem.

- Mirella: opaque RGB 960×960 WebP portrait, 237,246 bytes; transparent RGBA 280×280 WebP token, 23,792 bytes.
- Eldren: opaque RGB 960×960 WebP portrait, 212,724 bytes; transparent RGBA 280×280 WebP token, 24,558 bytes.
- Portrait quality 75/method 6; token quality 80/method 6. All fully decode; token alpha spans 0–255 and every exterior canvas edge is transparent. Portrait size target is not a cap; full artwork retained at required quality.
- Four native 1254×1254 lossless WebP sources retained. No enlarged thumbnails, placeholders or application/storage changes.

Native Chromium is unavailable locally. Existing PR CI supplies required 375px/1440px uncropped card/profile, token-download and Session checks. Merge only after required CI success, then verify the exact production deployment and live record/profile/asset responses.
