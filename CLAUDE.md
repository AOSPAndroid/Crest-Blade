# Working on Crest Blade (원소검객)

The game was called Hyeolwol: Blood Moon. Storage keys (`hyeolwol_*`) and the test hook `window.__hw` keep the old prefix on purpose so saves survive; 혈월 / the blood moon is still the story's red moon.

Single-file browser game: everything lives in `index.html` (about 2,600 long lines, one IIFE).
No build, no dependencies beyond the vendored `three.min.js` (r128, global `THREE`, aliased `T`).
Fonts come from Google Fonts (Gowun Batang, Nanum Brush Script) with serif fallbacks.

## Layout of the script (search for the `/* ---------- name ---------- */` banners)

| Section | What is there |
| --- | --- |
| audio | `sfx()`, `noise()` WebAudio blips |
| input | keyboard, mouse, floating joystick, `pad` (slide-between touch buttons). Edge flags `inp.pA/pD/pP/pR/pQ`, held `inp.hA` |
| state | `G` (run/room state), `makePlayer()`, `RELICS`, `ET` (enemy stats), `newRun`, `nextRoom`, `spawn` |
| fx helpers | `part`, `text`, `heal`, `style`/`rankOf` (style rank), `addBlood`, `callout`, targeting |
| player | attack tables (`LIGHT`, `LAUNCH`, `WHIRL`, `GSLAM`, `SPIN`, `DASHA`, `CTR`), `updPlayer` state machine: idle, charge, attack, dodge, parry, exec, counter, art, hurt |
| elements | `ELEM`, `elemHit` (statuses + reactions), `elemBurst`, `artEnd`, `swapEl`, reward cards, `doHit`, `hitEnemy`, `doExec`, `perfect`, `strikePlayer`, `die` |
| enemies | `AI.<type>(e,dt,dist,angle)` state machines (`chase`/`wind`/`dash`/`recover`/`fade`), `updEnemy` (burn, air, freeze, poise, flinch), `separate` |
| world update | `update(dt)`, `roomCleared`, pause |
| three.js rendering | materials (`mat` = toon + `outlineMat` inverted hull), `buildGeo`, stages (`STAGES`, `applyStage`), `buildWorld` |
| characters | `humanoid()` rig builder, `applyPose` (spring joints), `walk`, `lunge`, `buildPlayer`/`updPlayerM`, `buildEnemy`, `POSE.<type>`, `updEnemyM`, death animation |
| velocity fx | blade ribbon, speed streaks, rush lines, painted slash strips (`slashTex`, `mkSlash`, `updSlash`) |
| HUD / render | `drawHUD` (2D canvas `#c` over WebGL canvas `#g`), `render`, `frame` |
| story mode: engine | `S` (story state), obstacle grid (`addObs`, `resolve`, `blocked`), water (`inWater`, bridges, islands), `storyPhys`, `Batch` (merges static meshes per material per 1000-unit chunk), map kits `kWalls`/`kGate`/`kHall`/`kPav`/`kHouse`/`kTree`/... |
| story mode: world builder | `THEMES`, `storyMats`, `paintGround`, `buildMini`, `buildStory` |
| story mode: runtime | `startChapter`, step machine `storyTick` (`talk`/`go`/`fight`/`dawn`/`end`), fights and waves, ambush packs, shrines, dialogue (`openTalk`/`advTalk`), `storyHUD` (objective, arrow, minimap) |
| story mode: chapters | `CHAPTERS` data: map size, walls and gates, roads, rivers, halls, villages, shrines, ambushes, steps and dialogue |
| story: dialogue and NPCs | flags (`flag`/`setFlag`/`cond`; `lore_*`/`mem*` persist, the rest are per run), `openTalk`/`showLine` (lines `[speaker, text, cond]`, `{set}`, `{rep}`, `{choice:{q,opts:[[label, flag, lines, fn, cond]]}}`), `bark`, `kNPC` + `npcCheck` (variants with `if`), `kLore` + `loreCheck`, guidance (`guide`) |
| open world | `OW` state, `descOf` (deterministic chunk description: site, biome, clan, roads, name), `FIXED`/`FIXED_BUILD` authored places, `owContent`/`owBuild` (chunk meshes, origin-relative), `owStream` (3×3 loaded, unload past 2), clans and `repAdd`, bounties `genBounties`, quest engine (`addQuest`, `qStage`, `owQuests`, `finishQuest`), `MAINQ` main storyline, `owSave`/`owStart`, `owMap`, `owJournal` |

## Story mode notes

- `G.mode` is `'arena'` or `'story'`. `AW`/`AH` are the current map size: 1100×800 in the arena, per chapter in story (up to 5400×4200). `setArena()` restores the arena world.
- Story maps are data in `CHAPTERS`. Gates must sit on a wall segment (within 25 units) to cut it; `ong:true` adds a half-moon outer wall. Fight, go, shrine and ambush points are kept clear of generated houses and trees.
- Every wall, building and tree registers an obstacle; `storyPhys` pushes the player, enemies and shots out each frame and keeps them inside a fight's barrier. Enemies chase in straight lines, so put fights in open ground.
- Placement uses a seeded RNG per chapter (`srand`), so a chapter's layout is the same every time.
- The four arena lamp lights are reused in story mode and move each frame to the four lamp spots nearest the camera.
- `__hw.startChapter(i, fresh, element)`, `__hw.tick(dt)`, `__hw.advTalk()` and `__hw.dbg.{blocked,inWater}` exist for scripted tests. Story progress is kept in `localStorage` (`hyeolwol_story`).

## Open world notes

- Open world runs inside story mode (`G.mode==='story'`, `S.open===true`), so `storyPhys`, fights, packs, shrines and death reuse the chapter code.
- Chunks are 1400 units and their edges sit on the 200-unit obstacle grid; keep every obstacle at least 70 units inside its chunk so unloading a chunk can delete its grid cells.
- Quest stages: `go`, `talk` (with `lines`), `fight` (`waves`, `R`, `r` tier, `pre`, `post`, `barks`, `taunts`), `nest` (completes when that nest is burned), `flag` (completes when a flag is set). A stage with `if` is skipped when its condition fails.
- Saves live in `localStorage` under `hyeolwol_open`. Main quests are saved by id and stage index and rebuilt from `MAINQ`; bounties are saved as data.

## Secret arts and breakables

