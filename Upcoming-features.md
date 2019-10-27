This is a list of features which have been confirmed to be added to the BEE2.4, but have not yet been released.

## Implemented for next release
These features are fully implemented, and will be included in the next pre-release.

- Add a "no respawn" signage, created by Libbybapa
- Add an itemvar to disable laser collision
- Add an itemvar to auto-wake reflection cubes, preventing them from being left floating in the air.
- Add "Fifteen Acres of Broken Glass" as a music track
- Add new 50s signages, created by Wii2
- Allow controlling whether infinite pellet launchers will replace their pellet if it is destroyed
- Tweaks to Clean corridor 5
- Add selection meshes for several models that were missing them
- Add a 4x4 wall material for Portal 1, created by Konclan
- Add protruding effects on custom fizzler editor models, to show the type and effects ([#3121](https://github.com/BEEmod/BEE2-items/issues/3121))
- Switch several UI elements to match Windows theming, instead of always using classic versions
- Reset Package Cache no longer requires restarting BEE2
- Skip over non-existent game folders, preventing the BEE2 from crashing when a game is uninstalled or moved ([#1156](https://github.com/BEEmod/BEE2-items/issues/1156))

## In Progress
These features are in development, but have no planned version.

- Tiling system - rebuild geometry generation to occur entirely in the compiler ([#1181](https://github.com/BEEmod/BEE2.4/issues/1181), [`geometry`](https://github.com/BEEmod/BEE2.4/tree/geometry))
- The ability to change the fizzler type of the Standing and Reclined Fizzlers by connecting the respective fizzler type.
  - This was originally implemented for Pre-Release 27, but was removed for the final release because it could not be finished in time.
- Large Glass Panel ([#466](https://github.com/BEEmod/BEE2-items/issues/466), [#488](https://github.com/BEEmod/BEE2-items/issues/488), [`glass_pan`](https://github.com/BEEmod/BEE2-items/tree/glass_pan))
  - A version of the standard Glass Panel with one large tile instead of four smaller ones.
  - Comes in 1x1 and 1x2 variants.
- Auto-generated Decorations ([BEE2.4#414](https://github.com/BEEmod/BEE2.4/issues/414), [`decoration`](https://github.com/BEEmod/BEE2.4/tree/decoration))
  - Relies on the tiling system mentioned above
- Breakable Glass ([#898](https://github.com/BEEmod/BEE2-items/issues/898), [`breakable_glass`](https://github.com/BEEmod/BEE2-items/tree/breakable_glass))
- Slow Crusher ([#95](https://github.com/BEEmod/BEE2-items/issues/95), [`slow_crusher`](https://github.com/BEEmod/BEE2-items/tree/slow_crusher))
- Zapper from Portal: Still Alive ([#2179](https://github.com/BEEmod/BEE2-items/issues/2179), [`zapper`](https://github.com/BEEmod/BEE2-items/tree/zapper))

<!-- These aren't really being worked on right now.
### Styles
- [[Refurbished]] (in development)
- [[Art Therapy]] (in development)
- [[Wheatley (style)]]
-->

## Long-term
These larger features will be slowly implemented across several versions.

- Reimplement all BEE2.2.5 and tspenAddons items. ([#95](https://github.com/TeamSpen210/BEE2-items/issues/95))
<!-- Not being worked on at the moment
- Most items and the style from Blue Portals will be implemented into BEE2.4, but will need to use the Anniversary Edition assets when they are released. ([#2139](https://github.com/BEEmod/BEE2-items/issues/2139))
-->