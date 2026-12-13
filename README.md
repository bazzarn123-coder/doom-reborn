# DOOM: REBORN

A browser-based retro first-person shooter prototype. The game currently runs from `index.html` and is deployed through GitHub Pages.

## Current project state

- Five playable levels: the original facility, Lower Foundry, Iron Maze, Blackout Ward, and the final Blood Forge boss arena, linked by their exits.
- First-person movement, mouse look, keyboard controls, and mobile twin-stick controls.
- Demon enemies with visible walk animation, approach behavior, attack wind-up, damage, hit reactions, and death states.
- Level Five, **The Blood Forge**: a short approach corridor opens into a large industrial boss arena with four solid steel pillars for line-of-sight cover, metallic wall panels, procedural blood drips, skull details, and pickups. The Warden uses the uploaded `boss-sprite.png`, has 600 HP (24 direct hits at 25 damage each), moves quickly, and deals heavy close-range damage.
- Shooting, ammunition, health, armour, pickups, and kill counter.
- Yellow, red, and blue keycards with a three-switch progression puzzle.
- Exit door unlocks after the blue switch is activated.
- Classic bottom status-bar HUD with a central pixel-art marine portrait that changes expression on damage and at low health; health, armour, kills, ammunition, weapon, keycards and switches remain displayed. Reserve-ammo values use four calibrated rows positioned against the printed BULL/SHEL/ROKT/CELL artwork. Sound toggle, automap, and mobile landscape prompt.
- Walls use the repository's uploaded repeating textures: Blood Brick (Level 1), Damp Rock (Levels 2 and 5), Light Metal (Level 3), and Dark Metal (Level 4). A mirrored-tile seam-reduction trial is currently awaiting the user's Level 2 playtest. Doors, switches and machinery retain their existing metal finishes. Level Four retains its darker lighting and heavy vignette.

## Art assets

- `demon-spritesheet.png` — uploaded demon artwork. **This file is already in the repository. Always use the copy at the repository root; do not ask the user to upload or send it again.** Fetch/read it directly from the repository whenever you need to inspect, edit, or integrate the demon sprites.
- `armored demon.png` — the user's dedicated Armoured Demon spritesheet. **Use this exact asset for every Armoured Demon; do not substitute the regular demon, recolour it, or add procedural armour plates when this asset loads.** Verified dimensions are 1152 × 864 with a 5-column × 4-row layout: idle, walk, attack, and death rows. It has a narrow label gutter, visible cell rules, and a textured neutral background; crop the five art columns and remove connected background/borders before drawing.
- **Verified spritesheet layout (2026-12-11):** PNG dimensions are 1152 × 864. The artwork is arranged as 5 columns × 4 rows (nominal cell size 230.4 × 216 pixels). The rows show idle poses, walking poses, attack poses, and death poses, respectively. The sheet includes visible cell borders and a textured background; do not draw the full rectangular cells directly into the game without first handling the background/borders.

## Current playtest and polish plan

- Enemy navigation now caches each alerted demon's route briefly and refreshes it when the player or demon changes map tiles, reducing repeated pathfinding work during combat. This is a performance optimisation; it has passed source syntax validation but still needs browser playtesting.


The source has had a conservative cleanup pass: an unused enemy-spawn helper was removed, and the Warden health-bar maximum now matches the Warden's configured 600 HP. These are source-level corrections, not proof of a browser playtest. The next validation must be an actual playthrough on desktop and mobile.

1. Play through all five levels and verify each exit animation, fade, and level transition, including the final Warden victory and completion report.
2. Verify the regular demon, fast demon, and Armoured Demon visuals and combat balance. The Armoured Demon must use `armored demon.png`; its intended health remains 150 HP.
3. Inspect sprite transparency/cropping, enemy walk/attack/death poses, wall fixtures, unified grey stone floor, exit artwork, and Blood Forge cover from normal play distances.
4. Test desktop mouse/keyboard controls and mobile landscape twin-stick controls, weapon swapping, firing, and performance.
5. Confirm the GitHub Pages deployment serves all repository-root image assets correctly.

## Important implementation notes

- Main game code: `index.html`.
- Map data is currently the `raw` grid near the start of the script.
- Levels One through Five are connected by the exit transition flow. The final Warden victory ends with the `GAME COMPLETE` report; do not treat older single-level notes elsewhere in the historical log as the current implementation.
- Regular demon frames are loaded from `demon-spritesheet.png` into `demonFrames`, with procedural frames from `makeDemonFrame()` retained as an image-load fallback.
- Armoured Demon frames are loaded separately from `armored demon.png` into `armouredFrames`; do not apply the old tint/plate overlay when these frames are available.
- **Asset availability rule:** Before asking the user for any project asset, check the repository first. In particular, `demon-spritesheet.png` is already present at the repository root and must not be requested from the user again.
- Avoid replacing working controls, combat, or progression while adding level transitions and art. Keep changes incremental and test after each change.

## Conversation & development log

Check on the chat history

For cross-chat continuity, read [`CHAT_HISTORY.md`](./CHAT_HISTORY.md) before continuing work. Keep that file updated with the conversation, user instructions, decisions, completed work, and outstanding actions. This README remains the detailed project and development hand-off.

This log records durable project decisions, work performed, and the next hand-off point. It is a project record, not a verbatim transcript of every chat message. Add an entry after each substantial development session and update the current state and next steps when they change.

### 2026-12-11 — Repository hand-off and continuity

- Re-established this repository as the source of truth for continuing DOOM: REBORN: `bazzarn123-coder/doom-reborn`.
- Reviewed the repository README and the main `index.html` implementation. Confirmed the project is a browser-based FPS with a single Level One facility, combat, demon enemies, pickups, keycards, three switches, an exit, HUD, sound, automap, and mobile controls.
- Confirmed the demon artwork file `demon-spritesheet.png` is present, while the current game still generates demon frames in code via `makeDemonFrame()`.
- Confirmed the current exit path ends with the generic `FACILITY CLEARED` screen; a Level Two loader or completion interstitial is not yet implemented.
- Agreed to use this README as the persistent development hand-off: record substantial conversation decisions, completed changes, test results, known issues, and the next task here so work can resume without relying on chat history.
- No gameplay code was changed in this session. No new gameplay feature or fix has been implemented or tested.

**Next hand-off:** Continue from the existing code and established project plan. Preserve working controls, combat, and progression. Before changing demon animation code, inspect the actual spritesheet dimensions and frame layout. Continue with incremental changes and record what was actually changed and tested in this log.

### 2026-12-11 — Spritesheet inspection

- Inspected `demon-spritesheet.png` directly from the repository. Verified its dimensions are 1152 × 864 and its layout is 5 columns × 4 rows.
- Identified the row groups visually as idle, walk, attack, and death poses. Individual cell boundaries and exact animation timing still need verification before slicing.
- Noted that the sheet visibly contains cell borders and a textured background. Directly drawing rectangular cells would also draw the background; background handling is required before using these frames in the game.
- No gameplay code was changed. No sprite integration or in-browser gameplay test was performed.

**Next hand-off:** Inspect exact sprite-cell bounds and determine a reliable background-removal/cropping method. Then integrate the appropriate frames incrementally without changing enemy movement, combat, or progression.

### 2026-12-11 — Demon spritesheet integration

- Inspected the actual 1152 × 864 PNG. The visible layout has a narrow 22px label gutter, five art columns, and four animation rows: idle, walk, attack, and death.
- Integrated the uploaded sheet into `index.html`. The game now loads idle, walking, attack, and fallen-corpse frames from the PNG, while retaining the procedural frames as an image-load fallback.
- Added per-cell cropping inside the visible grid rules and edge-connected removal of low-saturation grey background pixels. This avoids drawing the sheet's cell borders and most of its textured background in-game.
- Left enemy movement, damage, attack timing, controls, pickups, keycards, switches, and exit progression unchanged.
- Updated the corpse presentation to use a prone death-sheet frame.
- **Testing:** repository changes committed. Browser gameplay, visual edge quality, and GitHub Pages deployment have not yet been tested. In particular, inspect the extracted sprite edges in-game; background removal may need threshold tuning if any grey halo or lost detail is visible.

**Next hand-off:** Open the deployed game on desktop and mobile, verify the demon idle/walk/attack/death frames and transparent edges, then tune crop bounds or background-removal thresholds only if needed. Continue to preserve working combat and progression.

### 2026-12-11 — Asset availability hand-off rule

- Added an explicit instruction that `demon-spritesheet.png` is already stored at the repository root.
- Future development sessions must retrieve and use the repository copy directly and must not ask the user to upload or resend this sprite.
- Added a general rule to check the repository for project assets before requesting files from the user.
- No game code or assets were changed in this documentation-only update.

**Next hand-off:** Continue visual testing of the integrated demon sprites in the game. Use the existing repository PNG if further inspection or sprite processing is needed.



### 2026-12-11 — Level Three and concrete-block visual pass

