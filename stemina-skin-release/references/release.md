# Skin implementation and release

Use the current STEMina checkout. Check `docs/deploy.md` and the current Vertile Flags store before changing anything. The examples describe an existing release. Substitute the new ID, key and boolean throughout for a different event. Never reuse the Christmas switch for a second skin.

## Connect one release across the product

| Area | Entry points | Behaviour |
| --- | --- | --- |
| Catalogue | `packages/shared/src/api/profile.ts`, `packages/shared/src/progress.ts` | Add a stable ID, display name, XP and level. Keep releases newest first. Filter each gated entry by its own boolean before finding the featured release, rendering choices or validating a save. |
| Server | `apps/server/src/flags.ts`, `routes/catalog.ts`, `routes/profile.ts`, `lib/progress.ts` under the same source directory | Evaluate with the server SDK and false default. Expose only release booleans on public, uncached `GET /api/skins` and in authenticated `GET /api/me`. Validate both publication and XP on `PATCH /api/profile`. |
| Shared art | `design/shared/skins.css`, `design/shared/champions.ts`, `design/shared/assets/<id>/` | Set palette, backgrounds, preview crops and wordmark overlay. Keep a single set of Champion assets keyed by roster ID and pose. |
| Landing | `apps/landing/src/Skins.tsx`, `main.tsx`, `SiteHeader.tsx`, `Logo.tsx`, `Champion.tsx`, `home/`, `learn/Sections.tsx`, `theme.css` | Keep gated releases out of prerendered HTML. After loading the public decision, offer eligible previews on the home page and tools. Use the existing Vite proxy and Vercel rewrite for the same-origin request. |
| Play | `apps/web/src/app/session.tsx`, `app/theme.ts`, `screens/home/Dashboard.tsx`, `screens/profile/Profile.tsx`, `screens/companions/Companions.tsx`, `ui/Wordmark.tsx`, `ui/Art.tsx`, `screens/mina/ChatCompanion.tsx`, `theme.css` | Apply the effective profile skin on the root. Route the announcement to `/profile#skins`. Update the picker, unlock messaging, preview links and selected states together. |

For a second gated release, extend the current Christmas-only filter and preview lookup to accept independent named decisions. A true value for one event must never expose the others. Keep Dark and Light as free Classic choices, and preserve Sunrail Island. Use the configured unlock rule in the UI and API. Aussie Christmas currently needs Level 2 (200 XP) to equip.

- **Preview** — Open `/?skin=christmas` or use “Try it”. Preview lasts for this tab. Exit restores the saved mode. A stale URL, stored preview or slow response must not bypass the gate or override a more recent user choice. “View in Play” opens the correct profile section without equipping anything.
- **Equip** — Check below-threshold and eligible accounts. Reject an unavailable ID even if the client submits it directly. If a worn release is disabled, return Classic with the saved theme. Leave the stored selection intact so it returns when re-enabled unless the learner changed it.
- **Champions** — Check each ID in `packages/shared/src/companions.ts` against the outfit, move and expression sheets. Update the asset glob and skin selection in `design/shared/champions.ts` together. Keep model sheets outside the glob. Verify the collection, teaching examples and duel on Landing and the matching views in Play. A costume preview never unlocks Carry. Preserve reduced motion and the separate floating companion flag.
- **Composition** — Use shared tokens for the palette, app-specific layout for the scene and readable surfaces for controls. Check the web header, mobile mark, XP, badges, rank labels, answer options, focus and contrast. Protect lesson text and maths. Do not change progression, perks or the answer flow.

## Register a default-off flag

Use a product-wide boolean such as `play.christmas-skin` for `christmas` and return `christmasSkin` to the clients. The flag gates release availability. The account still has to meet the unlock rule.

**Environment mapping.** Both clients use the Play API. Its server-only key selects one of two sets at `OFREP_ENDPOINT=https://flags.vertile.ai`. Keep credentials out of the client bundle, logs and prompts.

| Console | Set ID | Where to configure the matching `VERTILE_FLAGS_KEY` |
| --- | --- | --- |
| Production | `stemina/production` | Production Play API |
| Local | `stemina/development` | Local `apps/server/.env` |

Local is the display name for the existing development set. Everyone using its key sees the same values. Do not create an additional set for the display name.

**Private rehearsal.** To test a release without affecting other developers, use an isolated copy of the Vertile Flags relay. In that copy, merge the following entry into `flags/stemina/development.json` and preserve unrelated values.

```json
{
  "play.christmas-skin": {
    "variations": { "on": true, "off": false },
    "defaultRule": { "variation": "off" }
  }
}
```

