** kr3-desktop-1.4.8 (2019-03-06)
- fixes crash with achievements comparison when playing veteran/impossible

** kr3-desktop-1.4.7 (2019-03-04)
- fixes cigumo/krli#704 - revive + spit death while rally change hides soldier /sunnydaler
- fixes cigumo/krli#706 - Wilbur's boom box, Rags' boom bunnies, and cloud stalkers /sunnydaler
- fixes cigumo/krli#709 - Immolation fail
- fixes cigumo/krli#708 - Phoenix should not put Ring of Fire on barracks /sunnydaler
- fixes cigumo/krli#710 - Ring of Fire on special towers. /sunnydaler
- fixes cigumo/krli#705 - dark spitters should hold advance while ranging

*** kr3-desktop-1.4.6 (2019-03-01)
- kr3: adds impossible diff changes from gerson 2019-03-01-12:12
- kr3: adds impossible diff changes from gerson 2019-02-28-18:06
- fixes cigumo/krli#703 - games_script#L10943 ogre magi shield

*** kr3-desktop-1.4.5 (2019-02-27)
- fixes cigumo/krli#697 - Bloodsydian - teleport's safe node from the exit  / sunnydaler
- kr3: adds impossible diff changes from gerson 2019-02-25-08:48

*** kr3-desktop-1.4.4 (2019-02-22)
- kr3: fixes the impossible difficulty button enabled always
- kr3: changes supreme defender achievement to be given along with peerless
- fixes cigumo/krli#688 - Godieth's spitting priority
- fixes cigumo/krli#687 - Blood Pact is not cancelled when Shadow Champion explodes.
- fixes cigumo/krli#690 - Burning effect offset on veznan
- fixes cigumo/krli#692 - Shadowspwn spawned from a corpse gives gold

*** kr3-desktop-1.4.3 (2019-02-18)
- kr3: adds impossible diff changes from gerson 2019-02-18-08:51
- fixes cigumo/krli#686 - Bladesingers should be able to parry fireball. /sunnydaler
- fixes cigumo/krli#685 - Gnoll Burner and Dark Spitter don't range Arivan when he has stones. /sunnydaler
- mitigtes cigumo/krli#585 - Bandersnatch now hits flying heroes
- fixes cigumo/krli#683 - Shadowspawn and Dark spitters pics are switched in the New enemy popup. /VirtualTT
- fixes cigumo/krli #562 - Malik's Earthquake sometimes does not stun enemies. /sunnydaler
- fixes cigumo/krli#532 - mobile Arivan's freeze stops Ettin and Ogre Magi from regenerating. /sunnydaler
- fixes cigumo/krli#636 - Scourger's whiplash attack /sunnydaler
- fixes cigumo/krli#640 - Harassers arrow volley is missing initial cooldown. / sunnydaler
- fixes cigumo/krli#682 - stage 21 wave flags 2 and 3 interchanged

*** kr3-desktop-1.4.2 (2019-02-15)
New features: 
- adds Forgotten Treasures stages
- adds new heroes: Wilbur and Phoenix
- adds new Impossible difficulty level
- adds Supreme Defender achievement