- Added Level Three, **The Iron Maze**, which loads automatically after the Level Two exit is unlocked and reached.
- Built a 13 × 10 chamber maze (27 × 21 map tiles) using a fixed-seed carving routine. Every chamber is connected; the keycards, switches and exit have been checked as reachable.
- Added 15 demon spawns to Level Three, compared with 9 in Level Two. Demons move faster and deal more damage in Level Three.
- Changed the wall treatment to repeating grey concrete blocks with staggered joints. Rust-brown metal remains on switch frames and exit hardware.
- Updated the opening instructions to explain the three-level route.
- **Checks performed:** JavaScript syntax parsed successfully. Maze connectivity and all key, switch and exit locations were checked programmatically.
- **Not yet tested:** Full browser playthrough of Level Three, combat balance, visual appearance and mobile controls. Please playtest before treating the new level as final.

**Next hand-off:** Test the route from Level Two into the Iron Maze, then verify the three key/switch stages, combat difficulty and exit.

### 2026-12-11 — Level Two, brickwork and weathered metal

- Added a larger 24 × 18 Lower Foundry map as Level Two. The map uses connected corridors and rooms with a different arrangement from Level One.
- Level One's unlocked exit now loads Level Two directly instead of ending the game. Player health, armour and ammunition carry forward; Level Two has fresh keycards, switches, enemies and pickups.
- Relocated the yellow, red and blue keycards and their matching switches. The same sequential access puzzle is retained, and the Level Two exit is unlocked by the blue switch.
- Added a repeating procedural brick wall treatment with staggered mortar joints and warm aged-brick colouring in Level Two. No separate brick image assets are required.
- Changed switch and exit metalwork to a darker rust-brown finish.
- Updated the start screen and this hand-off document to describe the two-level progression.
- **Checks performed:** JavaScript parsed successfully after the edit. A connectivity check confirmed all Level Two keys, switches, exit and enemy spawn points are on walkable tiles and connected to the starting area.
- **Not yet tested:** Full browser gameplay, visual appearance on desktop/mobile, combat balance, and GitHub Pages deployment. These still need hands-on playtesting.

**Next hand-off:** Play through Level One and verify the exit loads the Lower Foundry. Test the relocated key/switch sequence, check that no enemy or pickup is embedded in a wall, and tune the brick and rust colours based on the in-game appearance.

## Deployment

The GitHub Pages workflow is in `.github/workflows/pages.yml`. Pushes to the configured deployment branch trigger the workflow.


### 2026-12-11 — Level Four: The Blackout Ward

- Added Level Four, **The Blackout Ward**, which loads automatically after the Iron Maze exit is unlocked and reached.
- Built a separate 13 × 10 chamber maze (27 × 21 map tiles) with a different fixed-seed layout and several cross-links.
- Added exactly 12 demon enemies. Their movement and damage retain the harder Level Three combat settings.
- Darkened the concrete wall material and the ceiling/floor palette, reduced the number and brightness of wall lamps, added subtle bulb flicker, and applied a dark edge vignette. Rusty doors, switches and machinery remain.
- Kept the three-key/three-switch progression and added a final completion screen after the Level Four exit.
- Updated the start screen to describe the four-level route.
- **Checks performed:** JavaScript syntax parsed successfully. A programmatic map check confirmed all 265 walkable tiles are connected and all 12 enemy spawn points, pickups, switches and exit are on reachable floor tiles.
- **Not yet tested:** Full browser playthrough, lighting appearance, combat balance and mobile controls. These still need hands-on playtesting.

**Next hand-off:** Play through the Iron Maze exit into the Blackout Ward. Check that the low-light effect remains readable, wall bulbs are visible but weak, and all 12 enemies and progression items behave correctly.


### 2026-12-11 — Level Five and enemy movement pass

- Added Level Five, **The Blood Forge**, as the final stage after the Blackout Ward exit. It is an open arena rather than a maze, with broad lanes, scattered cover pillars, metallic wall-panel detailing, procedural blood streaks/drips, skull decorations, and a dark vignette.
- Added a single Warden boss with 900 health, a dedicated boss health bar, heavier close-range attacks, and a final victory screen when defeated. The existing demon sprite is a temporary visual placeholder.
- Prepared the game to load a future repository-root asset named `boss-sprite.png`. Once the boss artwork is uploaded, inspect its dimensions and integrate/crop it appropriately.
- Changed regular enemies on all levels so their walk animation runs whenever they are visible. They hold their position at longer range and begin advancing when the player approaches (about 4.2 map units); the boss begins advancing from farther away.
- **Checks performed:** confirmed the Level Five map is 22 × 16 and a grid connectivity check found 262 reachable floor tiles, including the boss location. Confirmed the new code and asset reference are present in the current repository file.
- **Not yet tested:** full JavaScript parser/browser playthrough, boss combat balance, visual appearance of blood/skull wall details, mobile play, and Pages deployment. The new boss sprite is not yet uploaded.

**Next hand-off:** Upload the boss artwork to the repository root as `boss-sprite.png`. Then inspect the actual file dimensions/format, integrate it cleanly, and playtest the full Level Four-to-Level Five transition and boss fight.


### 2026-12-11 — Blood Forge arena and Warden difficulty revision

- Integrated the repository's uploaded `boss-sprite.png` (1120 × 895) as the Warden artwork; the game's image loader already points at this filename.
- Rebuilt Level Five as a short, straight entrance corridor leading into a large arena. Added four solid 2 × 2 steel pillars arranged as cover islands; pillars are actual wall tiles, so they block player movement, enemy movement, and line of sight / shots.
- Set the Warden to 600 HP. At 25 damage per shot, it requires 24 direct hits to defeat.
- Increased Warden movement speed to 1.5 map units/second, attack damage to 28, strike reach to 1.9 map units, and reduced its attack wind-up/cooldown to make the fight more aggressive.
- Kept health, armour and ammunition pickups distributed between the approach and arena.
- **Checks performed:** confirmed the uploaded boss image is present (1120 × 895), the game loads `boss-sprite.png`, and the arena grid is 26 × 20 with the boss spawn reachable from the corridor and all four pillar blocks solid.
- **Not yet tested:** full browser combat, sprite transparency/cropping, whether pillar cover feels balanced, and live GitHub Pages deployment.

**Next hand-off:** Play the Level Four-to-Five transition, verify the Warden sprite renders cleanly, test breaking line of sight by moving behind each pillar, and tune boss speed/damage if the fight is unfair or too easy.


### 2026-12-11 — Warden spritesheet animation fix
- Fixed the Level Five Warden rendering bug: the previous renderer drew the entire 1120 × 895 `boss-sprite.png` sheet as one sprite.
- The loader now slices the sheet into 20 cells (5 columns × 4 action rows), removes connected light neutral background pixels, and stores the individual frames.
- The Warden now cycles through the five forward-walk frames while moving and the five melee-attack frames during its attack animation. Procedural demon art remains the fallback if the boss asset fails to load.
- **Checks performed:** confirmed the main-branch JavaScript parses, all 20 frames are extracted, walking and attack frame selection are wired, and the old full-sheet draw path is gone.
- **Not yet tested:** visual quality of the extracted transparency and live browser gameplay. Please refresh after GitHub Pages deploys the commit and test Level Five.


### 2026-12-12 — Demon animation and atmosphere pass

- Changed the enemy animation timer so every living demon continues cycling its animation independently of line of sight and pursuit. A demon can now keep moving its limbs while guarding a position, standing at range, or being blocked from the player by a wall.
- Added a subtle vertical idle bob to regular demon sprites to make stationary enemies feel less static.
- Improved scene atmosphere with graduated ceiling and floor lighting, faint perspective floor joints, and a restrained central ambient-light spill. The Blood Forge uses a warmer industrial tint; other levels retain cooler/darker tones.
- Preserved existing enemy movement, combat, controls, level layouts, and progression.
- **Checks performed:** fetched the committed source again and verified the new animation timer, sprite bob, and rendering changes are present in `index.html`. The update is committed to the default branch.
- **Not yet tested:** browser rendering, frame rate on mobile, demon sprite appearance at different distances, and live GitHub Pages deployment. The floor grid and gradients may need tuning after visual playtesting.

**Next hand-off:** Play several levels and confirm demons animate while idle and while approaching. Review the new floor perspective and lighting on desktop and mobile, then continue with incremental improvements to wall materials, lighting variation, environmental details, and enemy animation.


### 2026-12-12 — Fixed stone and metal floor pass

- Replaced the screen-space moving floor grid with perspective-cast floor samples derived from the player's world position and view direction. Floor details now stay anchored to the map as the player moves, and the horizon no longer bobs.
- Level One uses a rough, irregular rock-and-stone floor with deterministic mineral flecks.
- The industrial levels use dark metal floor panels with visible seams, subtle surface variation, and small recessed fasteners.
- Retained the existing ceiling gradients, ambient lighting, wall rendering, and gameplay systems.
- **Checks performed:** committed the updated renderer to the default branch and verified the floor pass now uses player/world coordinates rather than animated screen-space grid lines.
- **Not yet tested:** live browser appearance, texture clarity at different resolutions, and performance on mobile. A visual playtest is still required.


