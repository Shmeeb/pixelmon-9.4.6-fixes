# Bug fixes for Pixelmon 9.4.6 (Minecraft 1.21.1, NeoForge)

These are Pixelmon bugs we've fixed on our server with mixins, written up as changes to your own code so you can take whatever is useful. There are 85, sorted by severity.

Every bug has its own folder:

- `README.md`: what players see, what causes it, how to fix it, and how we know about it
- `fix.patch`: the change
- `error.log`: the stack traces, for the 41 bugs that throw something we could save. The others mostly give a wrong result without logging anything, and their page says what we saw instead.

9.4.6 already fixed a lot of what used to be on this list: Life Orb recoil leaking between battles, statuses shared with the AI's battle copies, entry hazards with no target, Purifying Salt, the move menu hidden behind panels, and more. Thank you for those. They aren't repeated here.

## About the patches

- We don't have your source, so the patches are written against the 9.4.6 jar decompiled with Vineflower. Formatting, line numbers and some local names will differ from yours.
- All of them together compile against 9.4.6, and a dedicated server with all of them applied boots. We also ran AI battles on that server and on an unmodified one:

| | Unmodified 9.4.6 | With the patches |
|---|---|---|
| 60 single battles, mixed AIs (about 50 finished before we stopped) | 2 ended with a battle error | 1 (the first one under [Things we noticed](#things-we-noticed-while-writing-this)) |
| 20 double battles, Kingfisher against a random AI | 18 ended with a battle error | 0 |

- The fixes run on our server as mixins. The patches are the same fixes rewritten as source changes, so the patches themselves haven't been through live testing. The client ones have only been compiled.
- "Unmodified 9.4.6 server" means NeoForge 21.1.264 with only Pixelmon and a small test mod. "Reproduced" means we ran the broken case there and saw it fail, then saw it pass with the patch.
- Logs from our servers and players are from 9.4.3 to 9.4.5, and each one says which. We checked that the code behind them is still the same in 9.4.6.
- Players could abuse a few of these, mainly [the shop one](high/14-shop-sell/), so please keep this private until they're fixed.

Everything here is yours to use however you like.

## Critical

Stops the server or loses player data.

| # | Bug | Effect | Error |
|---|---|---|---|
| 1 | [A Pokémon that evolves during a battle crashes the server](critical/01-evolve-form/) | Server crash | [log](critical/01-evolve-form/error.log) |
| 2 | [The Dynamax ball animation crashes the server when its Pokémon is gone](critical/02-animation-entity/) | Server crash | [log](critical/02-animation-entity/error.log) |
| 3 | [A catch or knockout with two players on one side crashes the server](critical/03-ally-exp/) | Server crash | [log](critical/03-ally-exp/error.log) |
| 4 | [A raid that starts after a player has walked off crashes the server](critical/04-raid-start/) | Server crash | [log](critical/04-raid-start/error.log) |
| 5 | [A thrown Poké Ball that is unloaded and loaded again crashes the server](critical/05-ball-thrower/) | Server crash | [log](critical/05-ball-thrower/error.log) |
| 6 | [A catch that finishes after the thrower logs out crashes the server or loses the Pokémon](critical/06-offline-catch/) | Server crash, lost Pokémon | [log](critical/06-offline-catch/error.log) |
| 7 | [A player whose party failed to load crashes the server when they leave](critical/07-null-party/) | Server crash | [log](critical/07-null-party/error.log) |
| 8 | [A Pokémon with a palette or form that no longer exists kicks everyone who sees it](critical/08-missing-form/) | Kicks, crashes | [log](critical/08-missing-form/error.log) |
| 9 | [Using a scroll can stop a player from being saved at all](critical/09-scroll-save/) | Lost progress | [log](critical/09-scroll-save/error.log) |
| 10 | [Logging out and back in quickly loses Pokédex progress](critical/10-dex-relog/) | Lost progress |  |
| 11 | [A Pokémon is lost if its catcher logs out right after "You captured ...!"](critical/11-pending-capture/) | Lost Pokémon |  |
| 12 | [/poketake and /comptake delete the Pokémon when run from the console](critical/12-take-console/) | Lost Pokémon |  |
| 13 | [The Cloning Machine can lose Mew, the clone and the machine itself](critical/13-cloning-machine/) | Lost Pokémon and items | [log](critical/13-cloning-machine/error.log) |

## High

Ends battles, crashes or kicks players, can be abused, or affects everyone.

| # | Bug | Effect | Error |
|---|---|---|---|
| 14 | [The shop pays for items it never takes](high/14-shop-sell/) | Free money | [log](high/14-shop-sell/error.log) |
| 15 | [The species and item clauses never reject a team](high/15-clauses/) | Rule not enforced |  |
| 16 | [Surface Pokémon spawn in caves, and cave Pokémon don't spawn near the surface](high/16-heightmap/) | Wrong spawns everywhere |  |
| 17 | [The Flabébé line, Vivillon and Alcremie can't be shiny, and `palette:shiny` crashes on them](high/17-shiny-palette/) | Shinies impossible | [log](high/17-shiny-palette/error.log) |
| 18 | [Picking a locked-out move ends the battle](high/18-locked-move/) | Battle ends with an error | [log](high/18-locked-move/error.log) |
| 19 | [Choosing a move for a fainted Pokémon ends the battle](high/19-fainted-action/) | Battle ends with an error | [log](high/19-fainted-action/error.log) |
| 20 | [Multi-hit moves can end the battle with a ConcurrentModificationException](high/20-targets-cme/) | Battle ends with an error | [log](high/20-targets-cme/error.log) |
| 21 | [Struggle, Outrage and forced moves pick no target in raids, and Struggle can hit its own user](high/21-raid-targets/) | Raid ends with an error | [log](high/21-raid-targets/error.log) |
| 22 | [Tera raid lanes get stuck with one side empty](high/22-raid-lanes/) | Raid stuck or ended | [log](high/22-raid-lanes/error.log) |
| 23 | [AdvancedAI throws when no move has a target](high/23-advanced-ai/) | Battle ends with an error | [log](high/23-advanced-ai/error.log) |
| 24 | [AI look-ahead turns an unknown move into a switch to nobody](high/24-copied-choice/) | Battle ends with an error | [log](high/24-copied-choice/error.log) |
| 25 | [Dragon Darts from a fainted user throws](high/25-dragon-darts/) | Battle ends with an error | [log](high/25-dragon-darts/error.log) |
| 26 | [Electric Terrain and Taunt throw when a Pokémon has no move this turn](high/26-no-move-statuses/) | Battle ends with an error | [log](high/26-no-move-statuses/error.log) |
| 27 | [Forewarn throws when the opponents have no moves to reveal](high/27-forewarn/) | Battle ends with an error | [log](high/27-forewarn/error.log) |
| 28 | [Reflect Type and Gravity throw on a Terastallized Pokémon](high/28-tera-types/) | Battle ends with an error | [log](high/28-tera-types/error.log) |
| 29 | [Checking a move against a Flying-type with an Iron Ball throws](high/29-iron-ball/) | Battle ends with an error | [log](high/29-iron-ball/error.log) |
| 30 | [KingfisherAI ends most double battles with an error](high/30-kingfisher-doubles/) | Battle ends with an error | [log](high/30-kingfisher-doubles/error.log) |
| 31 | [Transform, Imposter and Mimic crash the client when they copy a Max Move](high/31-copied-max-moves/) | Client crash |  |
| 32 | [Opening the move menu can crash the client in battles with allies](high/32-target-flags/) | Client crash | [log](high/32-target-flags/error.log) |
| 33 | [Choosing a target or move crashes the client when no foe is left](high/33-no-foe-left/) | Client crash |  |
| 34 | [Players joining or leaving a raid lobby can kick everyone around it](high/34-raid-lobby-cme/) | Kicks | [log](high/34-raid-lobby-cme/error.log) |
| 35 | [Opening the inventory can crash the client after switching to a server without Pixelmon](high/35-inventory-tab/) | Client crash | [log](high/35-inventory-tab/error.log) |
| 36 | [One wrong item id in the boss drops kicks every player](high/36-boss-drop/) | Kicks | [log](high/36-boss-drop/error.log) |
| 37 | [The egg hatching screen crashes if the Pokémon leaves its slot](high/37-egg-screen/) | Client crash |  |
| 38 | [Saving an NPC preset kicks the person who saved it](high/38-preset-kick/) | Kick | [log](high/38-preset-kick/error.log) |

## Medium

Something gives a wrong result or doesn't work.

| # | Bug | Effect | Error |
|---|---|---|---|
| 39 | [The AI's look-ahead battles reach the real player and the real battle](medium/39-ai-lookahead/) | Confusing or wrong battle state |  |
| 40 | [KingfisherAI never switches out of a useless locked move](medium/40-kingfisher-locks/) | Weak AI |  |
| 41 | [The full heal rule doesn't heal the Pokémon that are fighting](medium/41-full-heal/) | Rule doesn't work |  |
| 42 | [Look-ahead copies use the stored level instead of the battle level](medium/42-copy-temp-level/) | Weak AI |  |
| 43 | [Boss trainers ignore the level cap and start hurt](medium/43-boss-level/) | Wrong level and HP |  |
| 44 | [Shell Side Arm is never physical and uses up the target's Kebia Berry](medium/44-shell-side-arm/) | Wrong damage |  |
| 45 | [All Symbiosis Pokémon on the server share one state](medium/45-symbiosis/) | Wrong battle effects |  |
| 46 | [Bonus stats that raise more than one stat are ignored](medium/46-bonus-stats/) | Feature doesn't work |  |
| 47 | [Team selection against an NPC can cancel the battle](medium/47-npc-team-select/) | Battle doesn't start |  |
| 48 | [A beaten Tera raid boss can stay on the field for 20 seconds](medium/48-tera-end-wait/) | Raid end delayed |  |
| 49 | [Spread moves fail from raid slots 3 and 4](medium/49-raid-marking/) | Moves fail |  |
| 50 | [Some screens leave the player with a stuck camera and no HUD](medium/50-stuck-camera/) | Player stuck |  |
| 51 | [An update from the last battle can show up in the next one](medium/51-stale-updates/) | Wrong Pokémon on screen |  |
| 52 | [A catch that finishes after the battle ended breaks the next battle screen](medium/52-capture-after-end/) | Player stuck |  |
| 53 | [The Prison Bottle fails on a Hoopa with fewer than four moves](medium/53-empty-move-slot/) | Item doesn't work | [log](medium/53-empty-move-slot/error.log) |
| 54 | [Saving a Pokédex can fail while the player catches something](medium/54-dex-cme/) | Save delayed | [log](medium/54-dex-cme/error.log) |
| 55 | [Four number conditions in the NPC editor save the wrong values](medium/55-npc-conditions/) | Editor loses data |  |
| 56 | [Clicking an NPC dialogue that has just closed throws](medium/56-stale-dialogue/) | Error on click | [log](medium/56-stale-dialogue/error.log) |
| 57 | [Picking an empty party slot at an NPC throws](medium/57-empty-slot/) | NPC doesn't answer | [log](medium/57-empty-slot/error.log) |
| 58 | [Throwing a Pokémon at a trainer sends out a different one](medium/58-thrown-lead/) | Wrong Pokémon |  |
| 59 | [Warp Plates can leave the player in unloaded chunks](medium/59-warp-plate/) | Player stuck |  |
| 60 | [Almost any pickaxe breaks a raid den in one hit](medium/60-den-pickaxe/) | Dens too easy to break |  |
| 61 | [/redeemfossil changes the party from another thread](medium/61-redeem-fossil/) | Lost fossils | [log](medium/61-redeem-fossil/error.log) |
| 62 | [A second rarity tweak breaks the spawn chances](medium/62-rarity-tweaks/) | Spawns stop (addons) |  |
| 63 | [Flying Pokémon despawn right after spawning over tall trees](medium/63-air-spawns/) | Missing spawns |  |
| 64 | [The statue editor doesn't save labels, and its size box can be locked](medium/64-statue-editor/) | Editor doesn't work |  |
| 65 | [The raid catch animation never ends at high frame rates](medium/65-raid-catch-fps/) | Player stuck |  |
| 66 | [A Colorful Shake without a stats boost throws](medium/66-colorful-shake/) | Item doesn't work | [log](medium/66-colorful-shake/error.log) |

## Low

Text, visuals and small annoyances.

| # | Bug | Effect | Error |
|---|---|---|---|
| 67 | [Three Tera raid messages show "%s"](low/67-tera-messages/) | Text |  |
| 68 | [Clear and Tidal Bells don't show their light rays](low/68-bell-rays/) | Visual |  |
| 69 | [Commands with missing arguments show "Invalid spec provided, %s!"](low/69-raw-percent-s/) | Text |  |
| 70 | [A command that fails says nothing](low/70-silent-commands/) | Text | [log](low/70-silent-commands/error.log) |
| 71 | [/pokespectate without a name throws outside a battle](low/71-pokespectate/) | Command error | [log](low/71-pokespectate/error.log) |
| 72 | [/checkspawns forage throws on a dedicated server](low/72-forage-label/) | Command error | [log](low/72-forage-label/error.log) |
| 73 | [/pc <box> opens the wrong box](low/73-pc-box/) | Command doesn't work |  |
| 74 | [Normal NPC battles log "Missing context for key" as an error](low/74-context-log/) | Log spam |  |
| 75 | [Clicking part of a Fossil Machine without a base throws](low/75-fossil-machine/) | Block error | [log](low/75-fossil-machine/error.log) |
| 76 | [Poké Balls and lids swap icons after a resource reload](low/76-ball-icons/) | Visual |  |
| 77 | [The move relearner screen can hide its own controls and shows an empty cost](low/77-relearner-screen/) | Visual |  |
| 78 | [Rounded boxes can hide the world behind an open screen](low/78-depth-mask/) | Visual |  |
| 79 | [.bmd models with more than 32,767 triangles load empty](low/79-bmd-triangles/) | Custom models |  |
| 80 | [Spewpa can only evolve into a Shield Dust Vivillon](low/80-ability-slot/) | Wrong ability |  |
| 81 | [Pixelmon Spawners can spawn Pokémon in closed spaces under the floor](low/81-spawner-hollow/) | Spawner stops |  |
| 82 | [A raid den can empty just as a player reaches it](low/82-den-expiry/) | Lost raid |  |
| 83 | ["Defaulting to the opponent's first Pokémon" doesn't do that](low/83-default-target/) | AI turn wasted |  |
| 84 | [The Cloning Machine preview crashes with Iris](low/84-clone-preview/) | Client crash with Iris | [log](low/84-clone-preview/error.log) |
| 85 | [Players can see through the ground around the TCG spectator block](low/85-spectator-block/) | Visual |  |

## Small changes that would help other mods

These aren't bugs in Pixelmon on its own. We work around each of them on our side.

| Mod | What happens | What would help |
|---|---|---|
| Iris | Pokémon and raid dens are invisible with Iris installed, even with shaders off. Iris collects entity render types and draws them at the end of the frame, but `AssimpRenderType.draw` needs state that is only right while the entity renders. We haven't rechecked this on 9.4.6. | Draw the model right away when the buffer isn't a vanilla `MultiBufferSource.BufferSource`. |
| More Culling | Players can see through the ground next to Temple Pillars, scrolls and shrines. The blocks are `noOcclusion()`, but `getOcclusionShape` still returns the full block shape, which More Culling uses. | Return `Shapes.empty()` from `getOcclusionShape` in `TemplePillarBlock`, `ScrollBlock` and `ShrineBlock`. |
| Entity Culling, minimaps | Old battle cameras pile up. `CameraEntity` removes itself in `tick()`, which Entity Culling skips for entities out of view. Minimaps list it as "entity.pixelmon.camera". | Set `noCulling = true` and `setInvisible(true)` in the `CameraEntity` constructor. |
| Arclight | Galarian Yamask, White-Striped Basculin and Galarian Farfetch'd only evolve right after being sent out. Arclight skips some ticks of idle entities, always including the ones where `tickCount % 100 == 1`. | Check `tickCount % 100 == 2` in `PixelmonEntity.tick`. |
| Arclight | A thrown ball that enters a portal comes out as a copy without a thrower ([number 5](critical/05-ball-thrower/)). | Return false from `canUsePortal` in `PokeBallEntity`. |
| Logging plugins (CoreProtect) | Asking a thrown Master, Beast, Cherish, Dream, GS, Origin, Park, Strange or Christmas Ball for its item throws. These balls have no base, so `getRandomBaseAsItem()` is null. | Skip the base in `PokeBallEntity.getComponentItems()` when `getBases()` is empty, as `RaidCatchScreen` does. |

## Things we noticed while writing this

We have no fixes for these. The first one we ran into while testing, and the rest we only read in the code.

- `KingfisherAI.simulateTurn` sometimes throws "Simulated battle never returned to action selection after 100 turn logic passes", which ends the real battle. It happened in 1 of 60 single battles, both on an unmodified 9.4.6 server and with all of these patches. The choices were U-turn against Spark, and a switch to Golisopod against Worry Seed, so it may be a switch the copy keeps waiting for. Returning null there, as the method already does when a choice is no longer available, might be enough to keep the real battle going.
- `PokedexState.updateSmallest` posts `PokedexRecordEvent.NewLargest`. It looks like it should be `NewSmallest`.
- In `PlayerTrackingSpawner.getSpawns`, `this.lastStorageCheck < System.currentTimeMillis() + 10000L` is always true, so the party cache is refreshed on every pass instead of every 10 seconds. It probably should be `this.lastStorageCheck + 10000L < System.currentTimeMillis()`.
- `DialogueInputActionPacket.decode` finds the player from a UUID the client sends. The sender in `handlePacket`'s context would be safer.
- Mega Eelektross has Levitate. In Pokémon Champions its ability is [Eelevate](https://bulbapedia.bulbagarden.net/wiki/Eelevate): Levitate, plus a boost to its highest stat for each knockout, like Beast Boost. We add the boost with a mixin, but a real ability class on your side would be better.
