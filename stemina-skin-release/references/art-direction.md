# Art direction and prompts

Use the current approved images as visual inputs. The Christmas descriptions below are worked examples. Change their season, setting, emotion, accessories and palette together for a different release. Keep the original wordmark and character identities. Save the exact prompt, reference filenames and chosen output beside the local exports.

## Set the art direction

- Write a one-sentence event. For Aussie Christmas, the Champions have taken their science kit to an Australian beach on a hot December morning. The sun comes from the upper left, light bounces off sand and the water is turquoise. Christmas comes through red hibiscus, gold baubles and palm lights. Exclude winter clothes, snow and ice.
- Give each crop a job. The avatar identifies, the cover sets the scene, the announcement shows action and the two backgrounds leave room to work. Use crisp pixel art for the mark and its accessories. Match the existing dimensional, softly lit game illustrations for Champions.
- Prompt one composition at a time. State the aspect ratio, subject size and location, gaze, body language, protected area for live UI and what must stay unchanged. Use the approved scene as a reference for the next shot. Check actual output dimensions and focal points before exporting. Recompose a bad crop instead of stretching the file.
- Direct the face as part of the action. Change eyelids, brows, mouth, head angle and the object of attention. Compare thumbnails without captions. If each looks like the same front-facing smile, redo the expression before making variants.

## 1. TikTok and LinkedIn avatars

For the STEMina accounts, start with `design/shared/assets/stemina-wordmark/original/midnight/STEMina.png` or the approved light equivalent. Keep the orange rising S, violet trophy T, three-tier E, two-colour M, white flag and lowercase ina intact. Place the original wordmark over the finished background. Generating lettering can damage the pixel shapes.

```text
Make one full-bleed square background for the supplied STEMina pixel mark. Use the mark as a palette and scale reference only. Keep a perfectly quiet midnight navy #141D35 band across the middle from 33% to 67% height, with no visible panel or seam. Above it, centre a small gold Christmas star with two palm fronds and tiny festive lights at y=22%. Below it let a curling turquoise pixel wave rise from the bottom to y=76%, edged with three tiny warm glints. Clean stepped 16-bit silhouettes. Make the corners expendable for a circular crop. No lettering, logo, frame, ring, rounded corners, app icons or watermark.
```

Centre the mark at its native aspect ratio, starting near 90% of canvas width. The previous TikTok layout used 988 px on a 1080 px square. Export `avatar-square.png` at 1080 × 1080 with a complete background. Derive `avatar-circle.png` by masking the same square into a centred circle with transparent corners. Keep both. Upload the square where the platform does its own cropping. Inspect at 32, 64 and 360 px on white and navy. Reduce the mark if the S or a touches the circle. Check that no rectangle from the source is visible behind it.

