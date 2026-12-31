# Changelog

### [2.2.4](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.2.4) (Minecraft 26.4-26.4.1+)

- Fixed players being unable to connect to servers if they don't have the mod installed as well (#29). 

### [2.2.3](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.2.3) (Minecraft 26.4)

- Updated to 26.4.
- Whether mobs place Frosted Ice and damage Brittle Ice is now controled by the `convenient_mobgriefing:lenient_griefing` game rule, with their individual overrides being `convenient_mobgriefing:lenient_griefing.override.mob_enchantments_place_blocks` and `convenient_mobgriefing:lenient_griefing.override.mobs_damage_brittle_ice`.
- Fixed Endermen ignoring `convenient_mobgriefing:mob_griefing.override.endermen_move_blocks` since 26.3 (#27).

### [2.2.2](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.2.2) (Minecraft 26.2)

- Updated to 26.2.

### [2.2.1](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.2.1) (Minecraft 26.1-26.1.2)

- Updated to 26.1.

### [2.2.0](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.2.0) (Minecraft 1.21.11)

- Updated to 1.21.11.
- Individual behaviors can now be individually overriden on top of the four broad game rules, e.g. the `convenient_mobgriefing:lenient_griefing.override.mobs_pick_up_items` rule can be used to control whether mobs can pick up items independently of the `lenient_griefing` rule. See the mod description for more information.
- Renamed the game rules to match vanilla changes:
  - `lenientGriefing` is now `convenient_mobgriefing:lenient_griefing`.
  - `witherGriefing` is now `convenient_mobgriefing:wither_griefing`.
  - `dragonGriefing` is now `convenient_mobgriefing:dragon_griefing`.
  - Existing rule settings in 1.21.10- worlds automatically carry over when first opening a world in 1.21.11+.
- Effects of Wind Charges and similar explosions are now controlled by `lenient_griefing`.
- Fixed Ravagers destroying certain crops possibly being controlled by `mob_griefing` instead of `lenient_griefing`.

### [2.1.7](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.1.7) (Minecraft 1.21.10)

- Updated to 1.21.10.

### [2.1.6](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.1.6) (Minecraft 1.21.9)

- Updated to 1.21.9.

### [2.1.5](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.1.5) (Minecraft 1.21.6-1.21.8)

- Updated to 1.21.6.

### [2.1.4](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.1.4) (Minecraft 1.21.5)

- Updated to 1.21.5.

### [2.1.3](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.1.3) (Minecraft 1.21.2-1.21.4)

- Updated to 1.21.2.

### [2.1.2](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.1.2) (Minecraft 1.20.6-1.21.1)

- Updated to 1.20.6.
- Moved Ravagers breaking Pitcher Pods from `mobGriefing` to `lenientGriefing`.
- Moved the Weaving effect from `mobGriefing` to `lenientGriefing`.

### [2.1.1](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.1.1) (Minecraft 1.20.3-1.20.4)

- Updated to 1.20.4.
- Moved Ravagers breaking leaves from `mobGriefing` to `lenientGriefing` ([#14](https://github.com/A5b84/convenient-mobgriefing/issues/14)).
- Moved projectiles on fire litting TNT from `mobGriefing` to `lenientGriefing`.

### [2.1.0](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.1.0) (Minecraft 1.19.3-1.20.2)

- Added support for:
  - Allays picking up items ([#10](https://github.com/A5b84/convenient-mobgriefing/pull/10), [#11](https://github.com/A5b84/convenient-mobgriefing/issues/11), [#13](https://github.com/A5b84/convenient-mobgriefing/pull/13)) .
  - non-player entities melting Powder Snow when on fire.
  - projectiles from non-player entities:
    - breaking Chorus Flowers.
    - breaking Pointed Dripstone (Tridents).
    - litting Campfires (when on fire).
    - lowering Cauldron water level (when on fire).

### [2.0.2](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.0.2) (Minecraft 1.14-1.19.2)

- Slightly better compatibility with some mods (e.g. MiniTweaks, [#6](https://github.com/A5b84/convenient-mobgriefing/issues/6)).

### [2.0.1](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.0.1) (Minecraft 1.14-1.19.2)

- Fixed a crash on startup in 1.17 ([#5](https://github.com/A5b84/convenient-mobgriefing/issues/5)).

### [2.0.0](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v2.0.0) (Minecraft 1.14-1.16.5)

- Renamed the game rules to sound more natural:
    - ⚠️ Settings from older versions will be lost. Don't forget to change them again after updating or your world may go boom.
    - `mobGriefingLenient` -> `lenientGriefing`.
    - `mobGriefingWither` -> `witherGriefing`.
    - `mobGriefingDragon` -> `dragonGriefing`.
- Now requires [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api).
- Updated the icon.

### [1.1.4](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v1.1.4) (Minecraft 1.14-1.16.5)

- New icon
- Fixed an incompatibility with some mods ([#3](https://github.com/A5b84/convenient-mobgriefing/issues/3)).

### [1.1.3](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v1.1.3) (Minecraft 1.14-1.16.5)

- Lowered mixin priority, fixes potential incompatibility issues.

### [1.1.2](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v1.1.2) (Minecraft 1.14-1.16.5)

- Fixed a crash on startup in 20w22a and later.

### [1.1.1](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v1.1.1) (Minecraft 1.14-20w21a)

- Added `en_us` and `fr_fr` language files with rule names and descriptions (used in 20w17a and later), requires the [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) for localization to work.

### [1.1.0](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v1.1.0) (Minecraft 1.14-20w21a)

- Fixed a crash on startup in 20w17a and later.
- `mobGriefingPassive` has been renamed to `mobGriefingLenient`.
- Piglin bartering is now affected by `mobGriefingLenient`.
- Renamed the mod 'Convenient mobGriefing' because why not.

### [1.0.0](https://github.com/A5b84/convenient-mobgriefing/releases/tag/v1.0.0) (Minecraft 1.14-20w16a)

- Initial release.