- Section `secret arts (비술) and the breakable world`: `ARTS`, state `A`, `artBegin`/`artHold`/`artRelease` (press, hold, let go), `artsTick` (called from `update` after `updPlayer`), `artsRender`, `artsHUD`, `artsReset`.
- Input: `inp.pS` (pressed), `inp.hS` (held), `inp.pC` (cycle). An art ends when `inp.hS` goes false.
- Time: `G.tstop>0` freezes enemies, hostile shots and rings, timers and particles (`update` runs them with `dt=0` or skips them); the player runs on real dt. `G.thold` keeps it frozen while the Cleave is aimed or the rewind runs. The rewind pops `A.hist` snapshots (player position and health, enemy positions and health, every 0.1 s, 6 s kept).
- Breakables: `props` (`{x,y,kind,r,rot,dead}`), broken through `breakProp`. `doHit` calls `hitProps`, `aoe` calls `breakProps`, `propsPhys` handles collisions. Arena gets them in `nextRoom` (`arenaProps`), chapters in `buildStory` (`storyProps`), open-world chunks own theirs (`C.props`, merged in `owRefresh`).
- `debris` is drawn with one `InstancedMesh`; `scars` (crater, scorch, gash) are ground decals that fade; `twisters`, `booms` are short-lived effects. All are plain arrays synced to meshes in `artsRender`.
- The ideas came from Small Magic (Patch licence, cannot leave Patch): never copy its code or assets into this repo.

## Weapons, elements, enemy kinds

- Weapons: `WPN` (multipliers `range`, `dmg`, `spd`, `arc`, `kb`; blade shape `L`, `w`, `cv`, shaft `sh`; flags `twin`, `gb`; hook `hitE(e,p)`). `doHit` copies the attack with the weapon applied; `setWeapon` rebuilds the player model. The choice is `WSEL` (saved in `localStorage`).
- Elements: `ELEM`/`EK`/`EDESC` hold all eight. Fire, water, wind and bolt live in `elemHit`/`elemBurst`/`artEnd`; earth, venom and moon in `elemHit2`/`elemBurst2`/`artEnd2`, reactions in `react2`, statuses (`e.venom`, `e.mark`, `e.quake`) tick in `elemTick`. Grand arts: `castWall`, `castMiasma`, `castCrescent`.
- Enemy kinds: an `ET` entry with `base` is a variant of that type (same model, AI and pose) with its own stats, `tint`, model scale `ms`, speed `sm` and one rule. `spawn` turns it into the base type with `e.kind` set; rules live in `kindInit`, `kindTick`, `kindDeath` and two lines in `hitEnemy`/`strikePlayer`. A wholly new type still needs the full list under Conventions.
- Wood is the eighth element, added after the others (`ELEM.wood`, `EK.push`): `woodHit`, `woodBurst`, `woodReact`, `castGrove`, `woodUlt`, `groves`.
- Chapters: `CH1457` and `CH1866` are spliced into `CHAPTERS` after it is defined, so chapter indices are 0–6.
- Combo display: `comboHUD` (also draws hit sparks). Hunter polish: `slashFx` (element flourish along a cut), the sash ribbon in `elemRender`, dust in `elemTick`.

## Swing art, weapon identity, more arts

- `slashArt(k)` paints each element's slash strip (1024×256, drawn in 512×128 units): `body` for banded fills, then ornaments (`blob` foam, `tear`, `crescent`, `star`, `poly`). `slashTex` uses it for everything but enemy slashes. `mkSlash` adds an additive glow copy and takes `inr` (inner radius factor) and `gc` (glow colour).
- `swingFx` decides what a swing draws from `wp.fx` (`arc`, `twin`, `wide`, `great`, `thrust`, `spin`, `hook`, `smash`). Weapon rules are fields on `WPN` read in `doHit`, `strikePlayer` and the parry: `gb`, `int`, `armor`, `parry`, `dmgE`, `hitE`, negative `kb`.
- `weaponLift` runs after `updPlayerM` and rotates the weapon so its point never goes under the floor.
- Arts added in `ART2` (`legion`, `starfall`, `chain`): each has `cast(c)` and optionally `hold(dt)`. Ultimates: holding a Grand Art past 2.2 s sets `A.ult`; release calls `castUlt(k,sc)`. `arts2Tick` runs tidal waves and chain timers, `arts2Render` the casting aura.

## Finishing pass and grass

- `postRender` replaces the direct `renderer.render`: scene into `POST.rt` (multisampled on WebGL2), a bright pass and three or four half-size blurs (`mDown`), then `mFinal` (glow, saturation, S-curve, split tone, vignette, gamma, grain). The targets are linear, so `mFinal` applies gamma itself. `POST.on` (pause menu, `localStorage` `hyeolwol_fx`) falls back to the direct render, as does any error.
- Glow takes what is brighter than 0.93 in its brightest channel, and mostly only saturated colours: near-white surfaces get 12% of it, so pale robes, walls and blossoms under lamps do not flare. Effects that should glow need colour in them.
- `addGrass` scatters instanced tufts (one shared geometry and material, wind sway in the vertex shader, time in `grassU`) in 700-unit tiles so off-screen tiles are culled. Chapters call it from `buildStory`, open-world chunks from `owBuild`; the arena has none.

## Afterimages

- `ghostSnap(col, opacity, life, grow)` bakes the player model's current pose (every visible opaque mesh, world space, positions only) into one mesh with a tinted transparent material. `ghostSpawnTick` (from `artsTick`, game time) spawns them during dodge, art, counter and dash attacks; `ghostTick` (from `render`, animation time) fades and frees them. At most 18 live. `dashBurst` adds the dust, ring and ground streak.
- The dodge is the original forward roll; afterimages follow it.

## Forms, paired element, charged attacks, scene shaders