For a [LinkedIn Page logo](https://www.linkedin.com/help/linkedin/answer/a563309), also export a 400 × 400 square. For a [personal LinkedIn profile](https://www.linkedin.com/help/linkedin/answer/a1377087/profile-photo-guidelines-and-conditions), use the person's supplied likeness. If a portrait is missing, request the source and continue with the other assets. Keep personal source files private.

```text
Edit the supplied portrait for a square profile picture. Preserve this person's identity, facial proportions, expression, complexion and recognisable hairstyle. Keep the head and shoulders inside a centred circular crop. Limit the summer Christmas treatment to a softly lit coastal background and a small festive accent on the clothing. Leave the face unobstructed. No text, frame or platform logo.
```

## 2. LinkedIn cover

Check the destination before final export. For STEMina, default to the company Page. If both accounts are in scope, render two compositions. Check the current official size links when preparing a new release.

| Destination | Export | Composition |
| --- | --- | --- |
| [Company Page](https://www.linkedin.com/help/linkedin/answer/a563309) | `linkedin-page.jpg`, 1512 × 256, up to 3 MB | Protect the centre, leave both ends and the bottom right expendable |
| [Personal profile](https://www.linkedin.com/help/linkedin/answer/a568217) | `linkedin-profile.jpg`, 1584 × 396, under 8 MB | Leave room for the profile picture at lower left |

```text
Compose a continuous, very wide horizontal coastal panorama for a LinkedIn Page. The final window is 1512 by 256. In the middle strip show Pip in red goggles lifting a sparkling teal flask and a curious koala leaning over a striped board to look at it. Space their faces across the middle half, just above the horizon. Let palm leaves and baubles frame the outer edges. Keep the entire lower left, far right and bottom corners free of essential detail. No generated text, interface, mockup or logo. Match the supplied scene's daylight, materials and costumes.
```

If the generator cannot output this ratio, request a wider view with spare sky and sand, then export the intended window at native proportions. Check the actual crop before approving faces. For the personal variant, move the subjects into the centre-right of a 4:1 frame. Add any approved copy or logo as a separate layer. Review the avatar and banner together at phone and desktop widths.

## 3. Landing announcement and background

**Announcement.** Make a 2:1 action illustration. The Christmas example is `design/shared/assets/christmas/surf.webp` at 960 × 480. It supplies the artwork on the left of a live banner, the picker and the Play tile. The banner itself is responsive HTML.

```text
One wide 2:1 action shot. The koala in a red hibiscus shirt and a Santa cap rides a red and cream board. Catch the instant a wave lifts the board. Eyes squeezed into joyful arcs, cheeks raised, chin up, mouth open in a real laugh, paws wide for balance. Centre the face just above mid-frame. Show the full board and the curl of a teal wave. Keep the top of the hat and ears inside the crop. Sunlit tropical beach, polished 3D game art. No writing, buttons, UI or watermark.
```

At desktop size the art window can be as shallow as 280 × 76. Move the background focus to the eyes. Fade the art into a solid or patterned colour under the headline. Render “New skin”, the release name, unlock level and “Try it” as live text. At 320 px prioritise the action and title. Preview mode needs “Exit preview” and “View in Play”.

**Background.** The Christmas example is `beach.webp` at 1672 × 941. Keep the title, question field, suggestions, disclaimer and navigation separate.

```text
Edit the supplied beach into a single 16:9 homepage scene. Place a decorated palm and gifts along the far left. At the far right the same koala has just recognised the visitor. Tilt its head, curl one cheek up into a wink and wave with one paw while the other steadies the upright surfboard. Keep both ears and the waving hand in frame. Preserve the central 56 percent as open blue sky, distant water and smooth sand for the live interface. No central props, captions, controls or snow.
```

## 4. Play and the entire Champion roster

**Dashboard.** The Christmas example is `play.webp` at 1402 × 1122. Give the second character a reason to be there.

```text
Recompose the beach as a 5:4 game dashboard. Keep the original camera distance and natural sunlight. Low on the left, Pip proudly raises a bubbling flask. On the far right the koala turns towards it, one eyebrow raised, lips rounded in surprise, one paw under the chin. Their eye lines meet across the empty middle. Save the middle 55 percent for an input field. Leave the upper area open for player stats and a question. Keep bodies clear of the centre, feet on the same sand plane and both faces visible in a short mobile crop. No UI or text.
```

**Champions.** “Champions” on Landing and “Companions” in Play refer to the same roster. Inspect each original `apps/web/public/assets/comp-<id>.png` first. A costume should still read in the head-and-shoulders crop. Match identities through changes of pose.

| Character | Preserve | Example summer detail and expression | Small clothing motif to try |
| --- | --- | --- | --- |
| Kora · Koala | Purple eyes, tuft and calculator | Hibiscus cap, knowing wink | Round ears above a calculator tracing a curve |
| Pip · Platypus | Bill, flat tail and flask | Red goggles, delighted by a bubble | A single bubble balanced on the bill |
| Quinn · Quokka | Round ears and atom | Elf visor, eyes creased with laughter | An atom spinning on a raised paw |
| Echo · Echidna | Spines, magnifier and leaf | Hibiscus in the quills, intent gaze | A butterfly on a long upturned snout |
| Dig · Wombat | Hard hat, incisors and battery | Ribbon on the battery, determined grin | A hard hat between two paws lifting a battery |
| Sage · Kookaburra | Long bill, blue wing spots and book | Star lei, beak open in a laugh | An open book with wing-shaped pages |
| Frost · Little penguin | Blue eyes and thermometer | Red goggles and float, focused side glance | A diving penguin in a striped float |
| Dash · Dingo | Tall ears and protractor | Surf lifesaver singlet, competitive smirk | A leaping dingo over a protractor |
| Spark · Possum | Curled tail and magnet | Flower and circuit top, mischievous glance | A curled tail cradling a magnet |
| Lotl · Axolotl | Frills, glasses and DNA | Tropical dress, astonishment | Round glasses framed by six frills |
| Cleo · Cockatoo | Yellow crest, headphones and cards | Red headphones, playful wink | A swept crest rising above headphones |
| Cap · Kangaroo | Joey, pouch and flag | Sun visor, proud look towards the joey | A joey waving the team pennant |

```text
Costume edit for the four supplied original full-body characters. Produce one transparent square PNG with four equal cells, two rows by two columns, in reference order left to right then top to bottom. Keep each identity, prop, species, proportions and fur or feather texture. Give each the individual costume and expression in the four attached direction lines. Show the complete figure, including toes, tails, ears and props, at about 80 percent of its cell height. Leave real transparent gutters on all sides. No cut lines, labels, backing panels, ground shadows or white outlines.
```

Append the identity and costume directions for the four characters to the prompt. Reserve the motif column for separate merchandise studies. Approve the full figures first. Reuse them for a separate portrait pass and a reaction pass. A tiny face cut from a full body loses the details that make the outfit recognisable.

### Portrait sheet

```text
Use the four approved costumed figures in the first image as identity references. The second image is an original in-game portrait showing the intended crop. Make one transparent square with two rows of two equal cells, in the same order as image one. Frame each head and a short collar at the same scale. Keep the full ears, crests and seasonal headwear. Bring the eyes towards the viewer and give each a distinct welcome, from an amused raised brow to a toothy grin. Keep the face readable at 44 px. Leave transparent gutters. No floating props, severed hands, circles, panels, text or shadows.
```

### Signature moves

Write a different three-beat action for every Champion before generating the art. Compare against `design/shared/champions/README.md`. Keep the character recognisable across outfits and give the seasonal version its own story. For example, Classic Pip adds a drop to a flask, recoils and laughs through a foam moustache. Summer Pip blows a bubble, leans back and balances it on the bill. Give Spark weight on the tail and Cleo a wing balance. Avoid twelve versions of a raised fist.

Use the same column order on three separate 4:3 sheets per group. Supply the four approved costumed figures each time. Append four individual directions to the first two prompts.

```text
Draw twelve full figures on a transparent four-column, three-row sheet. Each column follows one supplied character through a move. Top row shows anticipation and gaze. Middle row shows the decisive action with a distinct silhouette and a visible change of balance. Bottom row shows the landing or payoff. Preserve proportions, clothing, prop count and lighting down each column. Fit ears, wings, tails and all props inside each square with transparent gutters. No shadow, scenery, text or cell borders.
```

### Facial acting

```text
Draw twelve close-ups on a transparent four-column, three-row sheet. Use one character per column. Show the entire head and a short costume collar. Top row studies a hard question. Middle row reassures a learner after a miss. Bottom row celebrates a correct answer. Change eyelids, brows, gaze, ear angles, head tilt, cheeks and mouth shape with each beat. Give each species an individual response. Make each expression readable at 32–44 px. Keep transparent gutters around every crest and ear. No words, circles or background.
```

### Modelling reference

```text
Use one supplied figure per column on a transparent four-column, three-row sheet. Draw a relaxed neutral stance directly from the front, in strict profile facing right, then directly from the back. Hold camera height, scale, head size and floor line constant. Keep arms or wings clear of the torso. Reveal tail roots, costume seams, straps, markings and footwear. Keep worn accessories consistent. Omit handheld props and action effects. No perspective exaggeration, scene, labels or grid lines.
```

Inspect actual cell boundaries. Check for crossed cells, extra limbs, duplicate accessories and clipped props against pale and dark backgrounds. Redraw any affected cells and remove cloudy backing before exporting. Save lossless individual drawings by roster ID and outfit. Record column order and prop motion. Check alignment and resolve differences between views before using them for a rig. Distinguish illustrated poses from rendered animation and measured model views.

Export runtime WebPs to `design/shared/assets/<skin>/champions/<roster-id>-<pose>.webp`. Use `ready`, `action`, `finish` for the full figures and `focus`, `encourage`, `cheering` for the close-ups. Preserve the neutral portrait, outfit, travel, thinking and victory art. Keep `front`, `side` and `back` in the design pack only.

## 5. Logo decoration

Use the original 720 × 146 logo box. Put the decoration in its own transparent SVG aligned to `.skin-wordmark::after`. The Christmas example adds a cap above S, lights and a palm above ina. Draw accessories only. Check the light and dark marks in the header, sidebar and compact phone view without changing line height or intercepting clicks.

## 6. Champion apparel and merchandise

Pick a moment a player remembers. For example, summer Pip leans back to catch a bubble in Play. The same bubble on the tip of the bill can be a small chest emblem. The full balancing pose can span the back of a tee. A tournament edition can add the year and team on a sleeve while keeping Pip recognisable. A player could also wear the hibiscus pattern from Pip's shirt without a large character print.

For each skin, keep the highest-resolution standalone figure, the original motif or garment pattern when available, the palette and the pose reference together under the Champion ID. Keep the wordmark, event text and background separate so a future collection can reuse the character. Record the native pixel dimensions. Preserve editable source files when available.

### Small emblem prompt

```text
Use the supplied [Champion] in [pose] as the identity reference. Draw a standalone one-colour emblem for the left chest of a [garment]. Keep [distinctive silhouette] and [one telling detail from the move]. Use broad filled shapes and clear negative space. Check that the gesture reads with no character name. Transparent background. No garment, lettering, texture, lighting effects or mockup.
```

### Back graphic prompt

```text
Show [Champion] at the instant [specific action from Play]. Preserve the approved face, proportions, outfit and prop. Use [seasonal colours] and repeat the shape of [chest motif] in the action. Keep the silhouette intact, including the feet and tail. Compose one isolated graphic for the supplied back panel. Leave event lettering for a separate layer. No interface, scenery, garment or framing box.
```

When preparing a physical item, compare the artwork at its intended placement size on light and dark fabric. Use the supplier's template and process requirements. Redraw from the approved reference when the game crop lacks detail. Keep mockups, print artwork and embroidery stitch files clearly labelled. A screen preview alone cannot establish print or stitch quality.
