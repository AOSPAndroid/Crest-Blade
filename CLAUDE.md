# Working on Crest Blade (원소검객)

The game was called Hyeolwol: Blood Moon. Storage keys (`hyeolwol_*`) and the test hook `window.__hw` keep the old prefix on purpose so saves survive; 혈월 / the blood moon is still the story's red moon.

Single-file browser game: everything lives in `index.html` (about 2,600 long lines, one IIFE).
No build, no dependencies beyond the vendored `three.min.js` (r128, global `THREE`, aliased `T`).
Fonts come from Google Fonts (Gowun Batang, Nanum Brush Script, and Yuji Boku for brushed hanja such as 斬 and seal characters) with serif fallbacks. Nanum Brush Script has no hanja, so hanja drawn in it fall back to a plain serif.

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
- Sweep: `storyPhys` walks the hunter's path from last frame's spot (`P._sx`/`_sy`) to the new one and stops him at the first point that touches an obstacle, so dashes, forms and arts cannot carry him through a wall (the Lightning and Light first forms used to cross the zone-control outer wall). Moves over 420 units in a frame count as teleports and only their landing spot is checked; code that teleports the hunter on purpose (respawn, chapter start, revive) sets `_sx` to undefined. In zone control he is also kept 92 units inside the map edge.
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
- Prop kinds live in `PKIND` (`r`, debris colour `col`, count `n`, size `s`, `clay` for the pottery sound, optional `brk(o,ang)` run when it breaks) and are picked from `PPOOL`. Jar, crate and barrel are built in `mkProp`; the rest have a builder in `PX` (materials in `pxm()`): onggi jar, rice sacks, paper lantern (sparks), folding screen, straw training post, hand cart, war drum (its boom interrupts foes within 120) and powder keg (a blast 0.12 s later: 42 damage within 96, guard-breaking, sets off nearby props; it does not hurt the hunter).
- `debris` is drawn with one `InstancedMesh`; `scars` (crater, scorch, gash) are ground decals that fade; `twisters`, `booms` are short-lived effects. All are plain arrays synced to meshes in `artsRender`.
- The ideas came from Small Magic (Patch licence, cannot leave Patch): never copy its code or assets into this repo.

## Weapons, elements, enemy kinds