### 2026-12-12 — Masonry, checker plate, recessed controls and lifting exits

- Reworked the stone floor into large, staggered old-style masonry blocks with darker mortar joints and worn surface flecks.
- Reworked industrial floors into raised diamond checker-plate with world-anchored tread highlights and panel seams.
- Restyled switches as compact recessed industrial control panels rather than tall freestanding-looking devices.
- Rebuilt the exit graphic as a framed bulkhead. When unlocked, its door leaf now lifts progressively into the lintel, revealing the dark passage; level transition waits until the opening animation is complete.
- **Checks performed:** verified the committed source includes all floor and object-rendering changes, door animation progression, and resets for each level. Browser visual/gameplay testing has not yet been performed.

- Follow-up refinement: normalized the checker-plate diagonal coordinates for all map quadrants and extended the lift travel so the door leaf clears the opening completely.


### 2026-12-12 — Simplified unified stone floor

- Replaced the masonry-block and industrial checker-plate floor patterns across all levels with one consistent dark charcoal-grey stone surface.
- Added restrained light-grey mottling, fine natural grain and rare subtle mineral flecks; removed visible block joints, plate seams and repeating geometric patterns.
- Kept the texture sampled in world coordinates so surface detail remains anchored as the player moves.
- **Checks performed:** verified the new renderer has no level-specific floor pattern branch and uses only low-contrast grey stone shading.
- **Not yet tested:** browser appearance, perceived motion while walking/turning, and mobile performance.


### 2026-12-12 — Industrial lighting and wall-detail pass

- Added stronger edge and corner falloff to the wall renderer, with subtle world-tile-based light pulsing to make corridors feel less evenly lit.
- Added deterministic wall-mounted industrial details: heavy conduits/pipes, cable trays, recessed ventilation grilles, and amber hazard placards.
- Added softly pulsing status lamps and brief, occasional electrical spark flickers on selected wall fixtures.
- Details are keyed to map tile coordinates so they remain attached to the environment as the player moves; the existing unified grey stone floor is unchanged.
- **Checks performed:** verified the source contains the new wall fixture branches and corrected the lighting calculation to use tile coordinates only after they are initialized.
- **Not yet tested:** browser rendering, visual balance, performance on mobile, and whether fixture placement looks natural from all viewing angles.

### 2026-12-12 — Exit sprite and cinematic level transition

- Replaced the generated exit-door leaf with the repository's existing `exit.jpg` artwork, retaining the industrial bulkhead frame and lifting-door animation.
- The player now activates the unlocked exit at close range; movement, firing and other gameplay updates pause while the door lifts.
- After the door finishes opening, the screen fades to black, the next level loads, and the new level fades in. The same sequence is used between the first four levels.
- Kept a procedural door fallback in case the image has not finished loading.
- **Checks performed:** verified the sprite path, renderer usage, exit activation and transition phases in the source.
- **Not yet tested:** browser playback, image crop/fit, timing feel, and mobile performance.


### Exit wall-panel sprite animation
- Uses the repository's `exit.jpg` as a 20-frame sprite sheet (5 columns by 4 rows), not as one static image.
- Replaces the previous generic exit artwork with the complete integrated industrial wall-panel artwork.
- On activation, plays the 20 frames in sequence, then fades to black, loads the next level, and fades back in.
- The animation and transition are implemented in source; browser playback and frame timing still require in-game verification.


### 2026-12-12 — Regular demon close-range attack adjustment

- Changed regular demons to continue chasing until approximately 0.48 map units from the player, instead of stopping at 0.62.
- Tightened the melee attack-animation trigger from 0.82 to 0.62 map units, so demons visibly approach closer before beginning their lashing attack.
- Kept the existing line-of-sight requirement, attack wind-up, cooldown, damage values, and Warden boss ranged behaviour unchanged.
- **Testing:** source-level change committed. Browser gameplay and GitHub Pages deployment have not been tested; a playtest is required to confirm the approach distance and attack animation feel correct.


### 2026-12-12 — Fast and armoured demon variants

- Initially added two regular enemy variants using the existing demon sprites as a temporary first pass; the Armoured Demon artwork was subsequently uploaded and is now the required source.
- Fast demons use an acid-green colour treatment, have 65 HP, and move 28% faster than standard demons.
- Armoured demons use a darker steel-tinted treatment with visible chest/shoulder plates, have 150 HP, and move more slowly.
- Standard demons now have 100 HP. With the existing 25-damage normal gun, this makes a standard demon take four confirmed hits rather than two. The Warden remains at 600 HP and its boss logic is unchanged.
- Variants are distributed deterministically through each level's regular demon group; resets reinitialize their correct health and type.
- **Testing:** source edits committed. No browser playtest or visual verification has been performed yet; check sprite tinting, armour overlay placement, and difficulty balance in-game.

**Next hand-off:** Play Levels One through Five and confirm the three demon types are visually distinct, fast demons feel quicker without becoming unfair, and armoured demons take the intended extra hits. Then add the shotgun as a separate weapon, followed by the environmental atmosphere and final completion-screen pass.


### 2026-12-12 — Shotgun, atmosphere and completion report

- Added a separate shotgun weapon alongside the standard rifle. Press **Q** on desktop or use the **SWAP** control on mobile to change weapons.
- The shotgun has 8 starting shells, a distinct first-person weapon model and firing sound, a slower firing interval, and range-based damage falloff. It is intended to kill a standard demon with one close-range blast; tougher variants and the Warden require more.
- Existing ammo pickups now also replenish a small number of shotgun shells. The HUD displays rifle ammunition, shells, and the selected weapon.
- Added a subtle, slow ambient light pulse across all levels, supplementing the existing level-specific lighting, electrical flicker and Blood Forge vignette.
- Expanded the ending panel into a completion report showing kills, levels cleared, rifle rounds fired, shotgun blasts and elapsed time. The same report structure is used on defeat, with progress reflecting the level reached.
- **Checks performed:** the updated source was retrieved from the default branch and the embedded JavaScript passed a syntax parse. The GitHub update is committed.
- **Not yet tested:** actual browser firing/weapon switching, close-range shotgun damage and falloff, mobile control placement, atmosphere appearance/performance, and the final completion flow. No browser playthrough has been performed.

**Next hand-off:** Playtest the shotgun against standard, fast and armoured demons at close and longer range; verify Q and mobile SWAP; then complete the Blood Forge and review the final report.


### 2026-12-12 — Dedicated Armoured Demon spritesheet integration

- Confirmed the repository-root asset `armored demon.png` is present and inspected it directly. Verified it is a 1152 × 864, five-column by four-row spritesheet with idle, walk, attack, and death poses.
- Integrated the uploaded artwork as a separate Armoured Demon animation source. The loader crops the five art columns, excludes the label gutter and cell borders, and uses edge-connected neutral-background removal before rendering.
- Armoured enemies now use the uploaded sheet for idle/walking/attack frames and the prone death frame. The previous generic demon tint and procedural armour-plate overlay are retained only as a fallback if the uploaded image fails to load.
- Kept the Armoured Demon at 150 HP and preserved the existing deterministic variant distribution, movement, damage, and combat behaviour. Regular and fast demons continue using `demon-spritesheet.png`.
- Updated the development hand-off and asset rules so future sessions know that `armored demon.png` is the authoritative Armoured Demon artwork and must not be requested again.
- **Checks performed:** confirmed the asset exists in the default branch, visually inspected its 5 × 4 layout, and committed the loader/rendering integration to `index.html`.
- **Not yet tested:** live browser appearance, sprite-edge cleanup, animation timing, mobile performance, and GitHub Pages asset loading. These require an in-game playtest; source integration alone does not prove visual quality.

**Next hand-off:** Play Levels One through Five. Confirm that only Armoured Demons use `armored demon.png`, that their idle/walk/attack/death poses crop cleanly, and that they still take six rifle hits at 25 damage each. Then check all level transitions, the Warden fight, desktop/mobile controls, and the final completion report. Record any visual or gameplay corrections here.

### 2026-12-12 — Correct Level One exit position to match map marker

- User clarified that the red square on the Level One map is the intended exit location.
- Parsed the actual Level One map data: the red exit tile is at grid coordinate (12, 3), not (14, 3). The adjacent walkable approach tile is (11, 3).
- Corrected the Level One exit interaction point from (14.25, 11.5) to (11.5, 3.5), so the wall-mounted exit panel is drawn onto the red marker tile and can be reached from the corridor.
- Removed an obsolete special movement block at (14, 11), which was unrelated to the marked exit and unnecessarily blocked a walkable tile.
- Kept the previously added procedural exit-panel fallback for cases where `exit.jpg` fails to load.
- **Testing:** code and repository update only; browser playtest remains outstanding. Ask user to refresh and inspect the red-map-marker location; verify the exit appears there and the three-card/three-switch unlock sequence works.