Follow the Flags README to provision the isolated Docker instance. Override `OFREP_ENDPOINT` with `http://127.0.0.1:10310` and supply its matching development key for the test server process only. Keep the normal local configuration pointing to the hosted service.

**Hosted registration.** When authorized to add a flag, verify the target is the Vertile Flags service and check both set IDs above. The hosted console toggles existing keys. For the current Postgres-backed service, use its authorized management connection to add missing rows only. Bind `$1` to the requested flag key. Keep registration separate from enabling the release.

```sql
INSERT INTO vertile_flags.flag (set_id, key, enabled)
SELECT id, $1, false FROM vertile_flags.flag_set
WHERE id IN ('stemina/production', 'stemina/development')
ON CONFLICT (set_id, key) DO NOTHING
RETURNING set_id, key, enabled
```

Read back the key in both sets, including pre-existing rows. Verify the authenticated OFREP single-flag evaluation for each key returns HTTP 200 and a boolean with no evaluation error. Use `POST /ofrep/v1/evaluate/flags/<key>`, a server-side bearer credential for that set and `{"context":{"targetingKey":"service"}}`. For a known off switch, a fresh SDK client with a test-only fallback of true should return false. Report any existing enabled value without silently changing it. Skip hosted writes for local-only requests.

## Rehearse on one build

Run the relevant checks from STEMina. Use an already seeded local database and separate terminals for the three services. These examples use the default ports. Inspect the configured ports if the checkout overrides them.

```sh
rtk pnpm --filter server --filter @app/shared typecheck
rtk pnpm --filter server --filter landing test
rtk pnpm --filter web --filter landing --filter server build
rtk pnpm --filter server start
rtk pnpm --filter landing exec vite preview --host 127.0.0.1 --port 5174
rtk pnpm --filter web exec vite preview --host 127.0.0.1 --port 5173
```

Open the [isolated console](http://127.0.0.1:10311/) and select **Local**. The default tab is Production. Confirm the test API points at loopback before changing a switch. Check both `rtk curl -fsS http://127.0.0.1:3100/api/skins` and `rtk curl -fsS http://127.0.0.1:5174/api/skins`. The local relay polls once per second, and Play caches the result for five seconds. Wait for the new decision and reload each page. A warm process can retain its last decision during an outage. Test a cold start with no provider if the default path changed.

| Local state | Actual visitor and learner checks |
| --- | --- |
| Off | The last public release is featured. The new release is absent from markup, picker, deep links and Play. A direct equip attempt by an eligible test account returns 400. |
| On | Every visitor can preview. Follow the announcement to the outfits, then exit. A Level 1 account sees the locked item and the API rejects equip. An eligible account can equip, refresh and see the correct skin and Champion. |
| Off again | Reload a previous preview, a tool page and the equipped account. The release and its costumes disappear. Verify the saved choice is preserved. If testing re-enable, restore test selections and return the test switch to off afterwards. |

Use the repository's browser QA tool in an isolated test session. Never clear a personal browser profile. During local QA, inspect the “View in Play” destination without following it to production. Open `/profile#skins` on the local Play origin instead. Do the same for links back to Landing.

1. On Landing, inspect Outfit, Ready, Action and Finish in Classic. Open the release preview and check every pose from `championPoses(skin)`. Christmas also has Thinking, Surfing and Victory. Verify twelve distinct, loaded images for each selection.
2. In Play, equip the skin and open Companions. Select every portrait and cycle “Next pose” back to Outfit. Compare the same move on Landing. Verify owned and locked controls. On a phone select a character near the end and confirm the preview comes into view.
3. Try a correct answer and a miss in a public lesson. Inspect the thinking face in chat, feedback in practice and the celebration on unlock. Capture a phone width, a tablet breakpoint and desktop. Report which states used a local fixture, a pose preview or live gameplay.
4. When two releases are gated, enable only the first locally, then only the second. Confirm each announcement, preview, equip decision and set of costumes follows its own switch. Restore both local settings.

## Publish or roll back

1. For a preparation task, stop after the local proof and report the remote values actually checked. Keep social files available for review.
2. When deployment is requested, ship the API and both clients with the new flag off. Verify the live public endpoint, authenticated flag and hidden UI on the deployed version.
3. On release authorization, select only `stemina/production` in [Vertile Flags](https://flags.vertile.ai/) and enable the named switch. After the cache refresh, verify the real announcement, preview and Play entry. No additional build is needed for that toggle. Full availability does not force a player to wear it.
4. For an authorized social launch, save the preceding profile and cover assets before updating the specified accounts. Check the live crop on each. A product flag cannot change a social profile.
5. For an authorized rollback, turn off that same key, recheck all three user paths and restore social artwork separately if requested. Preserve player progress and saved choices.