- Weapons: `WPN` (multipliers `range`, `dmg`, `spd`, `arc`, `kb`; blade shape `L`, `w`, `cv`, shaft `sh`; flags `twin`, `gb`; hook `hitE(e,p)`). `doHit` copies the attack with the weapon applied; `setWeapon` rebuilds the player model. The choice is `WSEL` (saved in `localStorage`).
- Elements: `ELEM`/`EK`/`EDESC` hold all eight. Fire, water, wind and bolt live in `elemHit`/`elemBurst`/`artEnd`; earth, venom and moon in `elemHit2`/`elemBurst2`/`artEnd2`, reactions in `react2`, statuses (`e.venom`, `e.mark`, `e.quake`) tick in `elemTick`. Grand arts: `castWall`, `castMiasma`, `castCrescent`.
- Enemy kinds: an `ET` entry with `base` is a variant of that type (same model, AI and pose) with its own stats, `tint`, model scale `ms`, speed `sm` and one rule. `spawn` turns it into the base type with `e.kind` set; rules live in `kindInit`, `kindTick`, `kindDeath` and two lines in `hitEnemy`/`strikePlayer`. A wholly new type still needs the full list under Conventions.
- Wood is the eighth element, added after the others (`ELEM.wood`, `EK.push`): `woodHit`, `woodBurst`, `woodReact`, `castGrove`, `woodUlt`, `groves`.
- Chapters: `CH1457` and `CH1866` are spliced into `CHAPTERS` after it is defined, so chapter indices are 0–6.
- Combo display: `comboHUD` (also draws hit sparks). Hunter polish: `slashFx` (element flourish along a cut), the sash ribbon in `elemRender`, dust in `elemTick`.
- Weapon models: `bladeGeo(L,w,cv,bk)` extrudes the outline with a bevel so the edge reads as ground steel; `WPN[id].bk` picks the outline (`great` broad and two-edged, `leaf` spearhead, `glaive` crescent with a back spur, `sickle` hooked; none is the sabre). `sword()` builds the hilt (eight-sided wrapped grip, guard with a dark seat, capped pommel), `tassel()` the knot and threads, `weaponDeco` the per-weapon fittings (polearm shafts are cylinders with lacquer bands; the flail has chain links).
- Weapon picker: `wpnThumb(id)` renders the weapon's own model once (its own small scene and ortho camera, a 768×376 render target read back into a canvas with gamma applied, cached as a data URL in `WTH`). `pickWeapon` builds `.wcard` buttons: picture, name, reach/power/speed pips, description, routes; the current weapon carries a 現 seal.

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
- Stamina: swings cost it (`startAttack`: light 3.6, dash attack 7, finisher, slam or launch 8, charged thrust 12, each times 0.75 + 0.25 x weapon damage), a swing that cuts something gives 2.4 back, and spending delays the refill (0.36 s after a swing, 0.7 after a roll; refill 27 a second). At zero the hunter is winded (`p.wind`, 1.6 s, 1.2 after a roll): no refill, 18% slower on foot, and swings started winded or with under half their cost are `p.tired` (26% slower, 25% weaker). The bar flashes red. Before this, swings were free and stamina never ran out. Measured: mashing at air winds the hunter after about 8 s, mashing on a dummy after about 22 s, and cutting half the time never does (75 left after 25 s). Arts pay stamina with their blood: `spend(n)` takes 0.4 stamina per point of blood (`stSpend`), so a form costs 9 to 16, a Grand Art 12, Trade Places 6, and held arts drain as they run (rewind 8 a second, vortex about 9); the Blood Art costs 16. A winded hunter cannot start an art, the Blood Art or a trade (`windedNo`). Executions cost none.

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

## Foe deaths

- Section `foe deaths (참살)`: a foe killed by a cut (not a boss, bat or ghost, not airborne, not a damage-over-time kill: `e.dotKill` is set in `hitEnemy`) is sliced by `cutDeath(m,e)`: a slanted plane across the killing blow (`e.hitAng`) at 42 to 60% of its height; the original model keeps the half above it and a clone (`userData` stripped before `clone`, since `Object3D.copy` JSON-copies it) keeps the half below, each with private clipped material clones (`clipMats`: `clippingPlanes`, `clipShadows`, double-sided; `onBeforeCompile` copied by hand). `renderer.localClippingEnabled` is switched on at the first cut. `cutStep` slides the upper half down the cut and both halves apart, moving each plane with its half, and fades them from 0.7 s; `cutEnd` removes the clone at 1.25 s. The cut spills ink smoke, camellia petals (emblem `petal` in `emoTex`/`EMOK`) and an ink blot.
- Other deaths keep the topple but sink less and dissolve (`inkFade`: shared outline meshes hidden, own materials faded) with rising ink smoke.
- Animation time only advances on rendered frames: with the browser pane hidden, step frames by taking screenshots, and freeze with `G.stop` (animation runs on `adt`, which is 0 while `G.stop>0`).

## Zone control

