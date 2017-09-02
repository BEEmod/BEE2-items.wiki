A **Stylevar**, or Style Variable, is an option in the BEE2 which can be used to change things on a style. Stylevars can be configured using the Style Properties window in the lower-right. The BEE2 has 12 stylevars as of Pre-Release 21.5, with more coming in each update.

## Stylevars

### All styles

- Multiverse Cave - Adds workshop Cave Johnson lines at the start of the map when published. Unlike normal voicelines, Multiverse Cave lines will play on map start, instead of playing when you enter the actual chamber.
- Prevent Portal Bump (fizzler) - Prevents placing portals across fizzler edges, or in tight spaces near fizzlers.
- Suppress Mid-Chamber Dialogue - Disables mid-chamber voicelines.
- Unlock Default Items - Allows you to delete, copy, and place the entry door, exit door, and large observation room. This should only be used for the large observation room, as having multiple or no entry and exit doors can have weird effects and will crash the game if you enable/disable co-op mode. It is useful if the original doors were duplicated or deleted accidentally for whatever reason.
- Allow Adding Goo Mist - Adds mist particles above goo in certain styles (Specifically Overgrown and Portal 1). Although this looks good, it can increase the entity count with large amounts of goo.
- Show Triggers In-Game - Makes triggers render when the map is compiled. Even if this is on, published maps will still have invisible triggers. 
- Pellets Destroy Cubes - Uses behavior from Rexaura to make [[High Energy Pellets|High Energy Pellet]] destroy cubes when hit. This behavior is needed for Cube Deflectors to work as they were in Rexaura.
- Restart When Reaching Exit - When enabled, the map will restart when exiting the chamber, like in the default PeTI. Disable this to examine the exit corridor and elevator. 

### Specific Styles Only

- Goo Debris - Adds junk, such as metal beams into goo.
    - **Available on:** Overgrown
- Door Cameras - Adds cameras above the entry and exit doors.
    - **Available on:** Clean, Portal 1
- Open Enrichment Sphere - The upper parts of the enrichment sphere have been destroyed, showing the test shaft and the sphere above. This option greatly increases compile times, however.
    - **Available on:** 1980s
- Use P1 Portal Gun - Uses the Portal 1 portal gun model and sounds in SP. It is cleaner and has different animations.
    - **Available on:** Portal 1

### Removed

- Prevent Portal Bump (glass) - "*It was originally going to help block portal shots across glass, but you really need to remove the portal surface around the glass to make that work properly.*" - TeamSpen210
- Use Worldportal Light Strips - The rendering breaks if more than 4 portals are rendered on-screen at once. "*Yep, it wasn't a good idea. I'll redo it to actually be holes in the wall* [generated automatically by the compiler], *that'll work much better.*" - TeamSpen210

### Mentioned

**To-do:** Add other mentioned stylevars to this list

- BTS Transition Entry / BTS Transition Exit ([#607](https://github.com/TeamSpen210/BEE2-items/issues/607)) \- Would use a special entry/exit corridor which allows you to trasition to/from BTS levels. TeamSpen210 has mentioned that this would be two stylevars, not corridor options.

##Gallery

![image](https://cloud.githubusercontent.com/assets/19228201/15524782/fa5cec24-21d9-11e6-8c50-cae4c66b6980.png)

The Style Properties window in Pre-Release 20.