### 2026-12-12 — Armoured Demon visual playtest feedback

- User reported that the Armoured Demon sprite "looked very well" in-game and that the sprite integration worked perfectly.
- Treat the Armoured Demon artwork/rendering as visually accepted by the user; no further sprite changes are requested at this stage.
- This is user-reported visual confirmation, not an independent browser test by the assistant. Other animation states, level progression, combat balance, mobile performance, and deployment checks remain outstanding unless separately verified.


### Level One exit position and artwork correction — 12 December 2026
- User reported that the previous repair moved the exit from its established bottom-right location to the top-right of the automap, and that the visible result looked like a red/grey procedural block rather than the intended exit artwork.
- The earlier interpretation of the red map tile at (12,3) as the exit location was incorrect. Restore the original Level One exit interaction position to `{x:14.25,y:11.5}`, adjacent to the right boundary wall at the bottom-right of the map.
- Remove the procedural red/grey bulkhead fallback from the raycast wall renderer. Render the existing `exit.jpg` spritesheet there; do not substitute a generic block.
- Other level exit coordinates are unchanged. Browser verification remains outstanding; user must retest the bottom-right exit appearance and interaction.


### 2026-12-12 — Level One exit sprite visibility repair

- Confirmed the live game URL supplied by the user is the repository's GitHub Pages deployment: https://bazzarn123-coder.github.io/doom-reborn/.
- The repository root does **not** contain `exit.jpg` even though the prior source and documentation referred to it. This missing asset explains why the exit renderer fell back to the grey panel with a red stripe instead of showing the intended artwork.
- Removed the wall-strip exit overlay and now render the exit as a depth-tested billboard sprite at `exitDoor`'s world position. This keeps it visible as a distinct object in the scene while preserving the existing map coordinate and interaction point.
- Added a self-contained 5 × 4 animated industrial bulkhead sprite sheet generated on an offscreen canvas at runtime. It does not depend on a missing image file; the panels part to reveal the lit opening during the existing door animation.
- Level One exit position remains `{x:14.25,y:11.5}`. Other level exit coordinates and the existing unlock/transition logic were not intentionally changed.
- **Committed:** `index.html` update, commit `18cfeeae3fe601b76b06861151f962e112507ecd`.
- **Verification status:** source update committed and repository references checked. No live browser playtest has been performed in this session; user must refresh the GitHub Pages game (hard refresh if cached) and confirm the sprite is visible at the bottom-right map marker and that the exit still activates correctly.


### 2026-12-12 — Audit of the other four level exits