- Section `zone control (점령전)`: menu button `#czB` opens `#czp` (team size 1 to 5, difficulty 1 to 10), then the element and weapon pickers, then `czStart(k,n,D)`. `G.cz = {n, D, zones, sc:[ours,theirs], goal (60 for one zone, 100 for three), rate, res (respawn queue), over, pHold}`. One zone at the centre for 1 v 1; three on the middle line (가 나 다) otherwise.
- Teams: team 1 is the hunter plus `allies`, bots kept out of `enemies` so none of the hunter's attacks, arts or statuses touch them (they are drawn by `syncEnemies`, which also walks `allies`, with their red telegraph ring hidden). Team 2 are bots in `enemies` (type `rival`, `e.cz`, `boss` false so they flinch, stagger and can be executed). `czMake(team,i)` builds either from `spawn('rival')` with a random weapon (`RWPN`) and element, 220 + 30 x difficulty health.
- `czBot(e,dt,ally)` runs both teams (from `AI.rival` for foes, from `czTick` for allies): pick a zone (`czPickZone`: not ours, threatened, then its preferred one), fight the nearest opponent near it or in it, cut in strings with `czCut`. A blow on the hunter goes through `strikePlayer` (parry and dodge as usual, red), on an ally through `czHurt` (poise and flinch like a foe), on a foe through `hitEnemy` with `o.ally` (no blood, healing or score for the hunter). Foe bots read the hunter's swings and roll away now and then (`rivalDefend` then lets the cut pass).
- Capture: a zone with only one side inside moves its `p` toward that side at 0.2 per second per fighter (three at most), is owned at plus or minus one and lost when it crosses zero; contested zones hold. Each owned zone scores `rate` per second, each fall gives the other side 2. Fallen bots respawn at their base after 4.5 s; the hunter falls as usual (`dieNow` calls `czPlayerOut`), is carried to the base and rises after 4 s. The winner gets the final-blow overlay (勝 or 敗), then `czResult` shows the result on the defeat screen; Rise Again replays with the same settings (`G.czRe`).
- `czHUD` (from `drawHUD`) draws the zone rings, capture arcs and letters, team rings and bars over bots, the score bars with a pip per zone and the respawn count; `czRender` tints a ground disc per zone. Measured with the hunter idle in 3 v 3: our two allies lose to their three; with a scripted hunter that parries every wind-up, ours win 3 v 3 at difficulty 6 in about 45 s.
- The court: a zone-control match runs on a story-engine map (`czMapData`, 2600×1700, built by `czWorld` like the sandbox village: `G.mode==='story'`, `S.step=999`): a fort wall, a walled base at each end with three gates, four walled compounds that make the corridors, a central keep with four gates around zone 나, and gated screens beside 가 and 다. `dieNow` checks `G.cz` before the story death. Goals are 90 (one zone) and 180 (three).
- Bot paths: `czNavBuild` makes a 40-unit grid of walkable cells with one mask per team (nobody walks into the other base); `czField` is a breadth-first field per goal cell, cached; `czGo(e,x,y,sp,dt)` walks straight when `czLos` is clear and down the field otherwise. Bots only target and cut what they can see, never a fighter inside its own base, and re-pick a target every 0.16 s. Below 30% health a bot runs to its spring (`e.ret`) and returns at 90%.
- Bases (`czBases`, `czBaseTick` after `storyTick` so the prompt survives): the weapon rack opens the weapon picker through `iaGate` (state `czw` while it is open); the spring mends 18% a second within 92 units; the enemy base burns the hunter for 14 a second.
- Tally: `G.cz.rows[team][slot]` holds one row per fighter (name, element and weapon are kept across respawns; `czRow`), with damage dealt and taken, felled, falls, captures and seconds in zones. `czDmg(row,d,target)` is called from `hitEnemy` (`o.by` is the ally's row, none means the hunter), `strikePlayer` and `czHurt`; zones keep `h` (seconds held per side) and `caps`. `czResult` fills the `#czr` overlay: score, a held bar per zone, the table with team totals, a 首 seal for the most valuable fighter, and Play Again (same element and settings), Change Setup, Main Menu.
- Zone art: each zone is one shader disc (`CZF`: dry-brushed ink pool, the painted lotus emblem `czEmblem` with the zone's letter, owner wash, capture ring that fills clockwise for blue and the other way for red, gold flicker when contested) plus four poles whose pennants rise and take the side's colour as it captures. A capture throws a column in the side's colour. Bases get a brushed 靑 or 紅 (`czBaseTex`), a rack and a spring. `czHUD` adds edge markers for off-screen zones and puts zones and allies on the minimap.
- Maps: `CZMAPS` lists three (`court` walls and corridors, `isles` a 340-wide river with a zone island at three points (bridges 150 and 180 wide to either bank) and two broad land crossings between them, so the water is only a moat round each zone, `hill` open ground with a broad stepped hill and terraces), each a function returning chapter data plus `cz:{zones:[[x,y,r]x3], ter}`; `czBase` adds the same walled base to each. `czWorld(id)` builds one (random when no id) and sets `czCur`; `czStart(k,n,D,mapId)`; the setup panel has `#czM`. The nav grid treats water as closed, so bots use the bridges; the hunter can swim.
- Match flow: `G.cz.pre` is a 3.4 s countdown (bots hold, nothing scores, `개전` on zero). `czFeed` keeps the last five events (who felled whom, zone taken) drawn top left by `czHUD`. Bots cast an element art every 11 to 16 s (`e.artC`, `czArt`): a crest and a closing ring mark the spot, then it erupts within 100 units (dodge only for the hunter, 13 + 1.8 x difficulty). High ground: striking a foe standing 10 or more units lower does 15% more, for the hunter (`고지 · HIGH GROUND`, in `hitEnemy`) and for bots (`czCut`).
- Bot sense: `czPlan(team)` runs once a second per side and gives each fighter a job zone (`e.job`): zones not ours and ours under attack are worth most, each wants one more fighter than the foes near it, the nearest free fighter takes each job, and the hunter counts only for a zone he is standing in, so allies cover the others (counting him for a zone he was merely near made his side lose the Court on zone time). In a fight a bot prefers wounded targets, stays inside a zone it is taking instead of chasing out of it, falls back to a teammate for 1.6 s when outnumbered by two and hurt (`e.fb`), steps out of an opponent's art circle (chance 30% to 95% by difficulty), turns a cut it is facing now and then (`막음 · BLOCKED`, a quarter damage, 8% to 38%), and strikes sooner at a foe in recovery or a hunter who whiffed. Half of the bots run for the spring at 26% health; it mends them 12% a second.
- Length: goals are 270 (one zone, 1 a second) and 340 (three zones, 0.5 a second each); after ten minutes (`limit`) whoever leads wins, and a tie plays on. The HUD shows the clock. A fall scores 4 for the other side and the fallen return after 6 s. `czAuto` is a test pilot for the hunter (`G.cz.auto` = parry skill 0 to 1): it walks the paths to a zone that is not ours, fights what comes near it or onto its zone, parries red wind-ups, leaves art circles and uses the spring. Measured 3 v 3 at difficulty 5 with the pilot at 0.6: Court 289 to 340 and a second run led 286 to 153 at five minutes, Isles 295 to 342, Hill 301 to 337 at 7.8 minutes; matches ran 6.5 to 7.7 minutes. Re-measure this way after changing bot or scoring numbers.
- Width: lanes are kept wide enough to fight in. On the Court the compounds are 180 wide so the side corridors are about 200, the middle lane 320, gates 160 to 200; the Isles bridges are 140 and 170 wide. Keep any new corridor at 180 or more.
- Swimming bots: the nav grid marks water cells (`wet`) and `czField` is a bucketed shortest path where water costs five steps, so bots take a bridge when one is near and swim when it is clearly shorter. `czGo` only walks a straight line through water when already swimming (`czWet`). A swimming bot (`e.swim`, eased `e.swimK` sinks the model in `updEnemyM`) moves at 55% speed, cannot attack or cast, and neither targets nor is targeted by bots; `storyPhys` no longer pushes zone-control foes out of water.
- Difficulty: allies play one level below the chosen difficulty (health, damage, timing). Foes use a steeper curve (`k = 0.05 + 1.15 (D-1)/9`, capped at 1.2; with 0.1 + 1.3 the pilot's side lost the Hill 107 to 348 in 4.6 minutes, which was too much) for wind-up length, string length, rolls and reactions; a cut on the hunter does 9 + 1.7 D, an art 16 + 2.5 D; foes facing the hunter turn a plain cut now and then (3% + 30% by level, a third of the damage; guard-breaking, critical and back hits always land) and lean toward the hunter as a target. Measured before the steeper curve, 3 v 3 at difficulty 5 with the pilot at 0.6: Isles 277 to 340 and Court 220 to 283 at 5.7 minutes, both to the foes, the pilot felled once.
- Swim depth: the hunter sinks 10.5 units with the body pitched 1.02 rad about the feet, which leaves hat, head and shoulders above the surface (at 19 and 1.2 rad the whole figure was under water); a dive goes 30 deeper. Bots stand upright and sink 21.
- Bot skill (the hunter's toolkit): `czReact` (first thing in `czBot`) reads the blow coming for the bot (a bot's wind-up aimed at it, tagged by `e.wid`, or the hunter's swing in its arc) and answers it once: a roll (`czRoll`: a push, 0.34 s of i-frames in `r.inv`, afterimages) or a parry (`czParryOn`: `r.guard` 0.3 s, a white glint). Every level rolls and parries often (roll 40% + 25% x level, parry chance after that up to 89%); what level changes is how readable it is: low levels react early and at a steady 0.3 s before the hit and roll straight back, high levels react late at a random moment and roll to the side. A roll inside the last 0.12 s is a perfect dodge (only 25% of those count at level 1, all at 10): `e.focus` 1.25 s (a gold clock round the bot in `czHUD`, gold afterimages, 40% faster, wind-ups 40% shorter, cuts 30% harder) and the fighter it dodged is slowed (`e.slowT`, 0.4 speed). A parried bot cut (`czParried`, in `czCut`) staggers and slows the attacker; a parried hunter cut goes through `rivalDefend` to `czRiposte` (he reels, the bot cuts back for 1.4 times). Bots also dash in to close distance (160 to 340 units) and dash out when they fall back. `ghostSnap` takes an optional root model, so any model can leave afterimages. Allies are not slowed by the hunter's own perfect-dodge slow motion (`czTick` gets an unslowed dt for them). Measured at difficulty 6 over 65 s: 15 rolls, 5 perfect dodges, 9 parries; at difficulty 5 with the pilot the matches split, Court lost 192 to 340, Hill won 340 to 276.

## Touch controls

- Landscape phones (last `.tb` media block, `touch layout, second pass`): ATTACK 96 px with DODGE, the Blood Art and PARRY on an inner arc, and ARTS, TRADE (`#bT`, sets `inp.pZ`), SWAP, the pick button and the interact button on an outer arc. Presses vibrate 8 ms; `hap(ms)` also buzzes on a parry (`clang`) and when a blow takes health.
- `touchAimHUD` (after `czHUD`) rings the foe an attack will turn to (`nearest(420)`) on touch.
- Zone control on touch: the score bars sit at the bottom between the thumbs (the art bar owns the top), and off-screen zones are shown as pips on a ring round the hunter instead of at the screen edge, which the buttons cover.
- Lock-on: a tap on a foe (on the pad side when it misses every button, or a short tap on the stick side) sets `inp.lock` through `lockAt`; tapping it again lets go. `lockFoe()` drops it when the foe dies or is over 900 away; `aimFoe(R)` (used by `aimAng`/`aimPt`) prefers it, and `updPlayer` takes it as `p.tgt` within 300. `touchAimHUD` rings the attack's target (red with a marker over the head when locked).
- Drag to aim: pressing ARTS (`bS`) or an art-bar slot starts `inp.drag` (`dragStart`, `barDown`); while the art is held the finger aims instead of sliding to other buttons. `dragV()` gives direction and reach (full at about 128 px); `aimAng` and `aimPt` use it first (snapping to a foe within 70 of the point, clamped to the map), and `touchAimHUD` draws the stick, a dashed line and the landing ring.
- Button state: `tbTick` (from `drawHUD`) sets `--cd` (a dark conic sweep for the rest), `data-s` (seconds) and `.no` (dimmed: cannot pay blood, winded, or short of stamina for a roll) on ARTS, TRADE and DODGE, and tints ARTS with the selected art's colour.
- Size: the buttons sit in `#tbw`, scaled from the bottom right by `--tk` (`TBS` Small 0.86, Medium 1, Large 1.14; pause menu `#pTb`, touch only, `hyeolwol_tbs`). `padHit` reads the scaled rectangles.
- Off-screen zone pips round the hunter are drawn at 62% size, 76 by 56 units out, without distance labels, so they stay clear of the outer button arc.
- Checked only in a 760 x 360 emulated viewport with synthetic pointer events, never on a phone.

## Ground height

- Section `ground height (층)`: `TER` is a list of stepped platforms `{x0,y0,x1,y1,h,band,n,inv}` (flat top, sloping to the ground over `band` units all round, drawn as `n` steps by `terBuild`; `soft` ones are earthen rises instead: rounded corners, a smoothstep slope, one displaced sheet in the theme's ground colour with vertex shading, stepping stones up each side and a few boulders; `inv` ones are not drawn and only lift things onto an island or bridge). `gh(x,y)` is the drawn ground height. Logic is still flat: nothing in movement, collision or AI knows about height, and slopes can be walked from any side.
- What follows the height: the player model is lifted right after `updPlayerM` (so ribbons, sash and afterimages follow), `terLift`/`terDrop` raise every other object placed directly in the scene for the length of one `postRender`, and `proj`, the camera (`camH`), the mouse aim plane, sparks and debris add `gh` themselves. Objects inside a parent group are not lifted: static scenery from the story kits stays at ground level (keep platforms inside `clear` circles), and instanced effects (gold leaf, snowflakes, grass) are not lifted yet.
- `TER` is reset in `setArena` and `buildStory`; only the zone-control maps set it so far.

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
- Unlocking: the first time either is earned, `rareUnlock` stores it in `localStorage` (`hyeolwol_rare`, read into `RUNL`) and from then on the start picker (`pickElem`, used by every mode) offers it as a starting element; until then it shows as a locked card (`lockCard`, `RHOW` says how to earn it). Bots and the duel rival still draw from `EKC()`.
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

## Weapon balance, mace, rival weapons, duel bar

- Iron Mace: range 1.08, damage 1.45, speed 0.8, arc 1.15, `gb`. Its shock (35% of the blow within 72 units) goes out once per swing, from the first foe struck (`p.maceT`). Every third blow dazes for 1.1 s; on a boss or rival it lands a `분쇄 · CRUSHED` hit for 25% more instead, and every third crush (`e.maceC`) adds one posture.
- Weapon balance was measured with a bot against a pinned, frozen boss at tier 5 (damage per second, 8 s): mashing, mashing three pinned bosses, and looping each of the weapon's four routes. After the pass: mash 63 to 83, three bosses 206 to 245 (mace 333), best route hwando 91, twin 104, glaive 90, greatsword 111, spear 99, flail 92, sickle 88, mace 115. Route finisher damage is levelled in one block (`route balance`, just before the characters banner) that scales `ROUTES[w][i].atk.dmg` and its `next`; change numbers there and re-measure. The first run after a page load reads low: discard it. Dazes lead to executions, so measure on a boss.
- Rival weapons: `RWPN[weaponId]` gives the duel rival `wind` (wind-up length), `dmg`, `reach` and `arc` of its string cuts, `cuts` (extra cuts per string) and an optional `hit(e)` rule run from `strikePlayer` when a dash or string blow actually takes health (sickle heals the rival 3.5%, mace drains 28 stamina). `duelSpawn` picks a weapon different from the last (`d.wp`, kept for the rounds of a match); the rival model is built from `WPN[wp]` with `sword` and `weaponDeco`; the banner and the overhead label name the weapon.
- In a duel the rival's health bar, name and posture pips are drawn above its head (first branch of the boss bar in `drawHUD`), kept below the round pips; other bosses keep the wide bar.

## Charging, gold leaf and ink, knockback

- Every secret art grows with the hold. `chargeOf(id)` gives 0 to 1 (1.2 s for most, 0.8 s for forms, the vortex's own 2.5 s); `chargeTick` (from `artHold`) rings and chimes once when full; `artsHUD` draws one gauge over the hunter for every held art except Time (with a white second bar for the Grand Art's road to the Ultimate). Forms no longer fire on the press: `artBegin` sets `A.fa` and `A.act`, `artRelease` spends the blood and calls `startForm` with `A.fpow` 0.85 to 1.35, which `fScale` multiplies in. The Cleave does 100 + 70 x charge (its aim time) and widens by 16 units; the vortex burst radius grows 130 to 200; the water Grand Art's closing burst grows with the stream; Starfall keeps its density as it grows (R 110 + 50c, 6 to 16 stars). Time stays as it was: a tap slows, a hold rewinds. Measured tap and full on five pinned foes at tier 5: Grand Art (fire) 207 and 500, Vortex 160 and 763, Cleave 208 and 510, Legion 147 and 380, Starfall 226 and 570, forms about 1.4 times.
- Section `light and darkness, second pass`: `foil` (cut gold leaf, one `InstancedMesh`, tumbling and glinting through per-instance colour) from `foilAt`/`foilLine`, spawned by the beam, light bursts, the ultimate, a light parry, a dazzle and light form cuts; `wisps` (sumi ink smoke sprites, normal blending, `wispTex`) from `wispAt`, spawned by abyss pools, darkness hits, bursts, shade strikes, the ultimate and dark form cuts. Both are ticked in `ldTick` (from `rareTick`) and drawn in `ldRender` (from `rareRender`). The beam also leaves a sun at its end and three gold shafts. Darkness crests are stamped in ink (`inkCrestTex`, `inkSignTex`, normal blending in `crestRender` and `crestMat`), and abyss pools carry a turning dry-brush ensō (`ensoTex`).
- Snow gets the same treatment (section `snow, second pass`): `flakes`, six-armed crystals painted in `flakeTex` on one `InstancedMesh`, drifting down, swaying, spinning and tilting so they glint (`flakeAt`, `flakeTick` from `ldTick`, `flakeRender` from `ldRender`). Spawned by the blizzard (a burst, then a steady fall over its area), the Snow ultimate, finisher bursts, freezes and Snow form cuts.
- Venom gets poison skulls (section `venom, second pass`): `skulls`, sprites of a sumi-e skull on bone-coloured washi with green embers in the sockets and a green hitodama (spirit flame) off the crown (`skullTex`), that pop, rise and sway (`skullAt`, `skullTick`, `skullRender`). From venom finisher bursts, the miasma (on cast and steadily from every cloud, so the Venom ultimate too), toxic blasts, poisoned foes dying (`rareDeath`) and Venom form cuts.
- Element emblems (section `element emblems`): `emoTex(k)` paints a small crest-like icon for fire (kaen flame tongues), water (a drop with seigaiha waves), wind (a kumo cloud scroll), bolt (Raijin's drum with a mitsudomoe), earth (a stone cut with kikkō lines), moon (a crescent over a kasumi mist bar), wood (a bamboo stalk with hanging leaves). `inkIcon(g,S,shape,ink,w,glow)` gives any shape an ink outline and glow. `emotes` are sprites with per-element motion in `EMOK` (flames rise and flicker, drops arc and fall, clouds orbit, drums flash and jitter, stones bounce, crescents drift, leaves flutter), from `emoteAt`, ticked in `emoteTick` and drawn in `emoteRender`. Swings, bursts and forms place them as described below; `emoteAt` (free-flying) remains for other uses.
- `swingMotes(p,a,R,k)` (first thing in `slashFx`) sets the element's emblems along the swing itself (`emoteArc`: three on a cut, five on a finisher, at the painted band on the blade's edge, appearing one after another over the swing's active time and fading with the cut). `emblemTex(k)` is `emoTex` for the seven, the snowflake, the skull, the sun wheel for Light and the ink 闇 for Darkness. Finisher bursts throw a ring of six outward (`emoteRing`) and form cuts put three (six on full circles) along their arc. The free-flying `emoteAt` motes are no longer used by swings.
- Knockback: plain light cuts push with 150 (was 110), the hunter is knocked with 430 (was 330); both kick up a foot skid of dust. Wall slams need a knock speed over 155 (was 120) so light cuts still do not slam. Measured: a light cut moves a foe about 35 units, a blow moves the hunter about 54.

## Ink style

- Section `ink style (묵풍)`: `strokes` are dry-brush slashes painted on the 2D HUD canvas over a foe (`inkStroke(x,y,ang,red,big)`, brush canvases from `brushCv(red)`, wiped in over 0.07 s): ink on heavy hits (crit, stagger or 40+ damage), ink with a red core on every kill. `inkTick` runs from `update` (real time), `inkHUD` from `comboHUD`.
- The final blow (`finaleCheck` from the kill in `hitEnemy`): the last foe of an endless room, any boss or the duel rival sets `G.fin` for 1.6 s: slow motion, hit-stop, letterbox bars, a red-cored stroke across the whole screen through the foe, a large brushed character (斬, 滅 for bosses, 勝 for the rival) and a red 劍 seal. The room clear waits for it (`G.clearT` only counts once `G.fin` is gone).
- `sealDraw(cx,cy,s,ch,rot,al)` draws a red hanko seal; the style rank is now a seal holding its hangul grade that stamps in large when the rank rises.

## Held guard, aimed Shadow Legion

- Held guard: keeping the parry held (K, right mouse, touch 막 button; `guardHeld()` reads `keys.KeyK||inp.hP`) past the parry window keeps the hunter in `parry` with `p.guard`: he turns toward the aim, drains 7 stamina a second and regenerates none. In `strikePlayer`, a parryable blow inside the facing cone that lands after the window costs 7 + 1.15 x damage in stamina ('방어 · BLOCKED', a shove, no blood, no posture, no art rest cut); if the stamina is short, the guard breaks ('방어 붕괴 · GUARD BROKEN': half damage, stamina to 0, `hurt`). Purple blows and damage over time ignore it. Releasing ends the guard and counts as a whiffed parry (`parryFat`) unless the parry landed.
- Shadow Legion (`ART2.legion`) is aimed like Starfall (`A.tgt` while held, `aimPt(430,40)`): 3 to 6 blood shades draw katana (`chop` blades with `kat:true`) across the aim point at crossing angles, each cut hitting foes within 36 units of its line for 13 + 6 per charge, guard-breaking but not critical. Measured at tier 5: 41 on one foe from a tap, 114 fully charged, 380 across a five-foe pack. The old self-aiming version is `legionAuto(c)`, used only by the Shadow Clones talisman.

## Rival as a mirror

- Section `the rival as a mirror` (difficulty gates in brackets). `rivalRiposte(e)` [5+], called when its guard turns a cut in `rivalDefend`: the hunter is put in `hurt` with no i-frames and the rival winds up one string cut with `e.rip` 1.6 (red, parryable; wind-up 0.52 to 0.40 s). Guard chance gets +12% from difficulty 6. String finisher [6+]: the last cut of a string of three or more does 1.45 times the damage with a wider slash and shows the weapon's first route name. `rivalCleaveStart`/`rivalCleave` [6+]: mode `cleave`, a 660-unit line drawn by `rivalHUD` (from `duelHUD`), tracking until the last 0.34 s, then a katana `chop` blade whose `fn` strikes the hunter within 44 units of the line (dodge only); rests `r.clv` 11 to 8 s. `rivalAwaken` [7+]: once, below 40% health: wind-ups 14% shorter, Cleave ready and likelier, a short roll, a crest and a shove.
- Measured at difficulty 8 with a bot (3 duels, 25 s each): 4 Cleaves, 2 ripostes, 3 of 3 awakenings.

## The hunter's fall

- `die()` no longer ends the run at once: it puts the hunter in state `down` (`P.down={t,dur:1.55,rise,done,thud,hold}`) and `downTick` (first thing in `updPlayer`) runs the collapse: reel (0 to 0.35 s), drop to the knees (to 0.9 s), fall forward (to 1.45 s, thud and dust at 1.3 s). Foes are not updated while he falls. When it ends, `dieNow()` does what `die` used to (story death, duel round or match, the defeat screen). If that leaves the hunter alive (a lost duel round), he rises over 0.75 s from the kneel ('재기 · RISE AGAIN') and is untouchable for 2.2 s more. The sandbox still revives instantly.
- The pose is the `p.down` branch in `updPlayerM` (`u.fallK` pitches the body). `P.down.hold=true` freezes the fall for looking at a pose.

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
