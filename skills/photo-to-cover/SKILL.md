---
name: photo-to-cover
description: "Turns one photo (person, pet, travel shot, product, food, artwork) into an editorial magazine or poster cover: giant title type that interlocks with the subject, a strong colour field, and one or two quiet small lines. Pick a numbered style from the 40-style catalogue or let the skill recommend three. Works two ways: a ready prompt for an image model (GPT Image, Gemini/Nano Banana, Canva, Midjourney) that keeps the subject faithful, or an exact HTML/CSS composite rendered to PNG when the words must be spelled perfectly. Use for 'make this a magazine cover', 'poster from my photo', 'cover for my post / playlist / portfolio / travel album', 'birthday/anniversary cover', 'product cover', 'show me cover styles', or any request like the WILD / LOOK / MUSE / RIVIERA style covers."
---

# Photo to Cover

One photo + one word + one style = a cover that looks art-directed.

The look in every good example is the same three moves:
1. **One huge word** (the masthead) sized to the frame, not to the text box: it bleeds off edges, stacks vertically, or splits around the subject.
2. **The subject interlocks with the type**: the frog's head sits *in front of* "WILD", the dune slope cuts *through* the letters, the wave is sliced by "TIDE". Depth is the whole trick.
3. **Everything else is whisper-small**: a date, a tagline, a list of names, in tracked caps or small italic. Never a second big element.

## Step 1. Intake (ask only what is missing)

| Ask | Default if not given |
|---|---|
| The photo | required (or a description to generate one) |
| Style number, or "recommend" | recommend 3 (see Step 2) |
| Where it's used | social post → 3:4 portrait |
| Masthead word + small line(s) | suggest 3 one-word mastheads from the photo's mood |
| What must stay true | faces, pet fur and markings, product shape and label, building outline |
| Ratio | 3:4 cover; 1:1 playlist/album; 4:5 Instagram; 9:16 story; 16:9 banner |

If the user gives only a photo: "Here are three styles that fit, and why", then build the one they pick.

## Step 2. Pick the style

Read `references/styles.md` for the full catalogue (40 numbered styles in 8 families). Match on the photo, not on taste:

- **Subject has a clear silhouette against a plain area** (portrait, pet, product) → layered masthead behind subject: 01, 02, 11, 13.
- **Strong diagonal or horizon** (dunes, waves, roads, stairs) → split or diagonal type: 05, 06, 21, 22.
- **Lots of empty sky / snow / wall** → whitespace and tiny or vertical type: 17, 18, 19, 23.
- **Busy, colourful photo** → a solid colour bar or panel holds the type: 07, 24, 25.
- **Black-and-white or moody** → monochrome + one accent colour: 14, 15, 16, 31.
- **Object on dark** (glass, jewellery, instrument, perfume) → dark luxe: 08, 09, 32, 33.
- **Celebration** (birthday, graduation, family) → 26–30.
- **Food, flowers, crafts** → 34–37. **Music** → 31–33, 38. **Fun / pets** → 38–40.

When recommending, give three styles that differ a lot (e.g. one loud, one quiet, one dark) and one sentence each on why.

## Step 3. Choose the route

**Route A: image model** (best for depth effects, re-lighting, fixing a weak photo). Fill the template below. Text may be misspelled; check it.

**Route B: exact composite** (best when words, names, dates or a brand must be perfect, or for a series). Build an HTML page and render it with Playwright. See "Route B" below.

**Hybrid (recommended for client work):** Route A without any text ("leave the top 40% as clean flat colour, no text"), then Route B to set the type.

### Route A prompt template

```
Editorial magazine cover, {ratio} portrait.
SUBJECT: use the attached photo. Keep {what must stay true} exactly as in the photo;
do not change the face, species markings, product shape or label.
STYLE {nn} {style name}: {style recipe from references/styles.md}.
MASTHEAD: the word "{WORD}" in {typeface feel}, {colour}, {placement},
letters so large they touch or bleed off the edges; the subject overlaps
the letters at {where} so the type sits behind the subject.
SMALL TEXT: "{line}" in tiny {tracked caps / italic serif}, {placement}.
PALETTE: {2-3 colours}. LIGHT: {light}. Finish: {grain / gloss / paper}.
Clean, print-ready, no extra text, no watermark, no logos, no borders.
```

Write the exact words in quotes and keep them to 1–8 characters for the masthead; long words are where models misspell. After generation, check every letter, the face/subject against the original, and that nothing important is under the type.

### Route B exact composite

1. Cut the subject out (Canva `remove-background`, `rembg`, or ask the image model for a transparent-PNG cutout). Keep the original too.
2. One HTML file at the target size (e.g. 1086×1448 for 3:4), layers in this order:
   `background colour/photo` → `masthead text` → `subject cutout` (this is what makes the subject sit in front of the letters) → `small text`.
3. Masthead: `font-size` in vw-like units of the frame, `line-height: .8`, negative `letter-spacing` for grotesques, `writing-mode: vertical-rl` for side titles, `overflow: hidden` on the frame so bleed is clean. Use Google Fonts: Anton / Archivo Black / Bebas Neue (heavy sans), Playfair Display / Bodoni Moda / DM Serif Display (high-contrast serif), Cormorant (light italic), Permanent Marker (brush), Space Grotesk (small caps lines).
4. Render: `page.screenshot({ path: 'cover.png' })` with `deviceScaleFactor: 2`.
5. For a series, keep font, colours and title position fixed; swap only the photo and word.

## Step 4. Quality check before handing over

- [ ] Masthead spelled right and readable at phone thumbnail size (≈200 px wide).
- [ ] Subject overlaps the type in at least one place (or the style is deliberately flat).
- [ ] Face, eyes, pet markings and product label match the original photo.
- [ ] No more than one big element; small text is really small (≈1.5–2.5% of height).
- [ ] At most 3 colours plus the photo; the type colour is sampled from or opposes the photo.
- [ ] Nothing critical (eyes, logo) is covered by text.
- [ ] Ratio and resolution match where it will be posted.

## Rules

- Use the user's own photos or generated images. Don't paste real magazine names, logos or brand marks onto a cover unless the user owns them; mastheads are generic words (WILD, LOOK, MUSE).
- Don't change a real person's identity, body or skin tone unless asked.
- For client and E82 work, follow the brand's fonts and colours over the catalogue's.

Credit: idea inspired by the open-source "百变封面设计师" (Versatile Cover Designer) concept by @VaneAILab. The catalogue, recipes and workflow here are written fresh.
