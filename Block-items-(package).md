**Block Items** is a package in the BEE2.4 Default Pack, known internally as `BEE2_BLOCKS`. It contains all of the block items, such as Partial Blocks. All items in this package occupy no space in the editor, unless otherwise specified.

This package was previously known as **Decorations**.

## Contents

### Items

**Angled Blocks**

*Main article:* [[Angled Blocks]]

Angled blocks available at angles of 30, 45, and 60 degrees. These use the color of the surface they are placed on, unless Start Reversed is checked.

**Angled Corner Blocks**

*Main article:* [[Angled Corner Blocks]]

Identical to Angled Blocks, but in an outside corner.

**Half Wall**

*Main article:* [[Half Wall]]

An item flat against the surface which is half white, half black. Button type switches to two other types - a centered half wall and + wall. On black surfaces, this uses the opposite of the model.

**Partial Blocks**

*Main article:* [[Partial Blocks]]

Three different sized blocks which can be selected using Button Type. Weighted is a 128x64x64 unit block, Cube is a 64x64x64 unit block, and Sphere is a 128x32x32 unit block. These use the same color as the surface they are placed on, unless Start Reversed is checked.

**Flat Blocks**

*Main article:* [[Flat Blocks]]

Three flat blocks, with Button Type to choose the height. Weighted is a 1/4 block, Cube is a 2/4 block, and Sphere is a 3/4 block. These use the same color as the surface they are placed on, unless Start Reversed is checked.

**Surface Marker**

*Main article:* [[Surface Marker]]

Marks a surface as important, by adding checkerboards, or the texture behind autoportals. Does not add a placement helper.

**Cutout Tile**

*Main article:* [[Cutout Tile]]

Place two at opposite corners, and connect them. Destroyed floor tiles will be generated in the region between the two items. These are always non-portalable, and don't accept much gel. Can be placed on the ceiling, but doesn't work there.

**1/4 Wall**

*Main article:* [[1/4 Wall]]

A wall which takes up 1/4 of a voxel, and can be resized like glass. Start Reversed controls portalability. This item occupies space in the editor, because of a limitation of the PeTI.

**Window Items**

*Main article:* [[Window Items]]

A 1/4 wall which isn't resizeable like glass, and has a window in it. The position and shape of this window is determined by Button Type. Weighted is a 64x128 unit window, Cube is a center-positioned 64x64 window, and Sphere is a bottom-positioned 64x64 window.