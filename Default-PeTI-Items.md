
This is a list of items in the default PeTI, which link to their respective pages on the Valve Developer Wiki. Bold items have been functionally modified from their original versions (see [Modified Items](https://github.com/TeamSpen210/BEE2-items/wiki/Default-PeTI-Items#Modified-Items) section).

## Items

- [Buttons](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Button)
- [**Cubes**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Cube)
- [**Tractor Beam**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Tractor_Beam)
- [**Faith Plate**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Faith_Plate)
- [Light Bridge](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Light_Bridge)
- [**Stairs**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Stairs)
- [Fizzler/Laserfield](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Wall_Hazards)
- [**Glass/Grating**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Glass)
- [**Piston Platform**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Piston_Platform)
- [Laser Emitter](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Laser_Emitter)
- [Laser Catcher](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Laser_Catcher)
- [Laser Relay](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Laser_Relay)
- [Reflection Cube](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Reflection_Cube)
- [**Glass Panel**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Glass_Panel)
- [**Angled Panel**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Angled_Panel)
- [Flip Panel](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Flip_Panel)
- [**Observation Room**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Observation_Room)
- [Turret](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Turret)
- [Deadly Goo](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Deadly_Goo)
- [Light Strip](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Light_Strip)
- [**Gel**](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Gel)

### Mandatory "Locked" Items

These items cannot be deleted or duplicated by default. The "Unlock Default Items" [[stylevar|Stylevars and Itemvars]] can be enabled to allow this, but this can have weird results and is not recommended unless [one of them disappeared](https://github.com/BEEmod/BEE2-items/issues/1321) and you are replacing it.

- [Large Observation Room](https://developer.valvesoftware.com/wiki/Portal_2_Puzzle_Maker/Observation_Room#Large_Observation_Room)
- Entry Door - The entrance to the chamber. The entry corridor chosen in the BEE2 app will be used here.
- Exit Door - The  exit to the chamber. The exit corridor chosen in the BEE2 app will be used here.

## Modified Items

These items are modified by the BEE2.4.

### Angled Panel

Angled Panels now use a special texture instead of the wall surface. On white walls it uses a 'H' shaped pattern, and on floors it uses a checkerboard. Faith Plate targets will now be visible if placed on top of the Panel item. Angled panels with no connections use a "static" model, saving on entity count.

### Observation Rooms
Small Observation Rooms can now be placed on the floor or ceiling. If this is done, they will switch to an alternate layout to accommodate. On the floor the glass is placed in the roof of the observation room. On the ceiling the room is replaced by a set of lights behind glass.

### Piston Platforms
Piston Platforms now have a Cube Type property, which adds a portalable/non-portalable surface. It also has a new *Auto-Drop* property, and different operation logic:

|           | Auto-Drop | No Auto-Drop |
| --------- | --------- | ----------- |
| Inputs On | Player toggles | Moves |
| Inputs Off | No effect | No effect |
| No Inputs | Player toggles | Static |

If the piston is "Static", it will use very few entities and be cheap to place.

### Stairs
Stairs now have a _Start Reversed_ option. If enabled, the stairs will be portalable. Note that portals can only be placed on the stairs when retracted. If no inputs are connected, the panel-style stair will be replaced with a solid variant.

### Glass/Grating
Glass and Grating are able to be placed onto other Glass and Grating.

### Cubes
Cubes and Droppers have been given a timer property. This will allow you to link a cube to a dropper. When the cube is destroyed, it will respawn from the dropper.

### Funnels
Excursion Funnels emit a small amount of light, and can have their speed adjusted through the Item Properties window.

### Gel
Gel Droppers have had their editor collisions modified, allowing items to be placed on the bottom 1/4.

### Faith Plate
Faith Plates can be toggled on/off.