Fixes and improvements:
- kr3: adds impossible diff changes from gerson 2019-02-14-16:20
- kr3: adds impossible diff changes from gerson 2019-02-13-14:53
- kr3: removes religious connotations in Japanese translation of Peerless Defender
- kr3: updates Peerless Defender translations for ja (Aix) and ko (Sunnydaler)
- kr3: adds impossible diff changes from gerson 2019-02-13-09:27
- kr3: adds impossible diff changes from gerson 2019-02-12-09:03
- kr3: Peerless Defender achievement description and icon
- enables HARD_MODE achievement for the desktop (Supreme Defender)
- fixes cigumo/krli#642 - Kamihare hits flying enemies.
- fixes cigumo/krli#680 - razz mod offset / sunnydaler
- fixes cigumo/krli#681 - catha tale spawns facehug offset (also bruce) / sunnydaler
- fixes cigumo/krli#643 - Arcane Sentinel - hit effect offset /sunnydaler
- fixes cigumo/krli#646 - Forest Keepers - Circle of Life healing amount
- fixes cigumo/krli#647 - Timelapse interaction with razorboar rage / sunnydaler
- fixes cigumo/krli#670 - Enemy's bleeding effect is shown on flying heroes.
- fixes cigumo/krli#672 - ultimate phoenix egg should hit flying enemies / sunnydaler
- fixes cigumo/krli#674 - fix letterboxing for aspects less than 4:3
- fixes cigumo/krli#675 - malicia and fire mod
- fixes cigumo/krli#644 - Catha summons pixies when placed near the throne where Malicia is sitting on. /sunnydaler
- fixes cigumo/krli#677 - Shadowspawn and spitters pics are wrong in the encyclopedia / sunnydaler
- animation_db: fixes old bug that could lead to random crashes or animations disappearing
- prevents double removes in same tick (fixes cigumo/krli#407 and others)
- fixes cigumo/krli#641 - Burst Arrows - hit offset
- mitigates cigumo/krli#657 - blood pact / mounted avenger and instakills / explosions
- kr3: changes regson ultimate (vindicator) to not show explosion fx
- kr3: changes sentence instakill to not show explosion effect
- fixes cigumo/krli#658 - review wilbur rockets / sunnydaler
- fixes cigumo/krli#661 - changes catapult rock damage type to physical
- kr3: changes bandersnatch damage type to physical
- kr3: changes hero_rag hammertime damage to physical.
- kr3: adds DAMAGE_FX_NOT_EXPLODE for arivan seal_of_fire no explosion fx
- kr3: changes eb_balrog damage type to phyisical (allowing blade soldiers to parry)
- fixes cigumo/krli#648 - bravebark's ultimate spikes are more distributed over the area.
- fixes cigumo/krli#659 - Lynn charm of misfortune and dark spitter / sunnydaler
- kr3: fixes mod_drider and mod_dark_spitters removed while changing soldiers rally point
- kr3: reduces shadow champion hit offset to 40
- fixes cigumo/krli#650 - soldier_elves_denas_guard do not use reinforcements constructor
- kr3: fixes dark spitters spit sound and not affecting wilbur,faustus
- kr3: fixes gnoll_burner torch not hitting hero_wilbur
- kr3: changes hero_wilbur drones target to give priority to nearby enemies
- kr3: increases hero_wilbur drones flight height
- kr3: fixes hero_phoenix flaming circle triggering (min enemies count, max towers count, priority nearest)
- kr3: configures hero_phoenix hit fx without offset
- kr3: adds bullet.hit_fx_ignore_hit_offset to ray_simple and missile
- kr3: fixes hero_phoenix ranged attack cooldown and shoot time
- kr3: fixes hero_phoenix crash on death when inmolate is level 0
- kr3: removes hero_wilbur shots min range
- kr3: improves hero_wilbur missiles initial target selection
- kr3: changes mod_spider_web to remove mod_dark_spitters
- kr3: fixes mod_dark_spitters damage
- kr3: changes shadow champion attack damage to physical
- kr3: fixes darkspitter ranged attack cooldown
- kr3: removes low armor text from shadowspawn info card
- kr3: adds missing encyclopedia icons for R4 enemies
- kr3: removes mod_dark_spitters and aura_bullet_balrog on boss death
- kr3: fixes lava_fireball_controller to not being interrupted by next wave and inactive in boss fight
- kr3: removes regeneration from Dark Spitter and Shadow Champion info cards
- kr3: adds angle tracking to arivan fireball particles
- kr3: adds orange blood fx to forgotten treasure enemies
- kr3: removes regeneration from Dark Spitter and Shadow Champion descriptions
- kr3: fixes mod_gnoll_boss not being applied properly
- fixes cigumo/krli#586 - Heavy Load upgrade makes victims not to explode when killed by druids. /sunnydaler

*** kr3-desktop-1.3.5 (2019-02-04)
- kr3: fixes eb_bajnimen infinite loop in rare cases with dead melee soldiers

*** kr3-desktop-1.3.4 (2019-01-31)
- fixes emeies not attacking while melee fighting Forest Keepers and other soldiers
- kr3: fixes random crash with Bajnimen
- sets Bajnimen gold to 0

*** kr3-desktop-1.3.3 (2019-01-21)
- kr3-desktop origin/kr3-desktop kr3/hero_lynn: fixes normal melee attacks dealing extra damage when cursed
- fixes cigumo/krli#637 - Bleeding mark offset on running Blood Servant and Hyena /sunnydaler
- fixes cigumo/krli#531 again - Bonus barracks' rally point at the start of Royal Gardens campaign /sunnydaler
- fixes cigumo/krli#530 - Heretic freezes for unknown reason. /sunnydaler

*** kr3-desktop-1.3.2 (2019-01-18)
- kr3-desktop fixes cigumo/krli#628 - Weakening Curse freezes Golem briefly. /sunnydaler
- fixes cigumo/krli#629 - Forest Keepers' ranged attacks often miss flying enemies. /sunnydaler
- fixes cigumo/krli#630 - Eerie Gardner is triggered on blocked enemies (also stunned) /sunnydaler
- kr3: fixes soldier_blade blade dance to repeat attacks in the same target
- fixes cigumo/krli#631 - Bladesingers don't Blade-Dance Cloud Stalkers. /sunnydaler
- fixes cigumo/krli#632 - No "crit" chance on Golden Longbows' short-range shot /sunnydaler
- fixes keyboard shortcut for durax deleted from settings.file

*** kr3-desktop-1.3.1 (2019-01-16)
New features: 
- adds Bittering Rancor stages
- adds new heroes: Bruce and Lynn

Fixes and improvements: 
- fixes cigumo/krli#564 - Conflagration does not damage Cloud Stalkers. /sunnydaler
- fixes cigumo/krli#625 - Evoker's healing /sunnydaler
- fixes cigumo/krli#621 - Hermetic Insight description needs to be changed. /sunnydaler
- fixes cigumo/krli#627 - Demon's ranged attack not happening while melee fighting /sunnydaler
- fixes cigumo/krli#626 - Eerie Gardner duration /sunnydaler
- fixes cigumo/krli#522 - Review kro_sfx_lilith_soulreaper[op1].ogg / sunnydaler
- fixes cigumo/krli#561 - Gnolls during Bloodsydian transformation. /sunnydaler
- fixes cigumo/krli#618 - Explosion overlaps Gnome's disintegration.
- fixes cigumo/krli#584 - CDs of Harasser's arrow volley and shadow jump
- kr3: fixes hoplite not summoning while melee fighting /sunnydaler
- fixes cigumo/krli#567 - Forest Keepers do not throw upgraded spears to the enemies they are blocking. /sunnydaler
- kr3: fixes soldier forest and blade not acknowledgeing multiple power level updates
- mitigates cigumo/krli#620 - bolt that teleports the target does not deal damage to it. /sunnydaler
- fixes cigumo/krli#607 - Explosions of Razz&Ragz's bunnies is drawn on top of building on Unseele Court map /VirtualTT
- fixes cigumo/krli#563 - The slave patrol Gnawer on the right is not aimable with Thunderbolt /sunnydaler
- fixes cigumo/krli#565 - Golden Longbow sfx problems. /sunnydaler
- fixes cigumo/krli#566 - Eerie Gardener is missing a sound effect on Steam. /sunnydaler
- fixes cigumo/krli#568 - Runed Bears' sfx problems. /sunnydaler
- fixes cigumo/krli#573 - Moon Forged Blades is glitched /sunnydaler
- fixes cigumo/krli#610 - Waterfall sound is missing in Waterfall Traile and Crystal Lake /sunnydaler
- fixes cigumo/krli#612 - Mounted Avenger's HP swap between casual/normal / sunnydaler
- fixes cigumo/krli#614 - Son of Mactans is missing a sound effect when it comes down a thread. /sunnydaler
- kr3: fixes eb_bajnimen not ranging blocked soldier / sunnydaler
- fixes cigumo/krli#613 - Drizzt is missing the running sound effect. /sunnydaler
- fixes cigumo/krli#615 - Bruce's Ultimate ending sound is missing. /sunnydaler
- kr3: fixes paralyzing_tree stun duration / sunnydaler
- fixes cigumo/krli#617 - 3 sec respawn time on Durax copy's status bar /sunnydaler
- fixes cigumo/krli#608 - (refactor of armor inc/dec) Weakening Curse and Avenger's shield / sunnydaler
- fixes cigumo/krli#602 - enemies sometimes move faster after Curse of Despair wears off. / sunnydaler
- fixes cigumo/krli#569 - Timelapse is missing a sound effect. /sunnydaler
- fixes cigumo/krli#574 - Drider should not breed from heroes. /sunnydaler
- fixes cigumo/krli#575 - Eldritch Blade should have a chance of slaying. /sunnydaler
- fixes cigumo/krli#576 - when Kingsguard's lifetime is up, they are auto-killed. /sunnydaler
- fixes cigumo/krli#570 - Arcane Sentinel is missing a sound effect. / sunnydaler
- fixes cigumo/krli#605 - Magic Shackles for Screecher Bats /sunnydaler
- fixes cigumo/krli#579 - Greenlings are immune to Drider's poison, while Bravbark isn't. /sunnydaler
- fixes cigumo/krli#578 - Poisoned units should not spawn Drider unless killed. /sunnydaler
- fixes cigumo/krli#580 - Harasser should not shadow-jump and dodge Branchball. /sunnydaler
- fixes cigumo/krli#587 - soldier_rag is immune to poison on steam
- fixes cigumo/krli#588 - Son of Mactans' poison attack pattern /sunndaler
- fixes cigumo/krli#577 - Missing animations in Bravebark's attacks /sunnydaler
- fixes cigumo/krli#583 - Faustus Liquid Fire cooldown too slow on steam / sunnydaler
- fixes cigumo/krli#599 - Liquid fire flame animation is not shown on Baj'Nimen /sunnydaler
- fixes cigumo/krli#600 - Baj'Nimen's health regen / sunnydaler
- fixes cigumo/krli#591 - Curse of Despair does not reduce some bosses' damage. /sunnydaler
- fixes cigumo/krli#603 - Curse of Despair has no effect on Bandersnatch / sunnydaler
- fixes cigumo/krli#589 - Lynn casts Weakening Curse on enemies without any resistance. /sunnydaler
- kr3: fixes mod_drider_poison offset / sunnydaler
- kr3: fixes lynn's fate sealed explosion not shown when the mod is hidden
- fixes cigumo/krli#604 - fire and poison are displayed on Lynn's feet /sunnydaler
- kr3: updates info portratis for R2 enemies
- fixes cigumo/krli#593 - Fate Sealed animation is missing on certain enemies. / sunnydaler
- fixes cigumo/krli#594 - Hex Fury should deal extra damage to cursed enemies / sunnydaler
- fixes last service and fate sealed explosion position for flying enemies
- fixes cigumo/krli#571 - Thunderbolt's slowdown factor reversed / sunnydaler

*** kr3-desktop-1.2.6 (2018-12-20)
- fixes cigumo/krli#560 - raggified face-hugging Stalker leaves soldier frozen / sunnydaler
- fixes cigumo/krli#542 - changes mod_timelapse and mod_teleport stun moment in time and perython_carrier detects them

*** kr3-desktop-1.2.5 (2018-12-19)
- fixes cigumo/krli#523 - regson ultimate should stun bosses
- modifies cigumo/krli#489 - changes avenger to drop to unshielded when stunned
- fixes cigumo/krli#556 - charge sfx is still played when silenced Razorboars face soldiers / sunnydaler
- kr3: fixes typo in Lilith skill description
- fixes cigumo/krli#516 - magi not dying upon bram's defeat / sunnydaler
- fixes cigumo/krli#520 - stage 17 black bars issue in top path
- fixes cigumo/krli#554 - Hyena sound missing in hulking rage / sunnydaler
- fixes cigumo/krli#552 - Bladesingers should not parry Bram's attacks / sunnydaler
- fixes cigumo/krli#531 - Bonus barracks' rally point at the start of Royal Gardens campaign / sunnydaler
- fixes cigumo/krli#543 - Faustus's hit animation is different from mobile / sunnydaler
- fixes cigumo/krli#533 - Gnolls die but still spawn Blood Gnolls / sunnydaler
- fixes cigumo/krli#537 - Gnolls give gold upon transformation / sunnydaler
- fixes cigumo/krli#538 fixes cigumo/krli#539 - Towers and units ignore Magi that was teleported / sunnydaler
- fixes cigumo/krli#529 - Veznan's demon is not immune to Drider's poison / sunnydaler
- fixes cigumo/krli#528 - Mobile Veznan's demon burns enemy with its melee attacks / sunnydaler
- fixed cigumo/krli#527 - Bravebark branchball not properly interrupted
- fixes cigumo/krli#542 - Perythons don't drop stone/Gnawer when affected by Catha's sleep
- fixes cigumo/krli#549 - Instakill and Freeze interactions / sunnydaler
- closes cigumo/krli#544 - Malik Unchained achievement pops up too early / sunnydaler
- fixes cigumo/krli#546 - Gnolls spawn from bush give gold on death / sunnydaler
- fixes entrance paths and wave flags in stage 01
- fixes cigumo/krli#547 - Bloodsydian teleport nullifies Vindicator. / sunnydaler
- fixes cigumo/krli#548 - HEM sometimes shoots less than 3 bolts. / sunnydaler
- fixed cigumo/krli#549 - Instakill and Freeze interactions / sunnydaler

*** kr3-desktop-1.2.4 (2018-12-08)
- kr3: removes COMING SOON text in heroroom plates per Mac AppStore rejection (missing ipad textures)

*** kr3-desktop-1.2.3 (2018-12-08)
- kr3: changes mac binary SDL.framework per Mac AppStore rejection (Accessibility request in Mojave)
- kr3: removes COMING SOON text in heroroom plates per Mac AppStore rejection
- fixes cigumo/krli#534 - Arivan with stone dance and Gnoll Burner issues / sunnydaler
- kr3: nerfing Lilith's infernal wheel per Sunnydaler request

*** kr3-desktop-1.2.1
- kr3/stage13: trims grid to minimize heroes standing on air
- fixes cigumo/krli#518 - implements sprite.hidden_count
- fixes cigumo/krli#521 - Bravebark stuck in Bram's stair / sunnydaler
- fixes cigumo/krli#517 - razorboar raggified while charing moves faster after spell wears out / sunnydaler
- fixes cigumo/krli#519 - Ogre Magi shield aura does not honor silence or death
- fixes cigumo/krli#506 - Check the CD of the merged bloodsydian's arc animation / sunnydaler
- fixes cigumo/krli#503 - Baby Malik is not healed by Catha / sunnydaler
- fixes cigumo/krli#504 - Durax ultimate damage in hero room different / sunnydaler
- fixes cigumo/krli#505 - Xin's Inspire does not affect secondary heroes / sunnydaler
- fixed cigumo/krli#512 - enemy with the blasting curse explodes on transformation / Oamlair
- fixes cigumo/krli#509 - raggifying magi should remove the shield aura immediately / sunnydaler
- fixes cigumo/krli#510 - Wild Magus does not cast Ward of Disruption on Blood Ogres / sunnydaler
- kr3: prevents hero_veznan_ultimate from spawning demon in non-walkable areas
- fixes cigumo/krli#515, fixes cigumo/krli#511 - changes how hero_rag raggify filters enemies and prevents non walkable areas
- fixes cigumo/krli#507 - rock appearing while the perython was in timelapse / SealDarklight

*** kr3-desktop-1.2.0
New features: 
- adds Hulking Rage stages
- adds new heroes: Razz & Rags, Lilith and Durax.

Fixes and improvements:
- fixes cigumo/krli#494 - Lilith xp gain is too slow / sunnydaler
- fixes cigumo/krli#496 - crimson sentence misses / sunnydaler
- fixes cigumo/krli#489 - Stunned avenger will have high armor even while melee blocked / VirtualTT
- kr3: adds check to Golden Longbows to skip targets already marked
- fixes cigumo/krli#486 - Timelapsed Boomshroom in Fangus Breeder duplicates / VirtualTT
- fixes cigumo/krli#495 - Durax's prism shoots at ground level with fliers / sunnydaler
- fixes cigumo/krli#501 - stage 1 glitch to the left of the top flag / sunnydaler
- kr3: fixes tower unlocking in encyclopedia without bulding / sunnydaler
- adds level check for notification icon_signals
- kr3: adds encyclopedia entries for R2
- fixes cigumo/krli#497 - blood ogre initial cooldown missing / sunnydaler
- fixes cigumo/krli#499 - middle two holders in galadrians wall heroic/iron can't be selected / sunnydaler
- kr3: fixes crystal_unstable range and kill/infuse selection
- fixes cigumo/krli#487 - Stage covers seen in Crystal Lake / VirtualTT
- fixes cigumo/krli#490 - overlapping level select iron/heroic subtitle in russian / StiGMaT
- fixes cigumo/krli#492 - truncated russian text in encyclopedia / StiGMaT
- adds build and upgrade sounds to tower bastion
- fixes cigumo/krli#485 - limit retina display resolution on macOS
- fixes cigumo/krli#406 - intel linux mesa 13 and older glsl compiler glitches
- kr3: adds missing hulking rage textures
- fixes cigumo/krli#484 - kill raggified enemies with kill_all_enemies
- fixes cigumo/krli#458 - check malik's xp point / sunnydaler
- fixes cigumo/krli#379 - Eridan running in place
- fixes cigumo/krli#483 - Wave 14 icon of Blood Quarry is glitched / sunnydaler
- fixes cigumo/krli#230 - Arivan has trouble targeting Bandersnatch / sunnydaler
- fixes cigumo/krli#316 - Renegades spawn along with Drider from cocoon / Franisz
- fixes cigumo/krli#321 - wild magus eldritch fails on teleport / sunnydaler
- fixes cigumo/krli#322 - Intro not skipped on Unseelie Court restart / sunnydaler
- fixes cigumo/krli#350 - change renegades to avoid last service damage / sunnydaler
- fixes cigumo/krli#351 -  Eldritch Doom overrides last service on mobile. / sunnydaler
- kr3: fixes mod_freeze with perython carrier, adjusts freeze offset
- fixes cigumo/krli#368 - Frozen Cloud Stalkers are pink / sunnydaler
- fixes cigumo/krli#416 - Ranged Barracks shoot faster on Steam / sunnydaler
- kr3: shows fireball damage_icon for tower_baby_ashbite and soldier_baby_ashbite
- all-desktop: shows all damage_icon types in infobar
- fixes cigumo/krli#421 - baby ashbite removed when killed while changing rally point / Arozin
- fixes cigumo/krli#411 - Simcity achievement cannot be earned on Unseelie Court / Enforcer
- fixes cigumo/krli#349 - changes special plants/crystals reset in debug
- won't fix cigumo/krli#419 - sorcere's stone is lethal or not / sunnydaler
- fixes cigumo/krli#422 - damage icon in onfo bar for many units / Arozin
- fixes cigumo/krli#423 - Damage icon in tower upgrade preview is wrong for mages / Derek
- fixes cigumo/krli#465 - damage type of Lilith's Infernal Wheel / sunnydaler
- fixes cigumo/krli#466 - the mining sound is heard in Beheader's Seat / sunnydaler
- fixes cigumo/krli#467 - Durax's movement speed in long distance is slower. / sunnydaler
- fixes cigumo/krli#468 - Bloodsydian has no electric arc around it / sunnydaler
- fixes cigumo/krli#469 - Infernal Wheel leaves no flame on bosses / sunnydaler
- fixes cigumo/krli#475 - Lilith's Fallen Angels stuns Bram / sunnydaler
- fixes cigumo/krli#472 - Xin's ultimate does nothing to bosses. / sunnydaler
- fixes cigumo/krli#471 - Durax's ultimate cannot be used on Spider Goddess. / sunnydaler
- fixes cigumo/krli#473 - Loss of control of Durax's copy / sunnydaler
- fixes cigumo/krli#474 - Durax's Shard Lance misses on the rolling Bandersnatch / sunnydaler
- fixes cigumo/krli#470 - Bram instantly kills Vez'nan's demon / sunnydaler
- fixes cigumo/krli#348 - Vez'nan's Demon can be killed by Red Cap's Death Strike / sunnydaler
- fixes cigumo/krli#426 - Scourger Banshee triggers Sylvan Curse / sunnydaler
- fixes cigumo/krli#477 - Perythons drop their cargo when facing Faustus. / sunnydaler
- fixes cigumo/krli#478 - Razz's ultimate needs an X-sign for the non-targets. / sunnydaler
- kr3: fixes hero_rag bunnies going through faerie trail / sunnydaler
- fixes cigumo/krli#479 - Steam Razz cannot polymorph bunnies in Unseelie Court Iron / sunnydaler
- kr3: fixes missing painter gnome decal in stage 11
- fixes cigumo/krli#481 - Gnoll Burner's torch burns Rag's crotch / sunnydaler
- fixes cigumo/krli#428 - achievement counters are not increased in stage 15
- kr3: fixes kamihare anchor points
- kr3: reimplements mod_rag_raggified reusing the original enemy entity
- kr3: fixes enemy_twilight_avenger shield to properly re insert in entities
- kr3: fixes rabbit_kamihare entering waterfalls / sunnydaler
- kr3: fixes hero_rag kamihare looking in the wrong direction / sunnydaler
- fixed cigumo/krli#429 - Wave icon is missing for the wave 14 of The Ascent / DarkSide
- fixes cigumo/krli#461 - ettin and magi do not regenerate while stunned on Steam / sunnydaler
- fixes cigumo/krli#462 - bastion tower details / sunnydaler
- updates infobar to show immune instead of hp points for immune enemies
- fixes cigumo/krli#430 - Banshee regains health bar after passing portal / DarkSide
- fixes cigumo/krli#424 - Rambo Style ach. not counting burst damage / February
- fixes cigumo/krli#107 - ranged barracks, reinforcements, and Awoks almost never hit hyenas / kevin32
- fixes cigumo/krli#444 - Ogre Magi share not just pain but also the fate / sunnydaler
- fixes cigumo/krli#455 - crystal arcane was not working / sunnydaler
- fixes cigumo/krli#442 - Description Durax ultimate damage wrong / sunnydaler
- kr3: improves hero_baby_malik fissure positions to emulate original
- fixes cigumo/krli#440 - A crevice in the cave on Beheader's Seat. / sunnydaler
- fixes cigumo/krli#445 - Only one meteor in Lilith ultimate / sunnydaler
- fixes cigumo/krli#446 - Wrong display on wave icons in Beheader's Seat / sunnydaler
- fixes cigumo/krli#447 - Lilith Fallen Angels damage is glitched / sunnydaler
- fixes cigumo/krli#438 - Ranger's sprite is displayed over the units / sunnydaler
- fixes cigumo/krli#439 - Enemies give gold when they are transformed to dolls / sunnydaler
- kr3: changes ultimate pointer to area style for Lilith and Rags
- fixes cigumo/krli#441 - No taunt for Lilith in the Hero Room / sunnydaler
- fixes cigumo/krli#449 - Razz says a taunt at the beginning / sunyydaler
- fixes cigumo/krli#453 - Durax freezes on death. / sunnydaler
- fixes cigumo/krli#451 - Galadrian's Wall Heroic does not proceed after wave 5. / sunnydaler
- fixes cigumo/krli#450 - Bastion in the Heroic,Iron of Galadrian's Wall. / sunnydaler
- fixes cigumo/krli#436, fixes cigumo/krli#437 - disable Durax clone levelup, fix cristallites cooldown
- fixes cigumo/krli#452 - Malik's earthquake damage is lower than mobile / sunnydaler
- kr3: changes Lilith ultimate angels damage to the description numbers
- prevents hero_elves_archer_ultimate from firing in faerie trails
- adds custom key shortcut processing for hero_durax clones
- screen_settings: adds localization

*** kr3-desktop-1.0.5 (2018-10-22)
- mitigates cigumo/krli#408 - reduces initial flash in thunder to a 0.5 sec ramp
- improves cigumo/krli#385 - ads configurable key bindings by manually editing settings.lua
- mitigates cigumo/krli#408 - screen flashing is very unpleasant to people with sensitivity and epileptics / Killcreek2
- fixes cigumo/krli#410 - Missing Spider Goddess tower/power block laugh / Void Dream
- fixes cigumo/krli#409 - Missing bravebark melee attack sound / Void Dream
- fixes cigumo/krli#347 - Bravebark's Branchball health limit / sunnydaler
- adds version and flushes file when using -log_file
- kr3: fixes Spider Goddess long range attack started before hit time
- mitigates cigumo/krli#402 - Almost tripled Spider Goddess' attack speed compared to mobile / Void Dream
- changes shaders p_drop_shadow.c and p_bands.c to be OpenGL ES 2.0 compatible

*** kr3-desktop-1.0.3
- fixes cigumo/krli#401 - Reinforcement shout when summoned needs to be toned down or eliminated / Tman
- fixes cigumo/krli#394 - Faerie Dragon attack sounds missing
- fixes cigumo/krli#397 - Forest Keeper taunts play only one sound / Rindotokishi
- fixes cigumo/krli#383 - timelapsed Bandersnatch stays on the level forever / Corobo
- fixes cigumo/krli#395 - Regson path skill is not considered when leveling up / Rindotokishi

*** kr3-desktop-1.0.2
- fixes cigumo/krli#378 - Catapult bug when killed in stage five / Szynka013
- fixes cigumo/krli#377 - removes option to have fullscreen + highdpi
- fixes -log_file

*** kr3-desktop-1.0.1
- kr3-desktop-1.0.1 fixes Kartridge shutdown crash
- all-desktop/screen_settings: hide retina display if not macOS
- fixes unload of hero textures
- removes debug message
- fixes cigumo/krli#342 - Background map music does not play after winning the main campaign / PitNata
- kr3-desktop: updates credits

*** kr3-desktop-1.0.0
- kr3-desktop: updates credits
- fixes cigumo/krli#338 - Encyclopedia Tower damage text seems to be small. / AerisDraco
- fixes cigumo/krli#337 cigumo/krli#333 - vindicator graphic in wrong position / sunnydaler, Oamlair
- fixes cigumo/krli#289 - Flame is not displayed on Spider Goddess' body after being hit by Fiery Nut / sunnydaler
- fixes cigumo/krli#135 - Eridan's Hero Spell, Arrow Storm description error / sunnydaler
- fixes cigumo/krli#121 - wrong damage icon in encyclopedia and hero room / Dri
- fixes cigumo/krli#112 - golden longbows and arcane archer speed labels / kevin32
- fixes cigumo/krli#332 - check spider goddess and flying enemies attacks / Franisz
- fixes cigumo/krli#325 - Grip of Darkness damage is strange / sunnydaler
- all: adds special case for soldier damage (different rounding)
- fixes cigumo/krli#102 - level select, iron, shows bomb instead of rock / kevin32
- kr3: fixes mantaray click rect
- fixes cigumo/krli#324 - review all special enemy attacks for stun interruptions
- fixes cigumo/krli#326 - Blessing of Elynie is triggered on Soul Consumption / sunnydaler
- fixes cigumo/krli#335 - Veznan's demon range shoot prediction issue / sunnydaler
- kr3: extends tower_wild_magus ward cooldown not to miss modded enemies just before they timeout / sunnydaler
- fixes cigumo/krli#336 - Edritch Doom does not kill Gloomies and Perythons / sunnydaler
- fixes cigumo/krli#334 - Bleeding Malicia leaves the blood sprites behind her. / sunnydaler

*** kr3-desktop-0.9.6
- kr3-desktop origin/kr3-desktop kr3: allows a stun to interrupt enemy_satyr_hoplite spawner
- all: allows a stun to interrupt an enemy melee or ranged attack
- fixes cigumo/krli#319 - Prince Denas receives a lethal strike while eating will still die / DarkSide
- fixes cigumo/krli#309 - Vindicated enemy does not produce heal ball. / sunnydaler
- fixes cigumo/krli#301 - Gnome Garen posion damage / sunnydaler
- fixes cigumo/krli#318 - Spider goddess destroys Renegade tower
- fixes cigumo/krli#315 - Spider Goddess misses shots and graphic stays on the ground / Franisz
- fixes cigumo/krli#304 - Drider attack different from mobile / sunnydaler
- fixes cigumo/krli#303 - Drider's poison does not deal damage while the victims are on the move. / sunnydaler
- fixes cigumo/krli#295 - golem's slowdown percentage or the threshold of slowdown is different. / sunnydaler
- fixes cigumo/krli#311 - misfires at range border for Burst and Slumber arrows / sunnydaler
- fixes cigumo/krli#313 - Cuttroat's projectiles are so fast that Eridan cannot dodge when moved / sunnydaler
- kr3: fixes razorboar hurting itself while raging / sunnydaler
- fixes cigumo/krli#298 - perfect parry not working with golem and boomshrooms / sunnydaler
- fixes cigumo/krli#308 - stage 10 poop / sunnydaler
- fixes cigumo/krli#299 - razorboar charging speed slower than mobile / sunnydaler
- fixes cigumo/krli#297 - faustus bolts have blast upgrade with triple damage / sunnydaler
- fixes cigumo/krli#302 - GL mark not working at all / sunnydaler
- fixes cigumo/krli#307 - stage 11 iron gnome decos missing / TomikPlay
- fixes #243 - Sorcerer Stone freeze has the look of a Faery Dragon crystallize. / AerisDraco

*** kr3-desktop-0.9.5
- updates achievements and export for gamecenter
- kr3: fixes missing text for faerie dragon harder crystal 2 upgrade
- fixes cigumo/krli#294 - simon game too fast and keeps lit the shroom on failure / sunnydaler

*** kr3-desktop-0.9.4
- fixes cigumo/krli#186 - Bladesingers' Edge Mastery cooldown and Perfect Parry chance and sound / sunnydaler
- fixes cigumo/krli#177 - Golden Longbows long range fire rate
- fixes cigumo/krli#176 - Slumber Arrows' reloading time is reduced by 5 seconds on Steam. / sunnydaler
- kr3: reduces arrow_soldier_gryphon_guard flight time
- fixes cigumo/krli#139 - Catha hero spell does not sleep spider goddess / sunnydaler
- fixes cigumo/krli#142 - damage of Arcane Archers' Burst Arrows doesn't increase with upgrade. / sunnydaler
- fixes cigumo/krli#179 - Bloodletting Shot damages and chances / sunnydaler
- fixes cigumo/krli#95 - Hero XP issues
- fixes cigumo/krli#92 - hero rally point change and skill cooldown / kevin32
- fixes cigumo/krli#178 - Arcane Sentinel deals more damage on Steam. / sunnydaler
- fixes cigumo/krli#63 - Cloud Stalkers: Druids can target them while flying / SealDarklight
- fixes cigumo/krli#120 - Green Warden upgrade for Reinforcements spell doesn't change Reinforcements appearance / Dri
- fixes cigumo/krli#280 - The sound of Crystal Serpent rolling at the lake surface is missing / sunnydaler
- fixes cigumo/krli#281 - Poison affliction stops while moving / sunnydaler
- fixes cigumo/krli#283 - blighter range attack still hits soldiers if they move / sunnydaler
- fixes cigumo/krli#285 - No Faery Dragon Aerie in The Crystal Lake Heroic / sunnydaler
- fixes cigumo/krli#282 - Eldritch Doomed Hoplite summons cutthroats while exploding.
- kr3: fixes son of mactans poison damage value / sunnydaler
- fixes cigumo/krli#288 - Mactan's SFX still can be heard even after she is clicked. / sunnydaler
- fixed cigumo/krli#290 - golem should not show explode blood / PitNata
- fixes cigumo/krli#291 - stage 9 candy house witch click rect overlaps door / sunnydaler
- fixes cigumo/krli#286 - some of Gryphon Rider's sound effects are missing. / sunnydaler
- fixes cigumo/krli#99 - Young Ashbite can't be placed off the path or over cliffs / kevin32
- fixes cigumo/krli#62 - Young Ashbite damage / SealDarklight
- kr3: fixes hero_elves_denas sybarite trigger health points
- kr3: fixes soldier_baby_ashbite idle animation transition
- kr3: fixes soldier_baby_ashbite shoot sound timing
- implements cigumo/krli#86 - adds setting for pauseing game when switching to other window, disabled by default (see settings.lua)
- kr3: fixes eb_gnoll causing max damage when flailing the ground (related to cigumo/krli#72)
- fixes cigumo/krli#100 - Young Ashbite does not make any sound when you open the Red Dragon Egg. / kevin32
- fixes cigumo/krli#108 - no sound effect when Awok huts are repaired. / kevin32
- fixes cigumo/krli#229 - Timewarped enemies can bleed / THWeaver
- fixes cigumo/krli#77 only for rock type - towers targeting enemies in faerie trails / kevin32
- fixes cigumo/krli#278 - Arch-druid henge triggers but interrupts shot when enemy is still out of range / DarkSide
- kr3: interrupts enemy_satyr_hoplite from spawning if killed before the sound is made
- fixes cigumo/krli#145 - Unstable Magic BLAST pop not shown / sunnydaler
- fixes cigumo/krli#153 - hero spell notification comma / THWeaver
- fixes cigumo/krli#277 - sorcerer's stone crystal does not buff high elven tower / sunnydaler
- fixes cigumo/krli#245 - Twilight Avenger Encyclopedia picture / sunnydaler
- fixes cigumo/krli#210 - arivan elemental storm not damaging flying units / Oamlair
- kr3: fixed typo in hero_faustus enervation attack sound
- fixes cigumo/krli#217 - Faustus use Enervation on non magical enemies / sunnydaler
- fixes cigumo/krli#205 - Mobile Eridan's Arrow Volley is affected by Porcupine. / sunnydaler
- kr3: fixes arachnomancer should not explode
- fixes cigumo/krli#220 - Gnoll Burner's ranged attack less damage in Steam / sunnydaler
- kr2: fixes bloodshells being drilled
- fixes cigumo/krli#167 - arch druid upgrades appear over crystal serpent freeze / THWeaver
- fixes cigumo/krli#166 - arch druid upgrades appear over crystal serpent freeze / THWeaver
- cigumo/krli#158 - Catapults cant be damaged while moving / THWeaver
- moves hero_faustus to Z_FLYING_HEROES, mod_dps uses target z
- fixes cigumo/krli#237 - Gnoll Burner's ranged attack leaves no flame on Faustus' body
- fixes cigumo/krli#239 - Reg'son's Eldritch Slash damage is incorrectly described / sunnydaler
- fixes cigumo/krli#240 - Twilight Evoker's ranged attack is faster on Steam / sunnydaler
- fixes cigumo/krli#243 - Steam Faery Dragons do not attack Gloomies and crystallization lasts shorter than the description. / sunnydaler
- kr3: fixes gnome garden poison damage too high
- fixes cigumo/#238 - Venom Vine's poison damage varies on Steam. / sunnydaler
- fixes cigumo/krli#206 - reinforcements running in place when blocked enemy dies / VirtualTT
- fixes cigumo/krli#224 - Catha's Pixie Warriors do not spread out immediately / THWeaver
- fixes cigumo/krli#187 - Gnoll Blighter's ranged attack speed is faster on Steam / sunnydaler
- fixes cigumo/krli#193 - Forest keepers seems to have their own reloading time for Eerie Gardener / sunnydaler
- debug: improves in-game key shortcuts display
- fixes cigumo/krli#273 - avenger cursing banshees / sunnydaler, PitNata
- fixes cigumo/krli#235 - Steam Ettin has a higher health regeneration rate. / sunnydaler
- fixes cigumo/krli#149 - hero room overlay / THWeaver
- fixes cigumo/krli#163 - defeat tips text too small / THWeaver
- fixes cigumo/krli#250 - duplicated gloomies are sometimes spawned with 0 health / VirtualTT
- desktop: patches infobar to allow clicking through it (see cigumo/krli#274)
- fixes cigumo/krli#254 - option labels in main menu are cropped / VirtualTT
- fixes cigumo/krli#255 - Encyclopedia wrong descriptions (pulls upgrade data to show encyclopedia now)
- fixes cigumo/krli#258 - Renegades not affected by Blessing of Elynie on Steam
- fixes cigumo/krli#259 - Golden Longbows should have all attacks affected by Obsidian
- fixes cigumo/krli#269 - Regson heal balls have trouble following / sunnydaler
- fixes cigumo/krli#180 - Renegade Post is immune to Scourger banshee on Steam / sunnydaler
- fixes cigumo/krli#168 - Banshees multiple issues
- fixes cigumo/krli#251 - Reg'son is healed after an enemy is turned into bunny / VirtualTT
- fixes cigumo/krli#262 - Scourger instakill from pixie produces banshee / sunnydaler
- fixes cigumo/krli#261 - Scourger banshee consumed by Reg'son / sunnydaler
- closes #301 - implements retina display for macOS
- kr3-desktop/map: fixes river and waterfall animations
- fixes #267 - floating rocks in map disappear after returning from stage
- fixes cigumo/krli#228 - Arivan won't summon his protecting rocks and gnoll torch hits him / sunnydaler, TomikPlay
- fixes cigumo/krli#231 - Arivan's damage type differences
- fixes cigumo/krli#264 - tower tooltip overlaps when displayed below menu
- refactors mute on initial insert for towers that start in the level
- fixes #292 - max stars for R1
- fixes #297 - gnoll burner missing texture
- fixes cigumo/krli#257 - "Level_up.ogg" sound is missing at the start of any challenge. #257
- fixes cigumo/krli#183 - Eldritch Doom's sound effect is slightly out of sync / sunnydaler
- fixes cigumo/krli#75 - mega_spawner wave not interrupted
- fixes cigumo/krli#204 - issues with dust trailes, teleport and freeze
- mod_teleport: moves ignore_damage to queue/dequeue
- fixes cigumo/#266 - Webspitter Spider can web Vez'nan's Demon / sunnydaler
- fixes cigumo/krli#130 and cigumo/krli#64 - timelapse crashes or makes enemies invisible / Truteal, SealDarklight
- fixes cigumo/krli#265 - Regson ultimate interrupted by teleport and enemy stunned / sunnydaler
- fixes cigumo/krli#119 - Arivan's Elemental Storm causes enemies to be freezed forever / Dri
- fixes cigumo/krli#175 - teleporting does not jump paths back / THWeaver
- fixes cigumo/krli#196 - Timewarped enemies are not destroyed upon Malicia's defeat / THWeaver
- mitigates cigumo/krli#103 - ice staying on the screen / kevin32
- fixes cigumo/krli#253 - Magic tower teleport seems to interrupt Wild Magus explosion spell. / VirtualTT
- kr3-desktop: fixes stage 10 background
- mitigates cigumo/krli#247 - Melee heroes get stuck if they stand on the gap between islands / sunnydaler
- fixes cigumo/krli#219 - stage background glitches / sunnydaler
- fixes cigumo/krli#68 - Bravebark's spell Nature's Wrath crash sometimes / CXF
- fixes cigumo/krli#91 - it seems that Bravebark's Branchball can kill bosses. / kevin32
- fixes #298 - stage 1 birds
- fixes cigumo/krli#236 - Gnoll Blighters can ranged attack Faustus
- fixes cigumo/krli#232 - Xin healing ability description is wrong / sunnydaler
- fixes kr2 halloween abomination doing explosive instead of true damage
- fixes golem doing explosive damage instead of pyisical / sunnydaler
- fixes denas sybarite heal points / sunnydaler
- fixes cigumo/krli#233 - bravebark springsap healing amount is bugged / sunnydaler
- fixes arivan icy prison damage description
- fixes cigumo/krli#225 - brave little tailor achievement always happens on heroic / Oamlair
- fixes cigumo/krli#109 - Ace of Spades achievement always happens on stage5 iron challenge / kevin32
- fixes cigumo/krli#222 - Encyclopedia Bladesinger Hall icons swapped
- fixed cigumo/krli#218 - Obsidian heads upgrade affects all arrows / sunnydaler
- fixes cigumo/krli#188 - Sylvan Curse's cooldown is a little shorter on Steam / sunnydaler
- fixes cigumo/krli#195 - Heretic's Grip of Darkness seems to have no soldier limit / sunnydaler
- mitigates cigumo/krli#213 - mactans requires double click to stop webbing / sunnydaler
- fixes cigumo/krli#214 - arachnomancer attack rate slower on steam / sunnydaler
- fixes cigumo/krli#197 - Typo with Gnome Garden / THWeaver
- fixes cigumo/krli#215 (removes description) - only boomshroooms deal shroom explosion damage / sunnydaler
- fixes cigumo/krli#181 - Reg'son's Vindicator difficult to aim on Perython
- fixes cigumo/krli#198, cigumo/krli#70 - selected enemy entering a faerie path leaves a selection marker / THWeaver
- fixes cigumo/krli#199 - Gnoll Gnawers starts pack leader with only 2 enemies nearby / sunnydaler #199
- fixed cigumo/krli#185 - Shroom game speed is slower on Steam / sunnydaler
- fixes cigumo/krli#189 - Fiery Nut's cooldown is shorter on Steam / sunnydaler
- fixes cigumo/krli#191 - Weirdwood fires way slower on Steam / sunnydaler
- fixes cigumo/krli#192 - Faustus attacks faster on Steam / sunnydaler
- fixes hero_faustus animation transitions sync
- fixes cigumo/krli#208 - clobber sound effect missing / sunnydaler
- fixes cigumo/krli#211 - forest keeper normal spear has sound of arrow / sunnydaler
- fixes cigumo/krli#132 - Satyr Hoplite summon spells stop working at some point / VirtualTT
- fixes cigumo/krli#134 - Fungus Breeders not showing transform animation / sunnydaler
- fixes cigumo/krli#136 - Eridan does not heal when he is ranged-attacking / sunnydaler
- soldier_veznan_demon should ignore enemy_mantaray, fixes facehug offsets
- fixed cigumo/krli#202 - Golden Longbows mark animation has wrong shoot angle
- fixes cigumo/krli#200 - Arivan attacks on Perythons will mostly miss. / sunnydaler
- fixes cigumo/krli#140 - Arcane Archers' Burst Arrows does not hit Perython / sunnydaler
- fixes Dogfight ace achievement cigumo/krli#65 - Broken achievements / SealDarklight
- fixes Vorpal Blade achievement cigumo/krli#65 - Broken achievements / SealDarklight
- fixes cigumo/krli#90 - Music stops playing on the loading screens. / kevin32
- fixes cigumo/krli#116 - No music in the credits. / Dri #116
- fixes cigumo/krli#124 - volume levels not saved / Shad0WeN
- fixes cigumo/krli#138 druid tower range upgrade not working / sunnydaler
- fixes cigumo/krli#146 - Wild Magus's damage does not incrementally increase / sunnydaler