- After the Level One sprite repair, checked the four remaining `exitDoor` coordinates against their map dimensions and wall layouts in `index.html`.
- Level 2: `{x:22.5,y:16.5}` is a walkable tile beside the east boundary wall in the 24 × 18 map.
- Level 3: `{x:25.5,y:19.5}` is a walkable tile beside the east boundary wall in the 27 × 21 maze.
- Level 4: `{x:25.5,y:19.5}` is a walkable tile beside the east boundary wall in the 27 × 21 maze.
- Level 5: `{x:24.5,y:18.5}` is the walkable tile immediately west of the deliberately sealed wall tile at (25,18) in the 26 × 20 arena.
- No coordinates or map layouts for Levels 2–5 were modified by the Level One sprite repair. The shared sprite renderer is used for these exits as well (Level Five's exit is gated by its existing `doorOpen` state).
- **Verification status:** coordinate/map consistency checked from source; no browser playthrough of Levels 2–5 has been performed. Actual visibility, approach distance, activation and transition still require in-game testing.


### 2026-12-12 — Restore original exit artwork and wall mounting

- Corrected the earlier Level One exit repair. The generated canvas/billboard replacement was not the requested design and has been removed.
- Recovered the exact original `exit.jpg` binary from Git history (blob `3f3e692dd871e05d3398e06ff0c1819dbc8daf62`) and restored it to the repository root.
- Restored image loading from `exit.jpg` and wall-mounted rendering: the raycaster replaces the backing wall tile with vertical slices from the original 5-column × 4-row artwork. The panel is part of the wall, remains fixed in orientation, and is not a billboard/world sprite.
- Kept the existing `exitDoor` coordinates and door animation progression. The renderer finds the adjacent backing wall from the exit tile; no exit coordinates or map layouts were changed.
- Removed the procedural canvas artwork and the exit billboard from the world-sprite list.
- Commits: source correction `48cb27e108e0ad9e9ee82dd2b9b4852684b60314`; restored asset `7b53effba4f0ec458cf382b24bbf3c671dedf2e3`.
- Verification: confirmed `exit.jpg` is back in the main-branch tree, `index.html` loads that asset, the wall-texture draw path is present, and the procedural canvas/billboard paths are absent. No live browser visual test has yet been performed.


### 2026-12-12 — Shotgun range and damage falloff

- Fixed the shotgun's excessive effective range. The previous damage formula had a 55% minimum and no maximum range, allowing it to inflict lethal damage at long distances.
- Shotgun now has a hard maximum range of 5.5 map units. Beyond that distance, it deals no damage. Within range, damage falls linearly from 150 at point-blank to 0 at the range limit.
- Rifle damage and range logic were not changed. Ammo count, shells, and fire cooldown were not changed.
- Source commit: `bf0cbaa21ca171b5a0e6648f19f1475557ccbbf5`.
- Source change verified in `index.html`. In-game balance still needs playtesting at point-blank, medium, and maximum range.


### 2026-12-12 — Weapon fallback, level resupply and top HUD

- Added a four-weapon cycle: rifle, shotgun, unlimited-ammunition handgun, and close-range knife. Desktop keys 1–4 select a weapon directly; Q cycles through all four. The existing mobile SWAP control cycles through the same list.
- The handgun deals 20 damage per shot with no ammunition cost and a 14-map-unit range. The knife is an always-available melee attack (45 damage, 1.4-map-unit reach); it consumes no ammunition.
- Rifle ammunition and shotgun shells remain in the player state across level transitions. Added an automatic resupply when moving from Levels 1–4 into the next level: +30 rifle rounds and +6 shells, capped at 120 rounds and 32 shells. Ammo pickups now provide +30 rounds and +6 shells, with the same caps.
- Moved the HUD to the top of the screen and emphasized the active weapon in an “IN HAND” panel. Moved the help text and Warden health bar lower to avoid the top HUD; adjusted mobile and landscape layouts.
- Existing rifle and shotgun damage values/range rules are preserved. The new pistol and knife use separate damage and range rules.
- Source commit: `b2b0467385301beb515cb297646ea66775b6566c`.
- Verification: fetched the committed source and compiled its inline JavaScript with a syntax check (pass). No live browser playtest has been performed; verify weapon switching, melee range, ammo resupply and HUD placement on desktop and mobile.


### 2026-12-12 — Handgun-only backup and floor pickup artwork

- Removed the knife. The weapon cycle is now rifle, shotgun and unlimited-ammunition handgun only. Q / mobile SWAP cycles these three; desktop keys 1–3 select them directly.
- Replaced the ammo pickup's upright cartridge-like display with a green military-style ammunition crate resting low on the floor, with a lid, front band and latch details.
- Replaced the health pickup's upright cross icon with a low-profile medical pack resting on the floor, using an off-white case, red top strip and red-and-white medical cross.
- Kept the existing pickup positions, proximity collection, ammunition amounts, health restoration and armour pickup behaviour unchanged.
- Source commits: main pickup/weapon revision `4a7dbf1775a9d53f2b2f4e18c975953aa64c3418`; renderer closure correction `d491ead50b0fd1d249f0738971ce9cebc915af3b`.
- Verification: committed inline JavaScript compiles successfully with a syntax check; confirmed knife selection/fire/render paths are absent and ammo/medipack floor artwork branches are present. No live browser visual test has been performed; pickup scale and floor placement still need in-game confirmation.


### 2026-12-12 — Enclosed ceilings and wall-mounted switches

- Replaced the flat ceiling gradient with perspective-sampled industrial roof panels, giving all five levels a visible enclosed roof rather than an open-sky appearance.
- Moved each switch's rendered position onto the face of its nearest adjacent solid wall; the original switch interaction coordinates, keycard requirements and activation progression are unchanged.
- Source commit: `6a60947a3f70a5f51016cfe012403b8fb04ff471`.
- Inline JavaScript syntax check passed. No live browser visual/playability test has been performed; verify ceiling perspective and switch visibility/orientation in all five levels.


### 2026-12-12 — Correct wall-mounted switch rendering and HUD transparency

- Removed switches from the depth-sorted, camera-facing sprite renderer. Each switch is now resolved to an adjacent solid wall tile and drawn during the wall ray-casting pass using that wall's texture coordinate, fixing the billboard/floating appearance.
- Reduced the HUD strip and active-weapon panel background opacity while preserving all labels, values and text-shadow contrast.
- Switch activation positions, keycard checks and progression logic are unchanged.
- Source commit: `eb10ad5ecebb299ea5fbf727566d681121af7277`.
- Inline JavaScript syntax check passed and source checks confirmed the old switch billboard paths are removed. No live browser visual test has been performed; verify wall orientation/visibility for every switch in all five levels and confirm HUD readability in-game.


### 2026-12-12 — Restore compact switches and mount them on posts

- Replaced the overly wide wall-textured switch treatment with the original compact switch-panel proportions and detailing.
- Each switch is now positioned directly in front of its adjacent wall on a narrow upright post. The post uses the same width as the switch, with a visible base and metal side faces; the switch is mounted on its front.
- Switch interaction coordinates, activation and keycard progression remain unchanged.
- Source commit: `802f14437641d73cf7005c8402d6dbd5155b5c35`.
- Inline JavaScript syntax check passed. No live browser visual test has been performed; confirm post depth against the wall and switch/post proportions in all five levels.


### 2026-12-12 — Use uploaded coloured switch artwork as wall panels

- Removed the procedural switch graphics and post renderer.
- Loaded the repository assets `yellow switch.jpg`, `blue switch.jpg` and `red switch.jpg` and matched each image to its corresponding switch colour.
- Each image is drawn in the ray-cast wall pass directly onto the adjacent solid wall face, centred as a compact panel and scaled using its source image aspect ratio. It is no longer a camera-facing sprite or a post-mounted object.
- Kept the existing switch positions, keycard requirements, activation handling and level progression unchanged.
- Source commit: `1f46ea927820c3ca6482b1f5ca39dc5257132a99` (includes the renderer syntax correction).
- Verification: inline JavaScript syntax compilation passed; source checks confirm all three image paths, wall-face rendering, removal of procedural post/billboard rendering, and retained switch activation logic. No live browser visual test has been performed; inspect image scale, orientation and wall alignment in all five levels.


### 2026-12-12 — Correct switch artwork to use two-frame sprite sheets

- Clarification: each uploaded colour image is a two-frame vertical sprite sheet, not a single flat panel texture. The top half is the inactive frame and the bottom half is the activated frame.
- Updated the wall-face switch renderer to crop only the appropriate half-frame for each switch's current state. Yellow, blue and red continue to use their matching uploaded assets.
- Frame aspect ratio is calculated from one half of the source image so the artwork keeps its intended proportions.
- Existing wall placement, switch/keycard interactions and level progression are unchanged.
- Source commit: `9b3faf4c4b96cc90b7064e315a0e8ac7c5267991`.
- Verification: inline JavaScript syntax compilation and source checks passed. No live browser visual test has been performed.


### 2026-12-12 — Restore the original compact switch design

- User reported that the recent image-based switch change resulted in two yellow-looking switches and no visible red switch, and explicitly asked to put the switches back as they were while keeping them against the walls.
- Reverted the switch visuals to the previously used compact, colour-coded mechanical switch face on a narrow upright metal post. The post is positioned immediately against the nearest adjacent solid wall using the earlier wall-mount placement logic.
- Removed the new two-frame JPG wall-texture rendering path from gameplay. Existing switch coordinates, yellow → red → blue keycard release order, interaction distances, activation states and exit progression were left unchanged. The uploaded JPG assets remain in the repository but are no longer used by the switch renderer.
- Source commit: `03fd79c757f1e1a9d4431d99bf070e1e2a0d6210`.
- Verification: inline JavaScript syntax compilation passed; source checks confirm the prior compact switch renderer and wall-adjacent placement are restored, and the JPG switch renderer is removed. No live browser visual/playability test has been performed. User should refresh the game and confirm the three distinct switch colours and wall placement.


## Renderer recovery — 12 December 2026
- Fixed a duplicated sprite-rendering pass in `index.html`. The duplicate referenced a loop variable outside its scope and could throw during rendering.
- Kept the existing wall and ceiling rendering, lighting, switch appearance/placement, and keycard activation logic unchanged.
- Validation: all inline JavaScript blocks compile with `new Function`; duplicate-pass source check passed. This is not a live browser playtest.


## Switch mounting correction — 12 December 2026
- Corrected the switch post world position so it is placed toward the adjacent wall face rather than away from it. The visual post remains the compact original mechanical design.
- Switch interaction coordinates and keycard progression are unchanged.
- Renderer source and inline JavaScript syntax checks passed. No browser visual test has been performed.


### Latest maintenance
- Compact post-mounted switch proportions, wall-adjacent placement, arrow-key handling, diagonal movement normalisation, and mobile aim-stick response were adjusted. See `CHAT_HISTORY.md` for details and testing limits.


## 2026-12-12 — Switches fixed to wall surfaces

- User clarified the requirement: switches must stay in one fixed position, attached to a wall; they must not rotate toward the player, follow the player, or appear as free-floating clipboard-like objects. A simple square wall-mounted box is acceptable.
- Inspected the live source and found the cause: switch mounting side was recalculated every render using the player's current position, then rendered as a camera-facing billboard sprite.
- Changed switch mounting to be selected once from static map geometry and retained on the switch object. Removed switches from the billboard sprite list.
- Added switch rendering directly into the raycast wall-face pass, keyed to the adjacent wall tile and wall orientation. The box therefore remains fixed to that wall surface as the player moves.
- Syntax validation: inline JavaScript parsed successfully with `new Function()` after both source updates.
- Not browser-playtested or visually verified. User should refresh and check the switches from multiple angles; verify each is fixed to its wall and remains interactable.


## 2026-12-12 — Narrowed wall-mounted switch

- User reported that the wall-fixed switch had become too wide and no longer read as a switch. Requirement remains a stationary object fixed to the wall; this change is strictly to make the control narrower and recognisably mechanical.
- Reduced its wall-face width from 40% of the wall tile to 13%, and its height to 19% of the wall height. Added a small coloured status lens, recessed toggle slot, central metal lever/grip, and small mounting screws. Kept it drawn directly onto the same fixed wall face; no billboard, rotation, or player-following behaviour was reintroduced.
- JavaScript syntax validation passed. No browser visual test has been performed.


## 2026-12-12 — DOOM-style wall switch face
- User confirmed the wall switch is now the correct size, but it still did not read as a switch.
- Kept the existing narrow dimensions, fixed wall-face placement, selected wall orientation, and interaction/progression logic unchanged.
- Reworked only the switch face into a more legible industrial DOOM-style control: dark armoured bezel with bevels, larger colour-matched indicator lamp, deep vertical lever channel, prominent metal throw handle with a distinct activated position, and recessed mounting fasteners.
- JavaScript syntax validation passed. This is not a browser visual test; confirm the lever reads clearly at normal gameplay distance and remains fixed to the wall.


## 2026-12-12 — Make wall switch visibly mechanical
- User supplied a gameplay screenshot showing the previous switch still read as a small electrical panel with horizontal bars and a square button, not a DOOM switch.
- Replaced the central button-like detail with a clear diagonal throw lever: visible pivot, metal shaft, chunky grip, deep travel slot, and opposite lever angle after activation. Retained the existing compact casing dimensions, colour indicator, fixed wall-face mounting, switch coordinates, interaction and progression.
- Inline JavaScript syntax validation passed. No live browser visual test has been performed; compare the actual in-game silhouette with the supplied screenshot after deployment.


## 2026-12-12 — Wall switch redesigned as a compact CRT control terminal
- User clarified the intended visual: a small retro/old-style TV screen above a switch, forming one compact ATM-like wall unit, with the switch visibly connected below the display.
- Replaced the vice-like isolated lever presentation with a compact terminal face: monochrome green CRT with scanline/status details, colour-matched status strip, and a separate mechanical toggle in the lower section. Kept the unit fixed to its selected wall face and retained switch colour, interaction and progression data.
- The casing height was increased modestly to fit both screen and switch while keeping the existing narrow width. Inline JavaScript syntax validation passed. No browser visual test has been performed.


## 2026-12-12 — Amber-to-green CRT switch state
- User reviewed a gameplay video and requested a predominantly yellow/amber CRT display before switch activation, changing to green after activation.
- Changed the screen phosphor, scanline glow, and glass tint to amber/yellow while inactive and green while active. Retained the switch's own assigned yellow/red/blue status strip, fixed wall placement, and activation logic.
- Video review: the terminal scales up strongly as the player approaches; this is consistent with close-range perspective in the current wall-ray renderer, but should be checked in gameplay to ensure it does not dominate the view unexpectedly. No perspective scaling change was made in this update.
- JavaScript syntax validation passed. No new browser visual test has been performed.


## 2026-12-12 — Shallow wall-box proportions
- User clarified the terminal should be mounted on a shallow shoebox-like box fitted to the wall, with the switch physically on the box; current terminal still stretched too much as the player approached.
- Changed the wall-mounted unit's projected dimensions to a wider, shorter fixed wall-plane footprint (0.22 wall-tile width by 0.18 wall-height) instead of the previous narrow/tall 0.13 by 0.255 footprint. Kept the CRT-over-switch layout and fixed wall-face attachment. This preserves perspective scaling while correcting the unit's proportions; it is not a camera-facing sprite.
- Syntax validation passed. No browser visual test performed.


## 2026-12-12 — Restore freestanding switches; preserve wall exits
- User explicitly requested switches return to freestanding placement because repeated wall-mount attempts caused regressions.
- Removed the switch wall-face ray-rendering pass and its wall-mount selection. Re-added each switch at its original world coordinates to the existing sprite collection, which uses the existing freestanding post-mounted switch renderer. This restores the post-based placement without camera-following wall fixtures.
- Inspected all level exit coordinates: Level 1 (14.25,11.5), Level 2 (22.5,16.5), Level 3 (25.5,19.5), Level 4 (25.5,19.5), Level 5 (24.5,18.5). Kept these unchanged. The same wall-mounted exit-art ray-rendering mechanism is shared across levels; Level 2 is not a separate implementation. The original exit artwork remains on the wall at the existing exit coordinate's adjacent backing wall tile.
- No level maps, enemy data, pickups, progression, or exit coordinates changed. Inline JavaScript syntax validation passed. No browser playtest performed.


## 2026-12-12 — Solid black ceiling trial
- Replaced only the perspective-sampled ceiling texture loop with a single solid near-black fill (#050505) across the ceiling area in every level.
- Left the floor renderer, wall raycasting and textures, ambient overlay, sprites, lighting outside the ceiling fill, controls, enemies, combat, maps, switches, exits and progression unchanged.
- This removes the repeated world-space ceiling sampling loops and their per-sample colour calculations. Inline JavaScript syntax validation passed. Browser appearance and frame-rate impact have not yet been tested; user is to check the live game for smoothness and visual preference.


## 2026-12-12 — Replace procedural wall decoration with repository textures
- Loaded the existing eight repository wall images and mapped them into the shared ray-cast wall renderer. Level 1 uses the two blood-brick images; Level 2 uses both damp-rock images; Level 3 uses both light-metal images; Level 4 uses both dark-metal images; Level 5 uses the blood-brick pair.
- Texture variation is selected by fixed world-tile coordinates so the same wall tile retains its artwork as the player moves. The renderer samples the image horizontally from the ray's wall-hit coordinate and scales it to the wall slice. Distance/side shading remains; the old procedural brick courses, wall seams, random conduit/grille/placard details and decorative wall marks were removed.
- Kept the existing ceiling, floor, ray casting, exit artwork/animation overlay, sprites, switches, maps, enemies, weapons, controls, combat and progression unchanged. No new image assets were added; all ten texture references point to the eight existing repository files (the two brick files are reused for Level 5).
- Inline JavaScript syntax validation passed. No browser visual test or performance test has been performed. User should inspect all five levels for texture appearance, scale, orientation and visible repetition before further changes.


### 2026-12-13 — Wall texture seam mirrored-tile trial

- User reported that visible wall texture seams persisted after multiple refreshes, incognito testing, and two prior renderer sampling adjustments.
- User proposed alternating each original wall image with a horizontally mirrored copy to make neighbouring tiles meet edge-to-edge. Implemented this as an in-memory canvas copy and alternate tile selection in the shared wall renderer.
- The user is testing Level 2, which uses the Damp Rock texture set. The change applies to all levels, not just Level 1 or Level 2.
- Commit: `0bdd9fe9d699aaa26d5cfc0239ecd0b8f578cf15`; only `index.html` changed in that commit. No uploaded image files were modified.
- No live browser verification yet. Await the user's Level 2 result after GitHub Pages deployment. Keep the experiment isolated and revert only this commit if it causes a regression.


## 2026-12-13 — Restrict mirrored wall tiles to Blood Brick

- User playtested the mirrored-tile experiment in Level 2 and confirmed it had deployed. Alternating original/mirrored Damp Rock tiles made some rock formations look unnaturally skinny and upright; the visible joins/seams remained.
- Restricted mirrored-tile selection in the shared renderer to Level 1 (Blood Brick). Levels 2–5 now use their original unmirrored wall images. The in-memory mirrored canvases remain available for the Level 1 brick experiment.
- Game-code commit: `638199e67dbae7ba5bb51dc8330a71cf4b767633`. Only the texture-selection condition in `index.html` changed.
- Status: the Level 2 distortion is addressed in source; live deployment/playtest of this follow-up commit is pending. The wall seam problem remains open and unresolved. Next investigation should inspect source image edge pixels and renderer sampling rather than apply another speculative visual tweak.


## 2026-12-13 — Exact-pixel wall ray sampling
- Removed the shared wall renderer's two-pixel ray stride / three-pixel overlapping draw and fractional horizontal source crops.
- The renderer now casts per screen column and draws a one-pixel-wide slice using a nearest-neighbour source texel with smoothing disabled. Wall assignments, Level One mirror selection, shading and exit rendering remain unchanged.
- Canvas 2D has no configurable WebGL `REPEAT` or mipmap settings; this path uses `drawImage` rather than a GPU texture sampler.
- Source commit: `d0672fb97a466d2f44f98abd834ccdd5a5b3dc7e`. Inline JavaScript syntax validation passed. Live visual verification remains outstanding; full-width raycasting performs approximately twice as many wall casts as the previous two-pixel stride, so performance should also be observed.
- Conversation continuity: see `CHAT_HISTORY.md`.


## 2026-12-13 — Exact grid traversal for wall rays

- User described vertical wall joins appearing/disappearing during slow movement and identified approximate wall-hit / texture-coordinate sampling as a likely cause. User is separately investigating close-wall movement distortion; that behaviour is explicitly out of scope for this change.
- Re-inspected the current source and found that `cast(a)` did not traverse grid boundaries. It advanced the ray in fixed 0.025-unit increments, then inferred the wall side from the sampled point's position within the tile. This produced approximate hit coordinates and could select the wrong face near a corner.
- Replaced only `cast(a)` with grid-based DDA traversal. The ray now advances to the next exact X or Y grid boundary, identifies the entered wall cell and face, and calculates the hit point from the ray parameter. The existing wall renderer continues to derive its horizontal texture coordinate from that hit point. No player movement/collision, texture assignments, shading, sprites, or gameplay logic was changed.
- Game-code commit: `7e5296d4440c938775b0fdb61096e4e03b7ec561` (`Use exact grid traversal for wall ray hits`). Only `index.html` changed.
- Validation: inline JavaScript compiled successfully with `new Function`. No browser gameplay or live GitHub Pages deployment test has been performed. The user will inspect the deployed result when notified after deployment verification.
- Next: verify deployment before asking the user to test. If seams persist, inspect UV orientation/continuity and the source texture's actual edge pixels. Keep the user's separate close-wall distortion investigation isolated.


### 2026-12-13 — Player wall approach clearance

- After the user confirmed that exact grid DDA had eliminated the visible wall-texture joins, began a separate investigation of close-wall visual disorientation.
- Added a 0.2-map-unit player collision radius to movement. The candidate X and Y positions are checked at the centre and eight points around the player, preventing the player from approaching wall faces as closely as before.
- Game-code commit: `62a5eecfa1b947976c50c0d802858d2e4a1c8c1e` (`Add player wall clearance margin`). Only `index.html` was changed.
- Inline JavaScript syntax validation passed. No browser playtest or live deployment verification has yet been performed.
- The DDA ray traversal, wall texture sampling, wall shading, maps, enemies, weapons and progression were not changed. The minimum ray-distance/render-height clamp remains untouched.

**Next:** Verify the Pages deployment, then assess the close-wall approach in-game. If the player clearance improves movement but the visual distortion remains, consider a separate minimum ray-distance clamp as the next isolated experiment.


### 2026-12-13 — Increase player wall clearance

- User reported that the first 0.2-map-unit clearance trial improved close-wall appearance substantially, but wall bricks still appeared roughly twice as wide at closest approach.
- Increased only the player collision radius from 0.2 to 0.3 map units. The eight-point clearance sampling and movement logic are otherwise unchanged.
- Game-code commit: `e3cebe3c4ab0133b220db7b83a9fcfdf2bb9174e` (`Increase player wall clearance to 0.3`).
- Inline JavaScript syntax validation passed. No browser playtest or deployment verification has yet been performed for this increment.

**Next:** Deploy and let the user assess whether the increased stand-off distance removes the remaining close-wall brick-width distortion. Continue with small isolated increments if needed.


## 2026-12-13 — Tighten firearm aiming tolerance

- User reported that rifle/pistol shots could hit demons when the aim was visibly beside them, and requested a modest tightening of the hit tolerance.
- Changed only the non-shotgun angular spread in `shoot()` from 0.16 radians to 0.10 radians (about 9.2° to 5.7°). Shotgun spread remains 0.30 radians; damage, range, ray obstruction checks, enemy size, and all other combat logic are unchanged.
- Game-code commit: `00b89b73a03f8befa952e1efe4a1b3122cc2264f` (`Tighten rifle and pistol aiming tolerance`).
- All inline JavaScript script blocks compiled successfully before commit. No browser gameplay test or deployment verification has yet been performed.
- Next: verify the Pages deployment, then assess whether rifle/pistol shots now require more accurate aim. If the adjustment is too strict or still too broad, tune only this spread value in a separate commit.


## 2026-12-13 — Level-specific procedural floor colours

- User approved subtle floor colour variations without adding floor textures.
- Updated only the procedural floor palette in `draw()`: Level 1 Blood Brick uses muted reddish-brown; Levels 3–4 metal use cool neutral grey; Levels 2 and 5 Damp Rock use muted sandy brown. The existing world-space grain, mottling, flecks, perspective sampling, and lighting remain; fleck colour now follows the palette.
- No image assets, floor geometry, texture loading, or rendering resolution changed. The same floor sample loops and operations remain, so this adds no texture fetches or additional sampling loops.
- Game-code commit: `6ecd57394836a2cc825c547461a3638785992785` (`Give each level a matching floor colour`). Inline JavaScript syntax validation passed. No browser visual test or Pages deployment confirmation yet.


### 2026-12-13 — Correct rifle and pistol hit detection

- User reported that the pistol could still hit a demon when visibly aimed beside it, despite the earlier angular tolerance reduction.
- Root cause: the previous code checked the enemy's own angle by casting a ray redirected toward that enemy. This validated line of sight to the demon, but did not require the shot to follow the player's actual aim direction.
- Changed only the target-selection logic in `shoot()`: rifle and pistol now use one ray along `player.a`, test the enemy's perpendicular distance from that centreline against a narrow 0.18-map-unit hit radius (0.9 for the much wider Warden), and reject targets behind a wall. The shotgun's existing 0.30-radian spread logic is unchanged.
- Game-code commit: `7665d30c79aa4aeeeee9dff146375574bc9d74e3` (`Use centreline hit detection for rifle and pistol`). The single inline JavaScript block compiled successfully with `new Function` before commit.
- No browser playtest or GitHub Pages deployment verification has been performed. User should reassess pistol/rifle precision after deployment.

**Next:** Implement the requested proximity/line-of-sight demon groan as a separate change, applying it to regular demons, the Armoured Demon, and the Warden. Keep audio synthesised with Web Audio; do not add audio assets unless the user requests them.


### 2026-12-13 — Demon proximity and line-of-sight groan cue

- User requested a low groaning warning when a demon is visible or the player is approaching one, applying to every demon type including the Armoured Demon and Level Five Warden.
- Added one shared audio cue: it triggers when any living enemy is in the player's view with a clear line of sight, or within 5.2 map units as a proximity warning (including around corners). Multiple nearby enemies do not stack separate groans; the shared cue has a 3.1-second cooldown.
- The groan is synthesised with the existing Web Audio oscillator system (a low descending sawtooth layered with a quieter triangle tone). No audio files, images, textures, or external assets were added. The existing sound toggle controls it.
- Game-code commit: `356f19aa0670b738cbadd3fe183fa6c71cbf7a3e` (`Add proximity-triggered demon groans`). The single inline JavaScript block compiled successfully with `new Function` before commit.
- No browser audio test or GitHub Pages deployment verification has been performed. The perceived sound quality, audibility, and trigger distance still need user playtesting.

**Next:** Playtest the groan cue and the new rifle/pistol centreline hit detection after deployment. Adjust either independently if needed.


### 2026-12-13 — Classic bottom marine status HUD

- Replaced the top-of-screen status strip with a DOOM-inspired industrial status bar fixed to the bottom of the gameplay view.
- Reorganised the existing health, armour, kill count, ammunition, shell count, weapon, keycard and switch values around a central marine portrait. Existing DOM IDs and gameplay stat updates were retained.
- Added a small original pixel-art marine portrait drawn to a dedicated 64 × 64 canvas. The expression changes during a damage flash and becomes more strained as health falls; no external sprite asset is required.
- Moved the first-person weapon upward to sit above the new status panel. On landscape mobile layouts, the panel is narrower and the movement/look joysticks and action buttons are raised to keep clear of it. The portrait and bottom HUD are hidden in the existing portrait-orientation rotate prompt.
- Source commit: `ac3e7a02a66ad86ea87c2033b309e3b38f95059d`.
- **Checks performed:** the complete inline JavaScript passed `new Function(...)` syntax compilation. The existing stat element IDs were preserved. No browser visual test, gameplay test, mobile layout test or GitHub Pages deployment confirmation has yet been completed.
- **Next check:** inspect the bottom bar and portrait at desktop and landscape-mobile sizes; confirm the face reacts when the player takes damage and that the raised weapon and touch controls remain unobstructed.


### 2026-12-13 — Unlock Web Audio from the game-start gesture

- Investigated the report that no demon groans were audible. The groan cue was present in the shared enemy update loop, but audio initialisation/resume was only attempted when sounds were played from the animation loop. Browsers can keep Web Audio suspended until it is resumed directly in a user-activation handler.
- Updated the Start button, level-select buttons and Resume button handlers to call the existing `audioReady()` before entering/resuming gameplay. No enemy trigger distances, cooldowns, sound synthesis, volume levels, or gameplay behaviour were changed.
- Game-code commit: `b655ef9396ae026dd51bf66a695efd18aa9b9dd4`.
- The complete inline JavaScript passed syntax compilation. Actual browser audio playback and Pages deployment are not yet confirmed.


### HUD refinement
The bottom status bar uses a narrower centred layout on mobile landscape so the movement and aiming joysticks can sit to either side. Status values use a deep blood-red palette, with health, armour percentage, ammunition, shell count, numbered weapon slots and a compact central marine portrait. The MAP and SOUND toggles remain in their existing positions.


### 2026-12-13 — Rebuild the classic stone DOOM status bar

- Used the new repository screenshot as the visual reference and replaced the previous modern three-section HUD with a six-part classic status bar: AMMO, HEALTH, numbered ARMS, central marine portrait, ARMOR percentage, and a four-type ammunition reserve panel.
- Replaced the helmeted procedural portrait with a bare-headed pixel-art marine face. Damage and low-health expressions remain dynamic.
- Added a layered, mottled grey stone-like panel treatment and larger chunky blood-red numeric readouts. The bar remains centred and narrower on mobile landscape to preserve space at the sides for the joysticks; portrait mode keeps the existing rotate prompt behaviour.
- Preserved existing gameplay state IDs for health, armour, ammo, shells, kills, keys, switches and weapon selection. Bullet reserve display is synchronised with the current bullet ammunition value; unavailable rocket and cell reserves display zero.
- Game commits: `104f86486ad41bcbed996f1bb8c4b472e44f92d6` (HUD rebuild) and `e12006153be78d39f65ce0c5100e3355f651466d` (bullet reserve synchronisation).
- The inline JavaScript passed syntax compilation before the HUD rebuild commit. No browser screenshot comparison, device test or GitHub Pages deployment has yet been confirmed.


### 2026-12-13 — Refine HUD spacing from Screenshot_gaps.jpg

- Inspected the repository's `Screenshot_gaps.jpg` and the final five-column HUD CSS in `index.html`.
- Widened the HUD cap from 760px to 800px (with a 90vw viewport limit) to reduce excessive outside gaps beside the mobile controls.
- Reduced horizontal edge padding from 9px to 5px on larger layouts and from 5px to 3px on coarse/mobile layouts, while increasing the internal column gap from 7px to 9px on larger layouts and from 3px to 5px on coarse/mobile layouts. This tightens the outer edges while giving the HUD sections more separation.
- Preserved all five visible readout columns, their contents, stone styling, red numerals, and control positions.
- Source commit: `b4f0a4158d92ecf6443ffd544cb808f9bdda122b`.
- **Not yet verified:** source CSS was updated, but no live browser/device screenshot or gameplay test has been performed. Check the HUD against `Screenshot_gaps.jpg` on landscape mobile and desktop; confirm it does not overlap either joystick.


## 2026-12-13 — Lower reserve-ammunition numbers slightly

- User supplied `Screenshot_close.jpg` and confirmed the HUD was very close to the intended layout, with the four right-hand reserve values needing a small downward adjustment.
- Moved only the reserve-panel numeric values down by 3px using a relative offset. The BULL/SHEL/ROKT/CELL labels, panel position, other HUD values, and controls are unchanged.
- Game source commit: `ebf463446475b5b3f5a92c7839829ee03f82d189` (`Lower HUD reserve numbers slightly`).
- Health investigation: inspected all `player.hp` assignments and the Level 1-to-2 transition. `loadLevelTwo()` does not assign or reset health; `player.hp` is carried forward. The only explicit health reset found is the new-game `reset()` setting it to 100. Combat damage and health pickups are the other health changes. No health adjustment was made without confirming when the reported drop occurs.
- No browser/device test or live deployment verification has been performed.


### 2026-12-13 — Lower marked HUD readouts from Screenshot_hopefully last attempt .jpg

- Inspected the annotated screenshot stored in the repository root.
- Lowered the HEALTH value, the numbered weapon selector, and the four reserve-ammunition values by 5px within their existing status-bar panels. The status bar, panel artwork, joystick positions, and action buttons were not moved.
- Source commit: `5ac69108cf321d79968c4fd1175ecf8cc9fbd90f`.
- No browser/device screenshot comparison or live deployment verification has been performed.


## 2026-12-13 — Revert faulty HUD readout adjustment

- User reported that the last HUD adjustment did not move the health value and clipped the reserve-ammunition numbers.
- Inspected the current `index.html` and compared it with the immediately preceding version. The added `hud-readout-vertical-adjustment` CSS block was the only difference; its relative offsets were applied inside the HUD's `overflow:hidden` container, and the health selector did not match the live markup.
- Removed the entire faulty CSS block by restoring `index.html` exactly to commit `ebf463446475b5b3f5a92c7839829ee03f82d189`. This restores the previous HUD layout, including the earlier 3px reserve-number adjustment, without changing gameplay or other styling.
- No browser/device visual test or deployment verification has been performed.


### HUD readout alignment (small adjustment)
Moved the HEALTH value, ARMS weapon numbers, and RESERVE ammo values down by 2px. No panel dimensions, grid positions, or artwork were changed. This is a small visual trial for the reference screenshot and awaits the user's check.


### HUD readout vertical alignment trial — one-row drop
Moved the HEALTH value, ARMS selector numbers, and RESERVE ammo values down by approximately one reserve-row spacing (14px). The reserve artwork labels and HUD panel geometry remain fixed. This is a visual trial for user inspection; no browser/device rendering test was performed.


- Removed the temporary five-button level-jump selector from the opening splash screen. The start screen now presents a single **START GAME** button; normal level progression through gameplay exits remains unchanged.


HUD note: The temporary 14px downward readout offset was removed, restoring the previous positioning.


## 2026-12-13 — One-pixel reserve-ammo alignment trial

- User confirmed the reserve-ammo values were visible again after removing the previous 14px adjustment, and requested a much smaller downward movement.
- Applied a 1px downward offset to only the four live reserve-ammo numbers (BULL, SHEL, ROKT and CELL). The HEALTH value, ARMS selector, labels, artwork, panel geometry and gameplay logic are unchanged.
- No browser visual test or live deployment verification has been performed; awaiting the user's visual check.


## 2026-12-13 — Five-pixel reserve-ammo alignment trial

- User reported that the previous 1px downward movement was insufficient and requested a 5px adjustment.
- Changed the reserve-number offset from 1px to 5px total (not an additional 5px), affecting only the four live BULL, SHEL, ROKT and CELL values. All other HUD elements and gameplay logic remain unchanged.
- No browser visual test or live deployment verification has been performed; awaiting the user's visual check.


### 2026-12-13 — Reserve-ammo vertical alignment: padding trial

- User reported that the five-pixel downward position offset made the reserve values disappear and asked to approach the alignment by reducing the padding beneath them instead.
- Reverted the reserve-number offset from 5px to the preceding 1px trial position.
- Changed only the reserve panel's bottom padding from the existing 12px to 8px. The intent is to move the four stacked values slightly lower by changing the available row space, without translating the glyphs farther down.
- Scope is limited to the four reserve-ammo values and their containing reserve panel. Health, weapon selector, other HUD readouts, and gameplay are unchanged.
- No browser visual test or live deployment verification was performed. Await the user's visual feedback before making another adjustment.


### 2026-12-13 — Reserve-ammo invisible spacer trial

- User suggested adding an invisible line above the first reserve value (40) as a clearer way to adjust the vertical placement.
- Replaced the bottom-padding trial with a 4px invisible grid spacer at the top of the reserve panel. The four reserve rows remain in their existing order and share the remaining panel height.
- Restored the reserve panel bottom padding to 12px and kept the reserve-number offset at 1px. No other HUD elements or gameplay code were changed.
- No browser visual test or live deployment verification was performed. Await the user's visual feedback before further adjustment.


### 2026-12-13 — Reserve-ammo row spacing trial

- User confirmed the 4px invisible spacer puts the first reserve value (40) in the correct vertical position, but the four values appear too tightly packed.
- Added a 1px grid row gap between reserve rows and reduced the invisible spacer from 4px to 3px to compensate, preserving the first value's starting position as closely as the grid layout allows.
- Kept the 12px bottom padding and existing 1px number offset. No other HUD elements or gameplay code were changed.
- No browser visual test or live deployment verification was performed; awaiting the user's visual check.


### 2026-12-13 — Reserve-ammo 3px row-gap trial

- User reported the 1px gap produced little visible change and requested a 3px gap between reserve values.
- Increased the reserve grid row gap from 1px to 3px. Reduced the invisible leading spacer from 3px to 1px so the combined spacer-plus-first-gap remains 4px, keeping the first value's starting position as close as possible.
- Kept the 12px bottom padding and existing 1px number offset. No other HUD elements or gameplay code were changed.
- No browser visual test or live deployment verification was performed; awaiting the user's visual check.


### 2026-12-13 — Reserve-row gap cascade correction

- Investigation found a later HUD artwork-alignment rule explicitly set the reserve panel's grid gap to 0px, overriding the earlier 1px and 3px spacing trials.
- Added a final, narrowly scoped reserve-panel override after the later HUD styles: a 3px row gap with the existing 1px invisible leading spacer retained. This is intended to preserve the current downward position while making the requested gaps effective.
- No other HUD elements or gameplay code were changed.
- No browser visual test or live deployment verification was performed; awaiting the user's visual check.

Reserve-ammo row spacing was restored to the earlier four-row layout, retaining the 4px invisible leading spacer and existing 1px value offset.


### 2026-12-13 — Four-pixel reserve-ammo row spacing trial

- Added a 4px grid row gap to the reserve-ammo stack so the four values have even spacing. Retained the 4px invisible leading spacer, existing value offset, and all other HUD styling.
- No browser visual test or live deployment verification was performed; awaiting the user's visual check.


### 2026-12-13 — Correct reserve grid row tracks

- Corrected the reserve panel grid to explicitly define the 4px invisible leading spacer plus all four value rows. The prior four-row definition left the final value in an implicit row, causing inconsistent visible separation.
- Kept the 4px row gap and existing number offset. No other HUD elements or gameplay code were changed.
- No browser visual test or live deployment verification was performed; awaiting the user's visual check.


### 2026-12-13 — Increase invisible reserve spacer to 6px

- Increased only the invisible leading spacer above the first reserve value from 4px to 6px. Kept the 4px gaps between values and all other HUD styling unchanged.
- No browser visual test or live deployment verification was performed; awaiting the user's visual check.


### 2026-12-13 — Add a second invisible reserve spacer

- Restored the original 4px invisible spacer above the first reserve value and added a separate 4px invisible spacer above it. Preserved the 4px gaps between values and existing number offset.
- No browser visual test or GitHub Pages deployment verification was performed.


### 2026-12-13 — Preserve reserve value gaps with explicit tracks

- Kept the two invisible 4px leading lines that place the reserve values at the desired vertical position. Replaced the general row gap with explicit 4px spacer tracks between the four value rows so the values remain separated without changing the leading offset.
- No browser visual test or GitHub Pages deployment verification was performed.


### 2026-12-13 — Add invisible separators below reserve values

- Preserved the two leading 4px invisible lines that position 40 correctly. Removed the intermediate grid-gap tracks and added 4px of invisible separation below the 40, 8, and first zero, leaving the final zero as the last row.
- No browser visual test or GitHub Pages deployment verification was performed.


### 2026-12-13 — Place reserve invisible lines at requested rows

- Set exactly one 4px invisible line above 40, one below 40, and one below 8. Removed the extra leading line and the separator previously placed between the two zeros. Kept the four reserve values in order.
- No browser visual test or GitHub Pages deployment verification was performed.


### 2026-12-13 — Reserve-ammo label readability adjustment

- Revisited the reserve-ammo HUD after the user noted that the red numbers looked too large/tight relative to the small printed BULL/SHEL/ROKT/CELL labels.
- Inspected the repository screenshot `Screenshot_2027.jpg` and the original HUD sprite sheet `percentage .png`. Added visible live label text over the artwork at a slightly larger, heavier size, with a subtle contrast treatment.
- Preserved the calibrated four-row number positions, the rocket row, and all HUD panel dimensions.
- Commit: `4608cb0e9625aae99bf375a57b356db0456123ae`.
- Browser/mobile visual verification remains outstanding.
