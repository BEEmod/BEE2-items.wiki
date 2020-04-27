This is a list of features which have been confirmed to be added to the BEE2.4, but have not yet been released.


## Implemented for next release
These features are fully implemented, and will be included in the next pre-release.

- Tiling system - rebuild geometry generation to occur entirely in the compiler ([#1181](https://github.com/BEEmod/BEE2.4/issues/1181), [`geometry`](https://github.com/BEEmod/BEE2.4/tree/geometry))
- Quarter Tile - An item that allows inverting the color of a specific 32x32 tile within a block, to make custom tile patterns.

## In Progress
These features are in development, but have no planned version.

- The ability to change the fizzler type of the Standing and Reclined Fizzlers by connecting the respective fizzler type.
- Large Glass Panel ([#466](https://github.com/BEEmod/BEE2-items/issues/466), [`glass_pan`](https://github.com/BEEmod/BEE2-items/tree/glass_pan))
	- A version of the standard Glass Panel with one large tile instead of four smaller ones.
	- Comes in 1x1 and 1x2 variants.
- Various larger features relying on the new tiling system:
	- Auto-generated Decorations ([BEE2.4#414](https://github.com/BEEmod/BEE2.4/issues/414), [`decoration`](https://github.com/BEEmod/BEE2.4/tree/decoration))
	- Generating Old Aperture/Art Therapy maps directly inside of the sphere/reservoir, instead of using a 3D skybox.
- Breakable Glass ([#898](https://github.com/BEEmod/BEE2-items/issues/898), [`breakable_glass`](https://github.com/BEEmod/BEE2-items/tree/breakable_glass))
- Slow Crusher ([#95](https://github.com/BEEmod/BEE2-items/issues/95), [`slow_crusher`](https://github.com/BEEmod/BEE2-items/tree/slow_crusher))
- Zapper from Portal: Still Alive ([#2179](https://github.com/BEEmod/BEE2-items/issues/2179), [`zapper`](https://github.com/BEEmod/BEE2-items/tree/zapper))
- Art Therapy style ([Art Therapy labeled issues](https://github.com/BEEmod/BEE2-items/issues?q=is%3Aissue+is%3Aopen+label%3A%22Art+Therapy%22), [`art_therapy`](https://github.com/BEEmod/BEE2-items/tree/art_therapy))

## Long-term
These larger features will be slowly implemented across several versions.

- Reimplement all BEE2.2.5 and tspenAddons items. ([#95](https://github.com/TeamSpen210/BEE2-items/issues/95))