- Forms: `FORMS[element]` holds three entries `{id,h,n,cost,dur,pose,go(F)}`. `go` schedules the technique with `F_dash(F,at,angle,dist,dur,width,hit)` and `F_at(F,t,fn)`; damage goes through `fCut` (an arc, with the element's painted slash) or `fLine`. The player is in state `form` (untouchable); poses are `lunge`, `spin`, `flip`, `leap`, `still`. `curArts()` is `ARTS` plus the current element's forms, so art indices 7–9 change with the element.
- Paired element: `subEl()` is the element swapped from (`P.sub`). `swingFx` draws its slash inside the main one and `subHit` applies its status. `EMAX` caps owned elements at three (`offerCards` and `elemCard`).
- Charged attacks: `WPN[id].charge(p,a,base)` runs from `doHit` when the charged thrust lands; returning true replaces the thrust's own hit.
- Scene shaders: `RIM` (every toon material from `mat()`), `FOL` (foliage sway, assigned in `storyMats`), `WATER`. All take time from `grassU`.
- Snow is `frost` in code (`frostHit`, `frostReact`, `castBlizzard`, `frostUlt`, `blizz`); it slows through `e.frostN` in `updEnemy`.

## Polish pass: art bar, see-through, sound, numbers

- Casting arts: a number key (1–0) or a press on an art-bar slot selects that art and casts it (`inp.pS`/`inp.hS`); letting go releases it (`inp.dS` remembers the held digit, `inp.barS` a held slot, cleared by any `pointerup`/`mouseup` on `window`). F, the wheel button and the touch ARTS button cast the selected art.
- Art bar: `abarGeo` (layout: one row at the bottom on desktop, two rows of five at the top on touch), `abarSlot`, `abarHit` (called from the canvas, joystick and pad pointer handlers, like `miniHit`), `artBar` (drawn from `artsHUD`). The boss bar sits above it on desktop.
- See-through: `seeInject` adds a dithered discard to story materials for fragments near the camera-to-fighter line; `seeU` holds four points (player and the three nearest foes), set in `seeTick`. `SEE_P`, `SEE_R`, `SEE_F` are separate functions on purpose: three.js keys compiled programs on `onBeforeCompile.toString()`, so one wrapper function would make every material share one program.
- Sound: `tone` and `nz` (filtered looping noise with a sweep) feed one compressor (`aout`). `elSfx(k,big,vol)` is each element's voice, `whoosh(wq,heavy)` the blade. `sfx` and `noise` are the older blips.
- `text()` merges numbers landing on the same spot within 0.35 s, refreshes repeated words and stacks big labels (three at most per spot).
- The water Grand Art stream is `streamTick`; `frostTick` is the Snow element's tick. Function names in the one IIFE must be unique: a later declaration silently replaces an earlier one.
- Art and form damage was levelled against three dummies in the sandbox (single-target damage roughly 1.5 to 3 per blood, ultimates above their Grand Art). Re-measure the same way after changing numbers.

## World art pass

- `GND` (ground shader) adds world-space noise to the arena floor, chapter ground and open-world chunk ground: large mottling, patches, grain and a warm/cool drift. Ground canvases are under one pixel per unit, so fine detail belongs in the shader or in real geometry, not in the paint.
- Plazas are thin slabs (`paveSlabs`, material `M.pave`, a tiling flagstone texture) laid over the painted rectangle. Their top is at 0.3 so ground decals (scars at 1, contact shadows at 0.7) still show.
- `aoAt(x,y,w,d,a)` lays a soft dark decal (`M.ao`, texture `aoTex`) under houses, halls and trees.
- Trees are clusters of `SG.leaf` (a jittered icosphere with smooth normals): broadleaf canopies from eight blobs in two tones, pines as flat cloud pads on a stepped trunk (`pine`, `pine2`, `snowL` for snow caps). Foliage colours are deliberately dark hex values: toon materials under the moon, fill and lamps come out roughly 2.5 times brighter, and anything pale clips to white and blooms.
- Trees v3 (`kTree`): trunks are five overlapping tapered segments along a bend with a root flare and angled limbs; canopies have a dark underside shade (`pineD`, `blossomD`, `mapleD`, low-poly `SG.ico`), the body, and lit crowns; pine pads get a side lobe and a fifth top pad; blossoms and maples drop a litter decal (`M.petal`, `M.leaflit`); most trees get a bush and sometimes a stone at the foot.
- Grass tufts have nine blades with dark roots; props use `propTex` plank and stave textures; roof tiles are a 128-pixel texture with rounded ridges.
- HUD bars are drawn by `hbar` (gradient, gloss line, gold frame).

## Character pass

- Model scale `MS` is 1.45. Going much higher makes weapons look like they reach farther than their hitboxes.
- `humanoid(M,o)` takes `o.leg` (leg length factor, default 1.2), `o.headS` (head scale, default .87), `o.hemK` (skirt flare factor, default .9) and `o.trim` (hem and cuff band colour; default is the robe colour at 55%, `false` turns it off). Pleated and jagged skirts get no hem band.
- `CHR` is the character shader (set in `MF` for every character material and in `npcM`): darker toward the feet by world height, cool shadow tint against warm lit tone, a faint cloth weave from local position, a moonlit rim, and a soft roll-off above 0.72 so saturated robes keep their hue instead of clipping.
- Townsfolk (`kNPC`) are rigged figures from `npcFigure`, dressed by kind from `NPCK` (gat, helmet, hair bun and pin, the shaman's streamers) and posed at rest. They are plain meshes in `S.world`, not batched; their materials are cached on `M_` through `npcM`.
- `G.camK` multiplies the camera distance (debug only, default 1); handy for inspecting models close up from `__hw.G`.

## Interface

- The main menu holds only the title, story line and mode buttons; the controls list lives in the `#help` overlay (`helpB`/`helpBack`, Esc closes it).
- Overlays never bury their buttons: in `#pause` the buttons come before the move list (`.mvh` label, `.keys` scrolls inside its own box), and on wide or landscape screens the list moves to a second column.
- Buttons: `button.big` (primary, red), `button.ghost` (secondary; light on parchment, gold-edged inside `.free`), `button.link` (quiet text link). All have hover and `:focus-visible` states.
- Pickers: `#ecards` wraps five over four, `#wcards` is a four-column grid of parchment cards, `#cards` (talismans) stay gold. Landscape phones scroll them sideways; upright phones show two per row.
- The interface CSS pass sits in one block at the end of the stylesheet (`interface pass`) and overrides earlier rules.

## Parry and dodge timing

- Windows: parry 0.22 s from the press (`parryWin`), shrinking to at most 72% after repeated whiffs (`parryFat`); a whiffed parry locks for 0.32 s. Perfect dodge 0.21 s (`perfWin`), dodge i-frames 0.3 s.
- The parry does not root the hunter: movement continues at 72 units/s (about 30% of walking speed), with the legs walking under the guard pose.
- `parryFace` turns a parry toward the foe about to strike (a wind-up, a lunge or a shot heading in), not the cursor, and `strikePlayer` accepts a parry within 2.3 rad of facing.
- Grace beat: a blow that lands while the player is idle, attacking or charging is held for 0.07 s (`p.grace`); `graceTick` (after `updPlayer`) resolves it once the player is in parry or dodge, or when the beat runs out. `p.graceOff` stops the held blow from being held again. Unblockable blows still only respect dodges.
- Cue: an enemy's ring turns white and thicker for the last 0.22 s of its wind-up, and foes within 330 units chime once (lower note for purple, dodge-only blows).
- Measured with scripted presses against a gang-si, guard and noble: parry works from 0.22 s before the hit to 0.06 s after; perfect dodge from about 0.06 s before to after the hit.

## Element mastery and crests

- Levels I to III already unlock mechanics (`EDESC`: II changes finishers, III changes the Blood Art). They are now visible too: `lvEcho` adds one echo of each cut at II and two at III, the blade's emissive glow strengthens with level, and at III `awakenRender` draws two counter-rotating rune rings under the hunter with rising motes. `elemLevelUp(k,lv)` (called from `elemCard` and `sbxSetEl`) shows a banner with what the level unlocks, a burst and a chime.
- Crests: `CREST[k]` holds each element's character and three colours; `crestPaint` draws the emblem (fire: curling flame tongues; water: seigaiha fans; wind: spiral gusts; lightning: zigzag bolts and drums; earth: tortoise-shell hexagons; venom: drips and bubbles; moon: crescents; wood: leaf wreath; snow: a branched snow crest). `crestTex` is flipped (`flipY=false`) so the character reads correctly on the ground. Crests are 1024 px (768 on touch devices), signs 512 px, slash strips 2048×512 (1024×256 on touch devices); textures are built only for elements that are used.
- While a Grand Art gathers, `sigA`/`sigB` use `crestMat(k)` instead of the plain sigil. `crestStamp(k,x,y,R,life)` blooms a crest on the ground where the art lands (ultimates get a bigger one) and a `signTex` sprite of the character rises and fades above it. Six at most, pooled in `crPool`.

## Effect art

- Every special attack stamps a crest (`crestStamp`): Grand Arts and ultimates use the element's crest; forms (small, at the hunter) and charged attacks use the current element's; the blood arts have their own (`CREST.blood` 血 for the Blood Art, `vortex` 渦, `time` 時, `cleave` 斬, `legion` 影, `starfall` 星, `chain` 鎖), drawn by `crestMotif` (drops, tomoe, clock, slash, stars, links). Eight at most at once.
- Wood's grove is a bamboo grove (`mkGrove`/`updGrove`): one textured cylinder per stalk (nodes painted in `bambooTex`, UVs scaled per height in `bambooGeo`), merged leaf sprays (`leafSprayGeo`), a moss-and-litter disc (`mossTex`), sway and drifting leaves.
- Earth walls are faceted rock (`rockGeo`), earth and ice spikes are leaning faceted shards (`shardGeo`, one cached material per colour in `shardMat`), the venom cloud is two turning layers of `miasmaTex` with bubbles, the blizzard ground is `frostTex`, and the tornado layers carry scrolling brush streaks (`windTex`).
- Painted effect textures are built once on first use through `tx()`; `texDisc(map,opacity,additive)` makes a flat textured disc.
- Awakened (element level III): `awakenRender` turns the element's crest underfoot, draws a rising-wisp aura sprite (`auraTex`) tinted by the element, and emits element-specific motes.

## Swimming, practice, roadside events, frame rate

- Swimming: `storyPhys` no longer pushes the player out of water (foes still are). `swimPre` (before `updPlayer`) sets `P.swim`/`P.swimK`, blocks attacks, parries and arts, pauses stamina regeneration, and turns a dodge press into a stroke (`P.stroke`); `swimSpeed()` scales idle movement. `updPlayerM` sinks the model and poses a stroke.
- Practice (sandbox tab `prac`): `G.prac` holds the pool, field size and scoreboard; `pracTick` (from `sbxTick`) keeps the field full from `PRAC_POOLS`, and a training dummy (`e.dummy`, skipped by `updEnemy`) refills its health and feeds a 5-second DPS window. `pracHUD` draws the scoreboard. Parries and perfect dodges are counted in `strikePlayer` and `perfect`.
- Roadside events: `OW.ev` is one event at a time (`caravan`, `duel`, `altar`, `lantern`, `cache`, in `OWEV`), spawned by `evSpawn` every 45–80 s in wild, lake, ruin and camp chunks, ahead of the player. `evTick` runs from `owTick`; caravan, duel and altar reuse packs (`startPack`), the duelist is spawned directly with 3.2× health. `evRender` draws the light pillar, crest and lanterns; `evHUD` the edge arrow and lantern timer. Events are not saved.
- Wind Grand Art: an instant gust on release (cone in front, damage and launch) plus the tornado.
- Frame rate: `frame` is uncapped by default (follows the display); `FPSCAP` (pause menu, `hyeolwol_fpscap`) caps at 60 or 30. Camera follow and slow-motion tint are time-based, so they look the same at any refresh rate.

## Act II, new foes, balance, sound

- Act II (잔월 · The Waning Moon) starts six seconds after the Act I ending (`act2Start`, also for saves that already ended Act I): `m6` at the Temple of Bells, then `m7a` Fox Hollow (8,-3), `m7b` the Drowned Ferry (-3,7), `m7c` the Iron Prison (6,6) in any order (`m7Check`), then `m8` the Blood Spring (0,-9) and `owEnding2`. The four places are `FIXED` sites of kind `keep` with their own `FIXED_BUILD`. Flags: `trust_abbess`/`doubt_abbess`, `fox_spared`/`fox_slain`, `fox_truth`, `haerang_bell` (skips the binding fight), `prison_freed`, `m2_end`. New speakers: `abbess`, `fox`, `haesol`, `warden`, `spring`.
- New foe kinds (rules in `kindTick2`, `kindDeath2`, `kindHUD2`): `bloat` (poison burst on death), `drummer` (nearby foes move 30% faster via `e.drumB`), `lancer` (wind-ups are always unblockable), `mirror` (splits into two `mirrorling` at half health), `gumiho` (blinks behind the player), `jailer` (telegraphed chain that pulls the player unless they dodge; `P.pullT`). `newKinds(pool,tier)` adds them to the arena and open-world pools.
- Balance: `setTier` health 1.3 + 0.08 per tier, damage 1.2 + 0.04 per tier, at most 10 foes on the field. Open-world mastery (`OW.mast`, saved): each fight, pack, roadside cache or lantern trail adds 1.5% damage and 1.5 max health, up to 40 (`applyMast`, `mastGain`).
- Named fight-wave foes show `e.nm` in their label instead of the kind name.
- Sound: `aout()` is a bus with a generated convolution reverb into the compressor. `hitSnd`, `clankSnd` (armoured foes), `clang` (parry), `deathSnd`, `dodgeSnd`. Music: `musicTick` (from `frame`) schedules plucked pentatonic notes over a drone and adds a janggu pattern in fights and boss fights; `MUSIC` (pause menu, `hyeolwol_music`).
- The scroll wheel cycles the secret arts (`wheel` listener on the canvas).

## Resolution

- Desktop (not `coarse`): open-world chunk ground 1024 px (512 on touch), arena floor up to 4096 px, chapter ground 4096 px, building material textures in `storyMats` painted at 2× through its `tex` helper, prop textures 128 px, shadow map up to 4096 px, and every canvas texture uses the GPU's maximum anisotropy. Touch devices keep the lighter sizes.
- Roads: worn ruts and a lighter crown in both chapter and open-world ground, plus `roadPebbles`.

## Gait and interaction

- `walk(Q,ph,a)` blends a walk (inverted-pendulum bob, loose arms) into a run (flight bob, knee drive, pumping arms, forward lean) by speed, with pelvis and shoulder counter-twist and push-off. `motion` advances the cycle by distance over a stride of 38 + 0.13 × speed units (scaled by the caller's rate), so feet stay close to planted. Measured planted-foot slide: walk 18, jog 26, run 50 units/s.
- Swimming v2: `swimFx` (from `swimPre`) runs the crawl phase (`P.swimPh`), hand-entry splashes, a V wake, and the dive (dodge in water: `P.dive` ~0.95 s, 14 stamina, i-frames, faster, bubbles, resurface splash; `P.diveK` sinks the model and hides the sash). `updPlayerM` pitches the body to the waterline (`u.b.rotation.z`), poses a front crawl with flutter kick, and hides the weapon; `swimFoam` draws a foam collar.
- Earth and Wood visuals (`fissure` amber seam scars, `dust`, `shardRing`, `earthSwing`; `leafBurst`, `woodSwing`, `thornAt` needle thorns via `spike(...,w)`, `sproutTick`): swings, the Crack, the finisher burst, the wall, the quake, seeds, rooting and the World Tree all have their own shards, fissures, thorns, leaves and petals.
- Slash motifs: `JPAINT[k]` paints each element's strip in a Japanese motif (water great-wave crests, wind kumo scroll clouds, bolt raimon spirals and thunder drums, venom wisteria racemes over a green poison band, moon kasumi mist bars and crescents, wood a leafy sakura branch, snow yukiwa crests; fire and earth deliberately keep their earlier paintings in `slashArt`, by the owner's preference). `slashArt` scales each painting vertically (per-element table) so it fills the strip. In `mkSlash` the painted strip sits on a band along the blade's edge whose width follows the arc (`arc/3.3` of the range, so the 4:1 painting keeps its proportions; stretching it across the whole sweep smears motifs into stair-stepped stripes), and a separate vertex-coloured additive fan (`userData.fan`) fills the inside of the sweep. Element slashes glow more, last 0.42 s, and finishers stamp a small crest. Always judge slash art in a fight, not as a flat strip.
- `owWildFill` seeds three or four landmarks per wild chunk (camp with a traveller, pavilion, stone circle with a shrine or ambush, pond, ruin with loot and an ambush, guardian totems, a jar cache, a blossom meadow). Roadside events come every 32–58 s.
- Open-world map (`owMap`): the minimap is round with a compass frame; the full map zooms to fit explored chunks around the player. Both draw parchment with a chunk grid, biome marks seeded by `hs` (trees, hill arcs, field lines), two-tone roads, dimmed neighbours of explored chunks with a "?" on undiscovered sites, a star for `keep` sites, and a pulsing ring for an active roadside event. Village names only show when a chunk is over 120 px wide.
- Touch buttons (landscape): two arcs around ATTACK, set in the last `.tb` media block (inner: dodge, blood art, parry; outer: talk, arts, swap, pick).
- Interaction: in story mode, people (`npcCheck`), notes and memories (`loreCheck`), shrines, and quest `talk` stages with a radius of 160 or less wait for a press. `iaGate(x,y,label)` registers the nearest prompt in `G.iaP` and returns whether the press (`inp.pI`, from G, Enter or the touch button `#bI`) happened this frame; `iaHUD` draws the prompt and shows the touch button. Larger-radius talk stages (scene beats after fights) still play on their own.
- Open-world theme borders: `owSeam` paints, in both chunks, the average of the two ground colours at full strength on the seam fading inward over 520 units, plus soft speckles of both grounds (and corner patches). `owGrassBlend` gives `addGrass` a palette mix and a density ramp across the same band. `stageMix` eases sky, moon, fog, background and lamp colours toward the current theme (open world only).
- Testing animation from scripts needs a fake clock (`performance.now`), because animation time comes from real frame time, not `__hw.tick`.

## Effect resolution

- `tx()` paints any effect texture of 256 px or less at twice the size on desktop (the draw function still works in the original units). `buildGeo` uses more segments on desktop for spheres, cylinders, discs, rings and waves.
- Sparks (`pts`) use a small shader: attribute `pv` holds size and fade per particle, drawn as soft round glows (premultiplied, half additive), sized from `p.size`. Flashes (`booms`) are a camera-facing glow sprite plus a ground disc sharing `boomTex`, not a flat-coloured sphere.

## Render resolution

- `QUAL` (pause menu, `hyeolwol_q`): `auto`, `high` (full), `low` (60%). `qualK()` gives the factor `RSK` that `glResize` multiplies into the WebGL pixel ratio; the 2D HUD canvas always stays at full `DPR`.
- Auto starts at 85% on large high-density touch screens and `qualTick` (from `frame`, play state only) steps down 15% at a time, to 50% at the lowest, when a 120-frame window averages 22% over the best frame time seen or has more than 10% late frames. It never steps back up by itself.

## Ninja scrolls

- Scrolls are switched off (`SCROLLS=false`, next to `SCRMAX`): the owner found them clutter. With the flag off nobody starts with one, nothing drops or is given, the dock slots, keys, sandbox tab and help rows (`.scrh`) are gone, and the art bar is centred again. The code below is kept so the flag can bring them back.

- Section `ninja scrolls (두루마리)`: consumables in `P.scr` (ids, `SCRMAX` three; a new player starts with one random scroll; not saved). `SCRN` holds the four ninja scrolls (`smoke`, `sub`, `clone`, `mend`); any element id is also a scroll that calls `castUlt(id,1.2)` whether or not the element is owned. `scrDef(id)` gives character, name and colour.
- Drops (`scrDrops`, six at most, walked over to collect): `scrLoot` from `kindDeath` (bosses always, named foes 30%, others 3.5%), 3% from `breakProp`, one from every `evReward`. The sandbox has a Scrolls tab (`scr:<id>` gives one, replacing the oldest when full; `scrinf` toggles `G.infScr` so scrolls are not used up; `scrfill`, `scrclr`, `scrdrop`).
- Use: V (`inp.pV`) unrolls the first; `scrHit` (called first in `abarHit`) uses the clicked or tapped one. `scrUse` starts `scrCast` (0.85 s, fires at 0.4 s through `scrFire`, i-frames and slow motion). `scrRender` draws the unrolling scroll as a camera-facing plane with two rollers (`scrTex`, 512×256) and the dropped scrolls; `scrHUD` draws the inventory: on desktop three slots on the dock right of the art bar (`scrGeo` reads `abarGeo`, which shifts the bar left to make room; empty slots are shown dashed), on touch a column on the left edge. Z, X and C (`inp.scrK`) unroll slots one to three; V still unrolls the first.
- Substitution sets `P.subst` (20 s); `strikePlayer` calls `scrSubst(src)` first, which leaves log debris, moves the hunter behind the attacker and hits it.

## Tempo (anti-spam) pass

- Blood economy: a light cut that lands gives 1.2, a finisher 4, a charged thrust 7 (12 when precise), a kill 2.5 (1 when an art or status did it), an execution 9, a parry 20, a perfect dodge 18. Forms give no blood. Style rank adds 8% per rank.
- Art rests: `ACD` (seconds per blood art; ultimates add 8) and forms 5/7/10 s by slot (`artCdOf`). `A.cd`/`A.cdM` hold time left and total by art id; `artCdSet`, `artResting` (refuses a cast), `artCdCut(t)` (parry and perfect dodge cut 1.5 s, an execution 1 s). `A.cool` also locks every art for 0.45 s after a form and 0.6 s after a release. Infinite blood in the sandbox turns rests off. `artBar` draws the shade and seconds.
- Commit armour: in `hitEnemy`, a non-boss foe in the last 0.22 s of its wind-up (the white ring) is not flinched by hits without `gb`, `crit`, `col` or `brk` (finishers, dash attacks and interrupting weapons set `brk` in `doHit`); it shows `버팀 · HOLDS`.
- Measured with bots against a nine-foe pack at tier 5: mashing with no defence takes about 140 damage; parrying on the cue takes about 20; a masher gets about three forms in 12 s (was one every 1.4 s), a parrying player about five.

## Placement

- Back strike (`doHit`): a melee cut on a foe whose `facing` points more than 2 rad away from the hunter (2.3 for bosses; not airborne, frozen or a dummy) does 40% more, counts as `gb` and `brk` (so it beats guards and commit armour), gives 1.5 blood and shows `배후 · BACK`. Foes face the hunter while chasing, so the back is only open once they commit, recover or are dazed.
- Herding: one swing through three or more foes gives 1.2 blood per foe past the second (`몰아베기 · HERDED`).
- `knockCheck(e,sp)` (from `updEnemy`, knock speed over 120, not bosses, `e.slamCd` between hits): into the map edge, a story obstacle (`blocked`) or a fight barrier it deals 8 + 4.5% of the speed, and over 240 it dazes for 1.1 s (`격돌 · WALL SLAM`); into another foe ahead of it both are hurt and the second is knocked on (`부딪힘 · COLLIDE`).

## Time art

- A tap of Time no longer freezes the fight: it sets `G.tslow` (`TSD` = 6 s). `tsF()` is the speed factor for enemies, hostile shots and timers (eases from 1 to 0.18 over 0.9 s, back up over the last 0.7 s); `update` multiplies it into `dt`, advances the clock hand (`G.tsAng`) and plays ticks that slow with it. The clock face (ring, minute marks, Roman numerals, three hands with a trailing second hand) is drawn in `artsHUD`. The hunter runs on real time throughout.
- `clockFace(cx,cy,R,an,alpha,k,col,glow,dir,numerals)` draws the clock and is used three times in `artsHUD`: the blue slow-time clock, an amber one with hands spinning backward during the rewind (with fast ticks), and a small gold one round the hunter whenever `G.slow>0` (perfect dodge and other slow motion).
- Holding Time still rewinds, and the Cleave still holds time while it is aimed (`G.tstop`/`G.thold`), as does the Headsman's Breath talisman.

## Spectral blades, endless-mode foes, duel

- `blades` (`{kind:'chop'|'drop',x,y,a,L,t,life,hitT,col,glow,fn}`) are spectral ring-pommel swords (`spectGeo`, `mkBlade`, synced in `artsRender`, ticked in `artsTick`; `fn` fires once at `hitT`). The Cleave pushes a 780-unit `chop` that swings down along the line and `cleaveHit` lands the cut when it strikes; Blood Starfall drops a `drop` sword for every star. The name `bladeGeo` is taken by the weapon builder: do not reuse it.
- `blades` also carries other kinds, all drawn by `mkBlade`/`updBlade`: `fly` (a thrown sword passing through a point, Blood Legion), `moon` (a blood-moon sprite, `bmoonTex`; Blood Art and the vortex burst), `chain` (a link-textured strip from a fixed point to a foe `e`, `chainTex`; Blood Chain). A negative `t` delays an entry. The sword geometry has vertex colours (edge, spine, fuller, gold guard, wraps, ring pommel), so `col` is a tint (white for the Cleave).
- Blood Vortex draws a funnel (`vxF`, twelve `GEO.wave` layers with `swirlTex`, dark and additive alternating) while held and bursts into blood spikes. Blood Legion puts a blood shadow of the hunter at each foe (`shadowAt` moves a `ghostSnap` mesh). The Blood Art cuts every foe it passed through again 0.3 s later (visual only).
- Grand Arts each add a signature on top of their old effect, mostly through `fxCol(x,y,R,H,col,col2,life,flare,delay)`, which pushes a `column` blade (eight `swirlTex` layers; `flare` widens toward the top): fire a flame pillar and ring of flame shards, water a geyser with seven spouts, wind a whirl, bolt a thin shaft per strike, earth a ridge of tall spikes along the wall, venom a boiling whirl, moon a pale moon sprite (`pmoonTex`, `pale:true` with a `col` tint), wood a leaf column ringed with thorns, snow nine ice-lance `drop` blades. Columns are additive and stack eight layers, so keep their colours saturated and dark or the centre blows out to white.
- Endless mode (`nextRoom`): room budget 3.2 + 1.25 per room, at most 6 foes on the field, health x1.75 (bosses x1.35) and damage x1.2 on top of `setTier`. Foes spawned in the arena are `e.smart` (poise x1.4): `smartTick` (from `updEnemy`) gives every wind-up its own length (x0.85 to 1.4), a 45% hop off the line when the hunter starts a swing at them (2.4 to 3.8 s between hops), and a walk round to the hunter's back for melee types (`FLANK`).
- Duel (`G.duel`, section `duel (결투)`): menu button `#duelB` opens `#duel` (difficulty slider 1 to 10, rival element), then the element and weapon pickers, then `duelStart(k,D,el)`. The rival is enemy type `rival` (own rig branch in `buildEnemy`: a dark hunter with element-coloured sash, pose and telegraphs of the noble), flagged `e.boss`, with `e.rv`. `AI.rival` chooses dash chains (parryable), three flying cuts, or an element blast on a crest (purple, dodge only); it reads the hunter's swings and forms and rolls away (`rv.inv`) or guards (`rv.guard`) through `rivalDefend`, called first in `hitEnemy`. Difficulty scales health (340 + 56 per level), damage, wind-up speed, chain length and reaction chances. `duelTick` starts the next rival one level higher 3.4 s after a win; dying keeps the settings for the retry (`G.duelRe`). Every art is allowed in duels for now.

## Foe roles

- Section `foe roles (역할)`: four kinds that change what a pack can do. `shield` (base `guard`): `roleSteer` walks him between the hunter and the pack, `rolePost` limits his turn to 2.3 rad/s while chasing, and while `shieldUp(e)` every foe within 175 units on his far side gets `e.cover` (set each frame in `rolesTick`); `hitEnemy` quarters covered damage unless the hit is `gb`, `crit`, `col` or a dot, so back strikes, heavies and wall slams get through. `mender` and `caller` (base `mudang`) never attack: `ROLEAI[kind]` replaces the base AI while they are in `chase`. The mender stands 66 units behind an ally (at least 210 from the hunter), picks the most wounded foe within 360 and heals 16% after a one-second thread; the caller keeps 300 to 440 away and raises two half-health gangshi (`o.summ`) after a 1.3 s channel, four alive at most. Any hit that takes them out of `chase` breaks the thread or channel. `volley` (base `archer`) marks the hunter's position every 3.6 to 4.8 s (`volleys`); 0.9 s later arrows land there for 12, dodge only.
- `rolesHUD` (from `kindHUD2`) draws the shield arc, cover rings and tethers, the mending thread and the volley mark. `packRoles(list,tier)` makes sure generated packs of four or more carry a role from tier 3 (two from tier 7 in packs of six); it is applied in `packTypes` and the arena queue. Authored chapter waves are unchanged. Sandbox: the four are in the foe list, and practice has a `roles` pool.

## Trade places

- Section `trade places (환위)`: `tradeCast` (E, or Z, through `inp.pZ`; the Blood Art is on Shift only since the owner moved E here, or a click on its dock slot via `tradeHit`) swaps the hunter with `tradeTarget()` (the foe within 130 units of the cursor, else `pickTarget` along the facing; 560 range). Costs `TRADE.cost` 15 blood, rests `TRADE.cd` 6 s in `A.cd.trade`. The foe keeps its facing, so its back is to the hunter; non-bosses go to `recover` for 0.75 s; hostile shots within 260 units of the old spot turn friendly. It is not in `curArts()` because number keys 1 to 0 are full; `tradeHUD` draws its slot right of the art bar (`abarGeo` shifts the bar left by one slot) and rings the foe that would be swapped. Z belongs to scrolls again if `SCROLLS` is turned back on.

## Earned elements: Light and Darkness

- Section `earned elements`: `light` (광) and `dark` (암) are in `EK`, but `RARE` marks them and `EKC()` (choosable elements) is what the start picker, reward cards, duel rival, story start and scroll pool use. They do not count toward `EMAX`. The sandbox gear tab still lists them.
- Light: `lightHit` builds `e.glare`; the third sets `e.blind` (3.2 s, bosses 1.6), and `strikePlayer` returns early for a blinded attacker ('헛침 · IT MISSES'). `lightParry` (parry while Light is current), `lightBurst` (finisher), `rareArtEnd` (Blood Art at III), `castBeam` (Grand Art: a line, `beam` blade), `lightUlt`, `FORMS.light` (`l1` Flash Cut, `l2` Sun Wheel, `l3` Pillar of Light).
- Darkness: `darkHit` adds `e.shade` (up to 4) and heals and gives blood; `rareDeath` (from `kindDeath`) calls `shadeStrike`, which raises a dark copy of the hunter (`shadowAt` with a colour) to cut the nearest foe, two generations at most (`e.shGen`). `darkBurst`, `castAbyss` (Grand Art: `abyss` pools that pull, drain and shade; drawn in `rareRender` with `inkTex`), `darkUlt` (sets `G.ecl` for the screen dimming in `rareHUD`), `FORMS.dark` (`k1` Ink Line, `k2` Shadow Step, `k3` Three Shades).
- Art direction: Light is cut gold leaf (kirikane lines, asanoha hemp-leaf stars, a sun wheel 일륜: `sunTex`, `beamTex`, `JPAINT.light`, crest 光); Darkness is sumi ink (dry-brush kasure streaks, an ensō, spatter, an eclipsed sun: `inkTex`, `eclTex`, `JPAINT.dark`, crest 闇). New `moon` blade flags: `sun`, `ecl` (normal blending so the black disc shows).
- Earning them (endless only; `rareTrials` from `roomCleared`, `rareRoom` from `nextRoom`): Light when a boss room is cleared with `G.roomHits` of two or fewer (counted where `strikePlayer` applies damage); Darkness by taking the Cursed Room card (`G.offerExtra`, offered after room 2 of each night), which halves health, sets `G.curseNext`, then `G.curse` for the next room (health x1.45, damage x1.2, `P.noHeal` stops `heal`). Earning one again raises its level. `rareHUD` shows the trial line.
- Endless rewards: a room offers three talismans and one pick, with no element; a boss offers four cards (one element) and two picks.

## Weapon combo routes

- Section `weapon combo routes (연계)`: `ROUTES[weaponId]` holds three routes per weapon, each `{seq, atk}`. `seq` is a string of tokens: `a` attack, `w` a pause of 0.2 s or more, `d` dash, `p` parry (for example `aawa`, `aadaa`, `apa`). `P.seq` is the chain so far; `seqPush('d'|'p')` is called from `tryDodge`/`tryParry`, and `comboStep(kind)` (first thing `startAttack` tries for `light` and `dash`) appends `w`/`a`, returns the finisher when a route completes, a link attack (`LINK_D`, `LINK_P`, `LINK_W`) while the chain is still a prefix of some route, or null for the ordinary five-step chain (the chain is then marked dead with `'x'` until it resets). `comboTick` lets `P.seq` lapse after one second of idling.
- Finishers are built with `RF(name, pose, overrides)`: ordinary attack entries (`fin`, `int`, `multi`, `slam`, `launch`...) plus `pose`, drawn by `comboPose` (`flurry`, `thrust`, `chop`, `flip`, `drag`, `pivot`, `cross`), and an optional `fx(p)` run on the first hit. A parry that actually deflected a blow within 1.4 s (`P.parryOk`) makes the finisher a critical hit for 1.5 times the damage. A parry used as a route step can be cancelled into the attack after 0.16 s and does not add parry fatigue.
- Inside a live chain the dash and the parry are different moves. The dash is a step (`P.stepD`): 0.17 s, 10 stamina, 0.22 s of i-frames, attack possible from 0.09 s, and with no movement held it goes round the target (alternating sides, `P.stepS`); it has its own slide pose. The parry is a guard cut (`P.gcut`): the window is at least 0.24 s and at 0.07 s it lands `GCUT` (a light cut) through `doHit`; it has a backhand swing pose. Outside a chain both are the ordinary roll and guard.
- Each weapon also has a fourth, signature route (`sig`, gold in the HUD) with both a dash and a parry, ending in a two-stage finisher: the first attack has `next`, which the attack state starts 30% into its recovery.
- `routeHUD` lists the weapon's routes under the combo counter, lit as far as the chain has gone; `routeText(id)` puts them on the weapon cards. The hold branches (launch, whirlwind, great moonfall) and the charged thrust end a route.
- The Cleave's blade is a katana (`katanaGeo`, hand-built with vertex colours; `kat:true` on the `chop` blade): it sweeps flat through 1.7 rad with three afterimages and comes to rest on the line when the cut lands.

## Whiffs

- `whiffCheck(p,a)` runs once per attack when its last hit has gone out (`P.wChk`): if nothing was cut (`P.atkHit`, set in `doHit`) and a foe is within 240 units, `P.whiff` is set. In a duel a cut the rival rolled out of (`P.evaded`, set in `rivalDefend`) also counts. The guard cut never whiffs, and swinging with no foe near is free.
- A whiffed attack recovers in `a.r*1.4+.05` (1.6 for finishers and thrusts) instead of `a.r`; during the first 55% of that the dodge, parry, arts and the next attack are locked out, hold branches are off, and the combo route dies. Measured: a light cut takes 0.35 s on a hit and 0.48 s on a whiff.
- Foes punish it: non-boss foes within 210 in `chase` have their attack timer cut to 0.15 s (65% chance for smart endless foes, 35% otherwise); the duel rival sets `rv.pun` (0.3 s at difficulty 1 down to 0.1 s at 10; chance 40% to 100%) and `AI.rival` then goes straight into a short-wind-up dash ('응징 · PUNISH'). Measured punish rate: 4 of 14 at difficulty 2, 11 of 14 at 6, 14 of 14 at 10.

## Catch-up pass: story parity, lessons, duel depth

- Story and open world: `nextWave` and `startPack` run `packRoles` on their queue, so authored chapter waves of four or more carry a foe role from tier 3. `e.smart` is also set in story mode from tier 3 (the 1.4 poise bonus stays arena-only). Light is granted when a story boss fight (`st.boss`) or a roadside altar is cleared with `G.roomHits` of two or fewer (reset in `startFight`/`startPack`); Darkness when the roadside duelist is beaten. `rareGrant(k, why)` takes the banner's opening words; `rareHUD` shows the trial line in story mode too.
- Talismans replacing the scrolls: Smoke Veil (`P.rSmoke`, `smokeVeil` from `perfect`), Substitution (`P.rSub`: `relicTick` re-arms `P.subst` 25 s after it is used), Shadow Clones (`P.rClone`, three legion strikes after `doExec`), Mending (`P.rMend`, heal 3 on a parry that turns a blow).
- Lessons (sandbox, Practice tab): `LESSONS` is eleven entries `{k, n, t, foes, d(), freeze, wall}`; `lessonEv(k)` is called where the thing happens (`parry`, `pdodge`, `back`, `slam`, `route`, `sig`, `trade`, `mender`, `volley`, `art`, `exec`) and the running lesson counts its own. `lessonStart(i)`, `lessonSpawn`, `lessonTick` (from `sbxTick`: refills health, respawns foes, advances 1.5 s after a lesson is done), `lessonHUD` (from `kindHUD2`), `lessonEnd`. Blood is infinite and frozen-AI lessons give foes six times the health.
- Duel is best of three: `G.duel.pw`/`rw` count rounds, `duelRoundLost()` (first thing `die` tries) revives the hunter and respawns the same rival (`d.keep`, `d.el`, `d.nm`) unless it was the second loss; two round wins set `d.won`, raise the difficulty and start a new match. `duelPips` draws the score. The rival has two more moves through `rivalPick`: `string` (two to four melee cuts via `rivalString`, with held beats before some) and a trade of places followed by a dash (difficulty 4 and up). `duelHab(k)` counts the hunter's parries, dodges and whiffs per round: three parries make it delay dashes and favour its unblockable art (and may make a string's last cut unblockable), six dodges add a cut to strings and make them likelier, three whiffs raise its punish chance; it says so once with '간파'.
- Key labels: `KL(code)` gives the letter printed on the player's keyboard through `navigator.keyboard.getLayoutMap()` (Chromium only; falls back to QWERTY). `keyFix` rewrites `#kMove` and `#kSwap` in the help; the lessons and the trade slot use `KL`.
- Effects: `castUlt` adds two columns at the hunter in the element's `dim` and `hex` colours, `startForm` a small one, and `fCut` a flare for full-circle cuts. Fire and Venom Grand Art columns use darker colours so the centre no longer clips to white.

## Sandbox notes

- The sandbox panel is tabbed (`sbxTab`: map, foe, prac, rule, gear, scr, rel; `tab:` actions in `sbxAct`). Only `.spage` scrolls, and only on short screens.
- `G.sandbox` marks sandbox play; `toMenu` clears it. It runs on top of the other modes: `sbxGo` switches the map while keeping the player (`a0`–`a2` arena stages, `c0`–`c4` chapter maps with `S.step=999` so no script runs, `ow` open world with no main quest).
- `G.god`, `G.infBlood`, `G.freezeAI` and `G.tsc` (game speed) are read in `update`/`frame`/`sbxTick`. `die()` revives instantly in the sandbox, and `owSave` never writes from it.

## Conventions

- Game space is 2D: `x,y` in a 1100×800 arena. In three.js, game `y` maps to world `z`; height is world `y`.
- Angles are radians in game space. Models face +x; body yaw is `rotation.y = -facing`.
- Logic and rendering are separate: logic never touches meshes. `sync(map, list, create, update)` keeps meshes in step with the logic arrays (`enemies`, `shots`, `rings`, `slashes`, `G.zones`).
- Time: `update(rdt)` gets real dt. Enemies run on `dt = rdt * (G.slow>0 ? .22 : 1)`; the player runs on real dt. `G.stop` is hit-stop (logic frozen, still rendering). Animation uses `adt`/`AT`.
- Every enemy attack resolves through `strikePlayer(src, dmg, {unblock, proj, ang})`, which handles parry, i-frames, perfect dodge and damage. Every hit on an enemy goes through `hitEnemy(e, dmg, ang, opts)`.
- Telegraph colour is a rule: red = parryable, purple (`e.unb`) = dodge only. The white ring closing on the enemy marks the hit frame.
- Adding an enemy type means: an `ET` entry, `AI.<type>`, a branch in `buildEnemy`, `POSE.<type>`, its telegraph decals in `buildEnemy`/`updEnemyM`, and the spawn pool in `nextRoom`.
- Bosses are types `boss`, `boss2`, `boss3` with `e.boss = true`; they are immune to launch and freeze and use posture (three parries) instead of stagger.
- Korean text pairs hangul with English (`'낙월 · MOONFALL'`). Keep new names in that form.

## Testing

There is no unit-test suite. `tools/smoke.js` loads the game in headless Chrome with software WebGL,
starts a run, feeds random input and reports any page errors. It needs Playwright and a Chrome binary:

```sh
npm i playwright
CHROME=/usr/bin/google-chrome node tools/smoke.js
```

The page exposes `window.__hw = {G, P, enemies, inp, keys}` for scripting scenarios
(set `P.hp`, push enemy types onto `G.queue`, set `inp.pA = true`, and so on).
Software rendering runs slower than real time, so drive tests by game state, not wall-clock timing.

## Known gaps

- Balance, timing windows and mobile frame rate have only been checked by scripted and random input, never by hand.
- Draw calls reach about 300 with a boss and a crowd; the ink outlines roughly double character draw calls.
- The three arena stages share geometry; only floor texture, lighting and weather differ.
- Story maps are flat. Buildings between the camera and a fighter are dithered away (`SEE_*`), but NPCs and shrines can still be hidden.
- No saved meta-progression; only the best score is kept in `localStorage`.
