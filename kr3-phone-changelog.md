# Changelog - Kingdom Rush Origins | Android

## kr3-phone kr3-phone-4.0.10 (2019-05-01)
- fixes crash after upgrade a saved game with Wilbur selected
- fixes cigumo/krli#818 - paths too short in phone

## kr3-phone kr3-phone-4.0.09 (2019-04-26)
- fixes cigumo/krli#813 - Units belly hugged by mantaray /sunnydaler
- fixes cigumo/krli#814 - facebook and twitter links are interchanged /sunnydaler
- mitigates cigumo/krli#809 - young ashbite can't target mantarays properly /sunnydaler
- all-phone: changes default language to the one reported by the android device
- all-phone: updates NotoSansCJK fonts to include Yen and Won symbols
- kr2-phone: adds offerall for players that bought them at some point
- kr3-phone: adds offerall to offerall4 for player that bought them at some point

## kr3-phone kr3-phone-4.0.07 (2019-04-20)
- image_db: implements parallel image file loading and image/canvas creation
- image_db: adds garbage collection between canvas loads to clean up images faster
- fixes cigumo/krli#804 - hero room: default skill cannot be trained before clicking it / reaperz
- desktop: disable image_db canvas usage by default for desktop versions
- fixes cigumo/krli#799 - Shroom game's pattern when idle
- fixes cigumo/krli#803 - stars alignment in victory screens / reaperz
- fixes cigumo/krli#802 - can't see the full waves name if you are zoomed out / reaperz
- storage_mappings: adds missing seen kr3 bosses import keys

## kr3-phone-4.0.06 (2019-04-19)
- fixes cigumo/krli#800 - stage 15 boss fight pan/zoom does not work
- image_db: uses canvas instead of images to store textures (IMPORTANT CHANGE)
- kr3-phone: flops arrow and decal_arrow

## kr3-phone-4.0.05 (2019-04-18)
- kr3-phone: fixes restore of saved endless scores
- kr3-phone: fixes hero restore from saved inapps
- mitigates cigumo/krli#790 - achievements not kept when upgrading /sunnydaler
- kr3-phone: sorted storage_mapping for achievements
- fixes cigumo/krli#755 - Renegades' ranged attack cooldown /sunnydaler
- kr3: extends grids for stages that have up/down paths to fit mobile screens
- fixes cigumo/krli#770 - If a tower is selected before being disabled, it is possible to upgrade it. /sunnydaler
- fixes cigumo/krli#780 - Young Ashbite's rally is limited in mobile / sunnydaler
- fixes cigumo/krli#765 - Renegades is placed wrong /sunnydaler
- fixes cigumo/krli#773 - Shadow Champ triggers "The bigger they are..." achievement / AerisDraco
- fixes cigumo/krli#767 - Avenger's pic in the Encyclopedia  / sunnydaler
- fixes cigumo/krli#794 - encyclopedia and notification images frame border glitches / Echo
- fixes cigumo/krli#774 - quit screen from main menu does not cover borders in wide screens
- fixes wave_db prog_factor for megaHealth
- fixes cigumo/krli#784 - endless gnawers become immune in wave 22 / sunnydaler
- fixes missing waterfall sound in stage endless 1
- fixes cigumo/krli#785 - endless big gnoll stops throwing net / sunnydaler
- fixes cigumo/krli#783 - twilight boss stops casting shield after some waves / sunnydaler
- fixes cigumo/krli#786 - catapults never appears in endless / sunnydaler
- fixes cigumo/krli#792 - cannot upgrade forest keepers / Echo

## kr3-phone-4.0.04
- build-android.sh: allows building 32 and 64 bit bytecompiled apk/obb sets
- kr3-phone: bumps to 4.0.03
- all-phone: prevents crash when hero skill from slot is unknown
- kr3-phone: fixes storage_mapping for heroes.status.hero_elves_archer.skills.multishoot

## kr3-phone-4.0.01 
- updates dist documentation and scripts
- fixes cigumo/kr-love#745 - exclamation mark doesn't go away /sunnydaler
- kr3-phone: adds power button block
- kr3-desktop: moves power button block styles to data file
- fixes cigumo/krli#744 - achievement notifying sound but pop up is not shown for boss battles /sunnydaler
- all: moves achievement sound from game to game_gui and only play it when hud is shown
- kr3: prevents eb_drow_queen from entering infinite loop when killed by damage in intermediate loops
- fixes cigumo/krli#751 - Wrath of Elynie doesn't kill the enemies spawned after it was casted. /sunnydaler
- fixes cigumo/krli#454 - Eridan has dead distance between melee and ranged / TomikPlay
- fixes cigumo/krli#712 - Lava Fireball explosion disappears /sunnydaler
- fixes cigumo/krli#715 - Zealot HP is the same in all difficulty modes /sunnydaler
- kr3: fixes GS.difficulty_enemy_hp_max_factor where 1 is normal
- fixes cigumo/krli#714 - Catapult HP /sunnydaler
- fixes cigumo/krli#717 - ranged hold advance delays death test /sunnydaler
- mitigates cigumo/krli#724 - Redcap Death Strike and regeneration /sunnydaler
- fixes cigumo/krli#727 - Young Ashbite's Blazing Breath damage /sunnydaler
- fixes cigumo/krli#735 - Burning sound effect for Liquid Fire /sunnydaler
- upload-steam-achievements.lua: changes loadstring to load, improves documentation
- fixes cigumo/krli#719 - Phoenix Ultimate CD is wrong /sunnydaler
- fixes cigumo/krli#722 - Catha: Pixie's Curse should affect their melee attacks /sunnydaler
- fixes cigumo/krli#730 - No sfx when Alleria respawns /sunnydaler
- fixes cigumo/krli#750 - Gem of Timewarp doesn't affect enemies near the entrance. /sunnydaler
- all-phone: fixes infobar crash for reinforcements/thunder selection
- kr3-phone: fixes tower menu border for tw_buy_attack, checkbox for power upgrades
- fixes cigumo/krli#743 - game crashes when gnome garden selected /sunnydaler
- fixes cigumo/krli#746 - reinforcement names with random names not showing
- kr3-phone: extends top paths in stage 15
- fixes cigumo/krli#749 - Rod of Dragon can be placed off the path /sunnydaler
- kr3-phone: updates stage18 bg
- kr3-phone: fixes build and texture packer
- kr3-phone: adds iphonehd_etc1 textures

## kr3-phone-4.0.0-alpha 
- first phone alpha release
