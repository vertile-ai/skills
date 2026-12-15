---
name: stemina-skin-release
description: Prepare a STEMina seasonal skin or release pack. Use for themed TikTok and LinkedIn avatars, LinkedIn covers, Landing banners and previews, Play Champion costumes, Champion apparel and merchandise artwork, or a gated skin launch and rollback with Vertile Flags.
---

# STEMina skin release

Champions are the recurring characters at the heart of STEMina. A learner should recognise the companion they study and compete with on a shirt, in a tournament or in a new season. Start with a moment from Play that a player might want to wear.

Follow the requested scope. An art brief can end with the exports. A request to wire and test a skin ends with rollout off. Publishing social assets, deploying code and enabling a live flag are separate actions requiring their own authorization.

## Start with the release

1. Locate the STEMina checkout and inspect its current skin catalogue, wordmark, Champion roster and previous release in the actual UI. Paths below are relative to that checkout. Keep work in the current branch.
2. Establish the public name, stable ID, flag key, audience, local season, palette, recurring props and unlock rule. Carry forward any approved choices. For example, **Aussie Christmas** uses `christmas` and `play.christmas-skin`. It takes place in the Australian summer on a December beach with teal water, red hibiscus and gold decorations. Avoid snow, ice and winter clothing.
3. Choose one visual reference per character and one scene for colour and lighting. Describe what each character is doing, where they look and what just happened. Compare the faces side by side before exporting. A hero mascot is only one member of the roster.

## Make the release pack

Use [Art direction and copy-ready prompts](references/art-direction.md) for the chosen surfaces. Start with a square avatar and a scene, then use them as references for the rest. For a full release, deliver each row.

| Surface | Deliverable | Visual check |
| --- | --- | --- |
| TikTok and LinkedIn | Full-bleed square master, circular PNG of the same composition and platform exports | Read the first and last letter or recognise the face at thumbnail size |
| LinkedIn | Dedicated Page cover or personal cover for the intended account | The subject survives the avatar overlay and mobile crop |
| STEMina logo | Light and dark originals with a separate seasonal decoration | Preserve all seven letters, the flag and the navigation bounds |
| Landing announcement | Action artwork, live release title, level and working preview action | The focal point survives the narrow strip, card and swatch crops |
| Landing background | Wide scene with a clear central area for the real headline and composer | Check the homepage, a tool page, the preview link and exit |
| Champions | Costume, portrait, character-specific move in three poses, three expressive close-ups and front, side and back views for every ID in `packages/shared/src/companions.ts` | Compare all twelve across Landing and Play. Check each silhouette, expression, prop and action against Classic |
| Future apparel and merchandise | Retain the approved standalone character art and identify a small motif from each Champion's move | Hide the name and event branding. Check that the motif still recalls the character and the moment in Play |
| Play | Dashboard artwork and announcement, Profile tiles, Companions, tutor, Arena and study surfaces | Check an earned and a locked character, a non-Koala selection, the answer flow and return to Classic |

For a clothing brief, use [Champion apparel and merchandise](references/art-direction.md#6-champion-apparel-and-merchandise). A skin release can preserve the source art and motif notes without commissioning samples or launching a product.

## Wire and prove the release

Use [Implementation, flags and verification](references/release.md) for the code map, registration, local commands and rollout sequence. Keep Dark Mode and Light Mode available from the start. Public preview, skin unlock and Champion ownership are three different decisions. Selecting a skin changes appearance without granting a character, perk or XP.

Vertile Flags has two choices. **Production** uses `stemina/production`. **Local** uses `stemina/development` and is shared by developers. Keep those set IDs when adding a flag. For a private rehearsal, use an isolated local copy of the development set and demonstrate **off → on → off** on one build. Include the invalid direct request while off and the low-level player while on. Leave hosted values untouched during QA. Distinguish prepared, deployed and enabled in the handoff.

## Hand off

Show the square and circle together, the cover, the actual Landing announcement and preview, the full Champion lineup and the equipped Play screen at phone and desktop sizes. Give the user the export paths, the tested flag key and environment, the unlock condition, observed results and any unverified surfaces. Save drafts, social exports, individual character studies, prompts and proofs under `.artifacts/skins/<id>/`. Keep modelling references under `design/shared/champions/turnarounds/` outside the runtime asset directory. Keep personal photos, private credentials and unreleased art out of this skill.
