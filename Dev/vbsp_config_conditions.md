# Overview
`vbsp_config` is the main config file for the compiler. It defines all the transformations which occur, and all the options set in items. The final file is produced by joining together all the sub-files in each item, style, and other object as appropriate. There are many top-level blocks, all with different purposes.

#Conditions
Conditions are the primary means of modifying items and instances. Conditions effectively work like basic IF statements, where Flags refer to the various conditions required to succeed, and Results define the outcome. The syntax is:  

	"Conditions"
		{
		"Condition"  
			{
			"Priority" "0" 
			"flag1"	"value"  
			"flag2"	"value"  
			"result"  
				{  
				"Result1"	"value"
				"Result2"
					{
					...
					}
				} 
			"else"
				{
				"Result1"	"value"
				"Result2"
					{
					...
					}
				}
			} 
		"Condition"
			{
			...
			}
		}
All of the toplevel Flags must evaluate to true for the condition to be executed. Every instance in the map has each condition evaluated on it. Some results will be removed if they can only be executed once. If no results are left, the condition itself is deleted. If no flags exist, the condition always executes. If the condition has an `else` block, that section will be executed instead if the condition flags fail. 

Two special results are the `Condition` and `Switch` results. `Condition` tests a sub-condition after the parent succeeds. This allows for trees of decisions to be performed. `Switch` tests a single flag with multiple configurations, and exectutes different results for each.  As a special case, `Condition`, `ElseCondition`, `Switch` and `ElseSwitch` can be placed on the same level as a `Result` block to reduce excessive indentation in files. The `Else` form triggers if the condition fails instead.

##Special Filenames:
In most `vbsp_config` values, special names can be used to refer to instances set in editoritems, so the same config can apply to multiple editoritems. This takes the form:
	`<ITEM_ID:1,2>, <ITEM_ID_2:standard>`
The numbers match the number set in the `Instances` section of editoritems. Leave out the numbers and colon to refer to all of a certain ID. In a value, multiple item IDs can also be given. Depending on the function, some items may accept only one instance filename (if setting a value) or multiple (if filtering). For some item types, certain keywords can be used instead of (or in conjunction with) subtype indexes:

* Cube: `standard`, `companion`, `comp`, `reflect`, `reflection`, `laser`, `sphere`, `edgeless`, `ball`, `franken`, `monster`
* Floor Button: `weighted_`, `floor_`, `cube_`, `sphere_`, `ball_` and `edgeless_` in `white` and `black` versions for each specific variant. `btn_weighted` etc select the two colors of that type. `btn_black` and `btn_white` select the buttons of that color.

In addition, there are a number of special predefined name lists (delimited by `[square brackets]`). These are used to identify things like the elevators, instead of remembering the specific indexes and item IDs:
* `[glass_128]`
* `[glass_left_corner]`
* `[glass_left_short]`
* `[glass_left_straight]`
* `[glass_left_convex_corner]`
* (Also `glass_right_` and `glass_` versions of the above)
* `[coopExit]`: Coop Disassembly Room
* `[coopEntry]`: Coop Spawn Room (inside the main map)
* `[elevatorEntry]`, `[spEntry]`: Entry Elevator
* `[elevatorExit]`, `[spExit]`: Exit Elevator
* `[spExitCorr]`
* `[spEntryCorr]`: SP entry corridors
* `[coopCorr]`: Coop exit corridors:
* `[indPanCheck]`
* `[indPanTimer]`
* `[indPan]`: Both indicator panel types
* `[entry_frame]`: Black/white door frames
* `[exit_frame]`: Black/white door frames at the exit.
* `[white_frames]`: White frames only
* `[black_frames]`: Black frames only

<!-- Don't edit below here. This is generated from text in the compiler code. -->

# MetaConditions
#### `"find_panel_locs"` (-1000):

Find the locations of panels, used for FaithBullseye.

#### `"find_indicator_panels"` (-1000):

We need to locate indicator panels, so they aren't overwritten.
    

#### `"link_cubes"` (-750):

Determine the cubes set based on instance settings.

This sets data, but doesn't implement the changes.

#### `"add_fizz_borders"` (-250):

Generate overlays at the top and bottom of fizzlers.

This is used in 50s and BTS styles.

#### `"fix_fizz_models"` (-200):

Fix some bugs with fizzler model instances.
This removes extra numbers from model instances, which prevents
inputs from being read correctly.
It also rotates fizzler models so they are both facing the same way.

#### `"fizzler_out_relay"` (-200):

Link fizzlers with a relay item so they can be given outputs.

#### `"res_find_potential_tag_fizzlers"` (-110):

We need to know which items are 'real' fizzlers.

This is used for Aperture Tag paint fizzlers.

#### `"static_pan"` (-100):

Switches glass angled panels to static instances, if needed.

#### `"set_barrier_frame_type"` (-50):

Set a $type instvar on glass frame.

This allows using different instances on glass and grating.

#### `"mon_remove_bullseyes"` (-5):

Remove bullsyes used for cameras.

#### `"fix_catapult_targets"` (0):

Set faith plate targets to transmit to clients.

This fixes some console spam in coop, and might improve trajectories
for faith plates.

#### `"set_elev_videos"` (50):

Add the scripts and options for customisable elevator videos to the map.

#### `"add_voice"` (100):

Add voice lines to the map.

#### `"add_fog_ents"` (100):

Add the tonemap and fog controllers, based on the skybox.

#### `"mon_camera_link"` (150):

Link cameras to monitors.

#### `"anti_fizz_bump"` (200):

Create portal_bumpers and noportal_volumes surrounding fizzlers.

This makes it more difficult to portal-bump through an active fizzler.
It is only applied to trigger_portal_cleansers with the Client flag
checked.

#### `"ap_tag_modifications"` (200):

Perform modifications for Aperture Tag.

* All fizzlers will be combined with a trigger_paint_cleanser
* Paint is always present in every map!
* Suppress ATLAS's Portalgun in coop
* Override the transition ent instance to have the Gel Gun
* Create subdirectories with the user's steam ID

#### `"set_player_model"` (400):

Set the player model in SinglePlayer.

#### `"set_player_portalgun"` (500):

Controls which portalgun the player will be given.

This does not apply to coop. It checks the 'blueportal' and
'orangeportal' attributes to see what are in the map.
- If there are no spawners in the map, the player gets a dual portal
  device.
- If there are only blue portal spawners, the player gets a orange-only
  gun.
- If there are only orange portal spawners, the player gets a blue-
  only gun (Regular single portal device)
- If there are both spawner types, the player doesn't get a gun.
- The two relays '@player_has_blue' and '@player_has_oran' will be
  triggered OnMapSpawn if the player has those portals.

#### `"generate_cubes"` (750):

After other conditions are run, generate cubes.

#### `"add_screenshot_logic"` (750):

If the screenshot type is 'auto', add in the needed ents.

#### `"remove_blank_inst"` (1000):

Remove instances with a blank file keyvalue.

This allows conditions to strip the instances when requested.

<!------->
# Flags
<!------->
### Ungrouped Conditions

#### `debug`:

Displays text when executed, for debugging conditions.

If the text ends with an '=', the instance will also be displayed.
As a flag, this always evaluates as true.

#### `ColoredCube` (Deprecated): 

Allows coloring a cube or dropper.

If this block contains a coloriser, this sets $cube_color to the correct
color. The flag value is True if the cube is coloured.

#### `LockingIO`:

Executed on the input item, and evaluates to True if successful.

The parameter is an `instance:name;Input` value, which resets the item.
This must be executed after the `MarkLocking` results have run.

#### `random`:

Randomly is either true or false.


---------

### Cubes/Droppers

#### `CubeType`:

Check if an instance is/should be a cube.

This is only valid on `ITEM_BOX_DROPPER`, `ITEM_CUBE`, and items marked as
a custom dropperless cube.
The value should be the ID of a cube type, or the following special values:

* `<any>`: Any kind of cube item
* `<none>`: Not a cube item
* `<companion>`: A cube marked as companion-like.
* `<dropper>`: The dropper half of a pair.
* `<cube>`: The cube half of a pair.

#### `DropperColor`:

Detect the color of a cube on droppers.

This is `True` if the cube is coloured. The value should be a `$fixup`
which will have the tint copied into it.


---------

### Global Properties

#### `styleVar`:

Checks if the given Style Var is true.

Use the NOT flag to invert if needed.

#### `has`:

Checks if the given Voice Attribute is present.

Use the NOT flag to invert if needed.

#### `has_music`:

Checks the selected music ID.

Use `<NONE>` for no music.

#### `Game`:

Checks which game is being modded.

Accepts the following aliases instead of a Steam ID:
- PORTAL2
- APTAG
- ALATAG
- TAG
- Aperture Tag
- TWTM,
- Thinking With Time Machine
- DEST_AP
- Destroyed Aperture

#### `has_char`:

Checks to see if the given charcter is present in the voice pack.

`<NONE>` means no voice pack is chosen.
This is case-insensitive, and allows partial matches - 'Cave' matches
a voice pack with 'Cave Johnson'.

#### `HasCavePortrait`:

Checks to see if the Cave Portrait option is set for the given

voice pack.

#### `ifMode`:

**Aliases:** `iscoop`, `gamemode`  

Checks if the game mode is `SP` or `COOP`.
    

#### `ifPreview`:

**Aliases:** `preview`  

Checks if the preview mode status equals the given value.

If preview mode is enabled, the player will start before the entry
door, and restart the map after reaching the exit door. If `False`,
they start in the elevator.

Preview mode is always `False` when publishing.

#### `hasExitSignage`:

Check to see if either exit sign is present.

#### `ItemConfig`:

Check if an item config panel value matches another value.

* `ID` is the ID of the group.
* `Name` is the name of the widget.
* If `UseTimer` is true, it uses `$timer_delay` to choose the value to use.
* `Value` is the value to compare to.


---------

### Instances

#### `instance`:

Evaluates True if the instance matches the given file.

#### `instFlag`:

**Aliases:** `InstPart`  

Evaluates True if the instance contains the given portion.

#### `hasInst`:

Checks if the given instance is present anywhere in the map.

#### `instVar`:

Checks if the $replace value matches the given value.

The flag value follows the form `$start_enabled == 1`, with or without
the `$`.
The operator can be any of `=`, `==`, `<`, `>`, `<=`, `>=`, `!=`.
If omitted, the operation is assumed to be `==`.


---------

### Logic

#### `AND`:

The AND group evaluates True if all sub-flags are True.

#### `OR`:

The OR group evaluates True if any sub-flags are True.

#### `NOT`:

The NOT group inverts the value of it's one sub-flag.

#### `NOR`:

The NOR group evaluates True if any sub-flags are False.

#### `NAND`:

The NAND group evaluates True if all sub-flags are False.


---------

### Positioning

#### `rotation`:

**Aliases:** `angle`, `angles`, `orient`, `orientation`, `dir`, `direction`  

Check that a instance is pointed in a direction.

The value should be either just the angle to check, or a block of
options:
- `Angle`: A unit vector (XYZ value) pointing in a direction, or some
    keywords: `+z`, `-y`, `N`/`S`/`E`/`W`, `up`/`down`, `floor`/`ceiling`, or `walls` for any wall side.
- `From_dir`: The direction the unrotated instance is pointed in.
    This lets the flag check multiple directions
- `Allow_inverse`: If true, this also returns True if the instance is
    pointed the opposite direction .

#### `posIsSolid`:

Checks to see if a wall is present at the given location.

- `Pos` is the position of the brush, where `0 0 0` is the floor-position
   of the brush.
- `Dir` is the normal the face is pointing. `(0 0 -1)` is up.
- `Type` defines the type the brush must be:
  - `Any` requires either a black or white brush.
  - `None` means that no brush must be present.
  - `White` requires a portalable surface.
  - `Black` requires a non-portalable surface.
- `SetVar` defines an instvar which will be given a value of `black`,
  `white` or `none` to allow the result to be reused.
- If `gridPos` is true, the position will be snapped so it aligns with
  the 128 grid (Useful with fizzler/light strip items).
- `RemoveBrush`: If set to `1`, the brush will be removed if found.
  Only do this to `EmbedFace` brushes, since it will remove the other
  sides as well.

#### `PosIsGoo`:

Check to see if a given location is submerged in goo.

`0 0 0` is the origin of the instance, values are in `128` increments.

#### `BlockType`:

Determine the type of a grid position.

If the value is single value, that should be the type.
Otherwise, the value should be a block with 'offset' and 'type' values.
The offset is in block increments, with 0 0 0 equal to the mounting surface.

The type should be a space-seperated list of locations:
* `VOID` (Outside the map)
* `SOLID` (Full wall cube)
* `EMBED` (Hollow wall cube)
* `AIR` (Inside the map, may be occupied by items)
* `OCCUPIED` (Known to be occupied by items)
* `PIT` (Bottomless pits, any)
  * `PIT_SINGLE` (one-high)
  * `PIT_TOP`
  * `PIT_MID`
  * `PIT_BOTTOM`
* `GOO`
  * `GOO_SINGLE` (one-deep goo)
  * `GOO_TOP` (goo surface)
  * `GOO_MID`
  * `GOO_BOTTOM` (floor)

<!------->
# Results
<!------->
### Ungrouped Conditions

#### `QuoteEvent`:

Enable a quote event. The given file is the default instance.

#### `BreakableGlass`:

Adds breakable glass to the map.

Paramters:
    * thickness: Thickness of the collision brushes.
    * offset: Distance into the block to place the surface.
    * border_size: Distance on borders to inset by (so the shatter effects
      appear.)
    * material: Name of the func_breakable_surf material.

#### `Python`:

**Aliases:** `Operation`  

Apply a function to a fixup.

#### `trackPlatform`:

Logic specific to Track Platforms.

This allows switching the instances used depending on if the track
is horizontal or vertical and sets the track
targetnames to a useful value.
Values:
    - Orig_item: The "<ITEM_ID>" for the track platform, with angle brackets
    - Single_plat: An instance used for platform with 1 rail
    - Track_name: The name to give to the tracks.
    - Vert_suffix: Add suffixes to vertical tracks
        (_vert)
    - Horiz_suffix: Add suffixes to horizontal tracks
        (_horiz, _horiz_mirrored)
    - plat_suffix: Also add the above _vert or _horiz suffixes to
        the platform.
    - vert_bottom_suffix: Add '_bottom' / '_vert_bottom' to the track at the
        bottom of vertical platforms.
    - plat_var: If set, save the orientation to the given $fixup variable


---------

### Specialized Conditions

These are used to implement complex items which need their own code.
They have limited utility otherwise.

#### `ATLAS_SpawnPoint`:

Create the spawn point for ATLAS, in Aperture Tag.

This creates an instance with the desired orientation.
The two parameters 'origin' and 'angles' must be set.

#### `TagFizzler`:

Add an Aperture Tag Paint Gun activation fizzler.

These fizzlers are created via signs, and work very specially.
MUST be priority -100 so it runs before fizzlers!

#### `makeCatwalk`:

Speciallised result to generate catwalks from markers.

Only runs once, and then quits the condition list.
Instances:
    MarkerInst: The instance set in editoritems.
    Straight_128/256/512: Straight sections. Extends East
    Corner: A corner piece. Connects on N and W sides.
    TJunction; A T-piece. Connects on all but the East side.
    CrossJunction: A X-piece. Connects on all sides.
    End: An end piece. Connects on the East side.
    Stair: A stair. Starts East and goes Up and West.
    End_wall: Connects a West wall to a East catwalk.
    Support_Wall: A support extending from the East wall.
    Support_Ceil: A support extending from the ceiling.
    Support_Floor: A support extending from the floor.
    Support_Goo: A floor support, designed for goo pits.
    Single_Wall: A section connecting to an East wall.

#### `_CubeColoriser` (Deprecated):

Allows recoloring cubes placed at a position.

#### `ConveyorBelt`:

Create a conveyor belt.

Options:
    SegmentInst: Generated at each square. ('track' is the name of the path.)
    TrackTeleport: Set the track points so they teleport trains to the start.
    Speed: The fixup or number for the train speed.
    MotionTrig: If set, a trigger_multiple will be spawned that EnableMotions
      weighted cubes. The value is the name of the relevant filter.
    EndOutput: Adds an output to the last track. The value is the same as
      outputs in VMFs.
    RotateSegments: If true (default), force segments to face in the
      direction of movement
    RailTemplate: A template for the railings. This is made into a non-solid
      func_brush, combining all sections.

#### `CutOutTile`:

Generate random quarter tiles, like in Destroyed or Retro maps.

- "MarkerItem" is the instance to look for.
- "TileSize" can be "2x2" or "4x4".
- rotateMax is the amount of degrees to rotate squarebeam models.

Materials:
- "squarebeams" is the squarebeams variant to use.
- "ceilingwalls" are the sides of the ceiling section.
- "floorbase" is the texture under floor sections.
- "tile_glue" is used on top of a thinner tile segment.
- "clip" is the player_clip texture used over floor segments.
    (This allows customising the surfaceprop.)
- "Floor4x4Black", "Ceil2x2White" and other combinations can be used to
   override the textures used.

#### `ResizeableTrigger`:

Replace two markers with a trigger brush.  

This is run once to affect all of an item.  
Options:
* `markerInst`: <ITEM_ID:1,2> value referencing the marker instances, or a filename.
* `markerItem`: The item's ID
* `previewConf`: A item config which enables/disables the preview overlay.
* `previewinst`: An instance to place at the marker location in preview mode.
    This should contain checkmarks to display the value when testing.
* `previewMat`: If set, the material to use for an overlay func_brush.
    The brush will be parented to the trigger, so it vanishes once killed.
    It is also non-solid.
* `previewScale`: The scale for the func_brush materials.
* `previewActivate`, `previewDeactivate`: The `instance:name;Input` value
    to turn the previewInst on and off.

* `triggerActivate, triggerDeactivate`: The outputs used when the trigger
    turns on or off.

* `coopVar`: The instance variable which enables detecting both Coop players.
    The trigger will be a trigger_playerteam.

* `coopActivate, coopDeactivate`: The outputs used when coopVar is enabled.
    These should be suitable for a logic_coop_manager.
* `coopOnce`: If true, kill the manager after it first activates.

* `keys`: A block of keyvalues for the trigger brush. Origin and targetname
    will be set automatically.
* `localkeys`: The same as above, except values will be changed to use
    instance-local names.

#### `UnstScaffold`:

The condition to generate Unstationary Scaffolds.

This is executed once to modify all instances.

#### `CustVactube`:

Speciallised result to generate vactubes from markers.

Only runs once, and then quits the condition list.
Instances:


---------

### Brushes

#### `GenRotatingEnt`:

Generate a `func_rotating`, `func_door_rotating` or any similar entity.

This uses the orientation of the instance to detemine the correct
spawnflags to make it rotate in the correct direction. The brush
will be 2x2x2 units large, and always set to be non-solid.
- `Pos` and `name` are local to the
  instance, and will set the `origin` and `targetname` respectively.
- `Keys` are any other keyvalues to be be set.
- `Flags` sets additional spawnflags. Multiple values may be
   separated by `+`, and will be added together.
- `Classname` specifies which entity will be created, as well as
   which other values will be set to specify the correct orientation.
- `AddOut` is used to add outputs to the generated entity. It takes
   the options `Output`, `Target`, `Input`, `Param` and `Delay`. If
   `Inst_targ` is defined, it will be used with the input to construct
   an instance proxy input. If `OnceOnly` is set, the output will be
   deleted when fired.  

Permitted entities:
   * `func_rotating`
   * `func_door_rotating`
   * `func_rot_button`
   * `func_platrot`

#### `AlterTexture`:

**Aliases:** `AlterTex`, `AlterFace`  

Set the brush face at a location to a particular texture.

pos is the position, relative to the instance
  (0 0 0 is the floor-surface).
dir is the normal of the texture.
If gridPos is true, the position will be snapped so it aligns with
 the 128 brushes (Useful with fizzler/light strip items).

tex is the texture used.
If tex begins and ends with '<>', certain
textures will be used based on style:
- '<delete>' will remove the brush entirely (it should be hollow).
  Caution should be used to ensure no leaks occur.
- '<special>' the brush will be given a special texture
  like angled and flip panels.
- '<white>' and '<black>' will use the regular textures for the
  given color.
- '<white-2x2>', '<white-4x4>', '<black-2x2>', '<black-4x4'> will use
  the given wall-sizes. If on floors or ceilings these always use 4x4.
- '<2x2>' or '<4x4>' will force to the given wall-size, keeping color.
- '<special-white>' and '<special-black>' will use a special texture
   of the given color.
If tex begins and ends with '[]', it is an option in the 'Textures' list.
These are composed of a group and texture, separated by '.'. 'white.wall'
are the white wall textures; 'special.goo' is the goo texture.

If 'template' is set, the template should be an axis aligned cube. This
will be rotated by the instance angles, and then the face with the same
orientation will be applied to the face (with the rotation and texture).

#### `AddBrush`:

Spawn in a brush at the indicated points.

- point1 and point2 are locations local to the instance, with `0 0 0`
  as the floor-position.
- type is either `black` or `white`.
- detail should be set to True/False. If true the brush will be a
  func_detail instead of a world brush.

The sides will be textured with 1x1, 2x2 or 4x4 wall, ceiling and floor
textures as needed.

#### `TemplateBrush`:

Import a template VMF file, retexturing it to match orientation.

It will be placed overlapping the given instance.  
Options:  
- ID: The ID of the template to be inserted. Add visgroups to additionally
        add after a colon, comma-seperated (temp_id:vis1,vis2)
- force: a space-seperated list of overrides. If 'white' or 'black' is
         present, the colour of tiles will be overridden. If 'invert' is
        added, white/black tiles will be swapped. If a tile size
        ('2x2', '4x4', 'wall', 'special') is included, all tiles will
        be switched to that size (if not a floor/ceiling). If 'world' or
        'detail' is present, the brush will be forced to that type.
- replace: A block of template material -> replacement textures.
        This is case insensitive - any texture here will not be altered
        otherwise.
- replaceBrush: The position of a brush to replace (0 0 0=the surface).
        This brush will be removed, and overlays will be fixed to use
        all faces with the same normal. Can alternately be a block:
        - Pos: The position to replace.
        - additionalIDs: Space-separated list of face IDs in the template
          to also fix for overlays. The surface should have close to a
          vertical normal, to prevent rescaling the overlay.
        - removeBrush: If true, the original brush will not be removed.
        - transferOverlay: Allow disabling transferring overlays to this
          template. The IDs will be removed instead. (This can be an instvar).
- keys/localkeys: If set, a brush entity will instead be generated with
        these values. This overrides force world/detail.
        Specially-handled keys:
        - "origin", offset automatically.
        - "movedir" on func_movelinear - set a normal surrounded by <>,
          this gets replaced with angles.
- colorVar: If this fixup var is set
        to 'white' or 'black', that colour will be forced.
        If the value is '<editor>', the colour will be chosen based on
        the color of the surface for ItemButtonFloor, funnels or
        entry/exit frames.
- invertVar: If this fixup value is true, tile colour will be
        swapped to the opposite of the current force option. This applies
        after colorVar.
- visgroup: Sets how visgrouped parts are handled. If 'none' (default),
        they are ignored. If 'choose', one is chosen. If a number, that
        is the percentage chance for each visgroup to be added.
- visgroup_force_var: If set and True, visgroup is ignored and all groups
        are added.

#### `HollowBrush`:

Hollow out the attached brush, as if EmbeddedVoxel was set.

This just removes the surface if it's already an embeddedVoxel. This allows
multiple items to embed thinly in the same block without affecting each
other.

#### `CheckpointTrigger`:

Generate a trigger underneath coop checkpoint items

    


---------

### Cubes/Droppers

#### `CubeAddon`:

**Aliases:** `DropperAddon`  

Attach an addon to an item.

#### `CubeFilter`:

Given a set of cube-type IDs, generate a filter for them.

Each cube should be the name of an ID, with `!` before to exclude it.
It succeeds if a target is any of the included types, and not any of the
excluded types (exclusions override inclusion).
The IDs may also be:
* `<any>` to detect all cube types (including franken)
* `<companion>` to detect 'companion' items.
* `<sphere>` to detect sphere-type items.

The 'resultvar' fixup will be set to the name to use.


---------

### Custom Items

#### `custOutput`:

Add an additional output to the instance with any values.

Always points to the targeted item.

If DecConCount is 1, connections

#### `custAntline`:

Customise the output antline texture, toggle instances.

This allows adding extra outputs between the instance and the toggle.
Values:
    `straight`: The straight overlay texture.
    `corner`: The corner overlay texture.
    `straightFloor`: Alt texture used on straight floor segements (P1 style)
    `cornerFloor`: Alt texture for floor corners (P1 style)
      If these aren't set, the wall textures will be used.
    `instance`: Use the given `indicator_toggle` instance instead
    `addOut`: A set of additional outputs to add, pointing at the
      toggle instance

#### `changeOutputs`:

Switch the outputs on an instance.

Each child is a original -> replace value. These match the values
in `editoritems.txt`. Use a blank value to indicate it should be deleted.

#### `changeInputs`:

Switch the inputs for an instance.

Each child is an input to replace. The name is the original input, matching
the values in `editoritems.txt`. If `inst_in` is set, this is the local entity
to trigger via proxy (otherwise it controls the instance). 'input',
`params`, `delay`, and `only_once` match the values in Hammer.

Use empty quotes instead of a block to indicate it should be deleted.
This replaces all outputs which target this instance name.

#### `faithMods`:

Modify the `trigger_catapult` that is created for `ItemFaithPlate` items.

Values:
    - `raise_trig`: Raise or lower the `trigger_catapult`s by this amount.
    - `angled_targ`, `angled_in`: Instance entity and input for angled plates
    - `straight_targ`, `straight_in`: Instance entity and input for
        straight plates
    - `instvar`: A $replace value to set to either 'angled' or '
        'straight'.
    - `enabledVar`: A `$replace` value which will be copied to the main
        trigger's Start Disabled value (and inverted).
    - `trig_temp`: An ID for a template brush to add. This will be offset by
        the trigger's position (in the case of the `helper` trigger).


---------

### Entities

#### `TemplateOverlay`:

Use a template to insert one or more overlays on a surface.

Options:

- ID: The template ID. Brushes will be ignored.
- Replace: old -> new material replacements.
- Face_pos: The offset of the brush face.
- Normal: The direction of the brush face.
- Offset: An offset to move the overlays by.

#### `createEntity`:

Create an entity.

'keys' and 'localkeys' defines the new keyvalues used.
'Origin' will be used to offset the given amount from the current location.

#### `WaterSplash`:

Creates splashes when something goes in and out of water.

Arguments:
    - parent: The name of the parent entity.
    - name: The name given to the env_splash.
    - scale: The size of the effect (8 by default).
    - position: The offset position to place the entity.
    - position2: The offset to which the entity will move.
    - type: Use certain fixup values to calculate pos2 instead:
       'piston_1/2/3/4': Use $bottom_level and $top_level as offsets.
       'track_platform': Use $travel_direction, $travel_distance, etc.
    - fast_check: Check faster for movement. Needed for items which
      move quickly.

#### `FunnelLight`:

Place a light for Funnel items.


---------

### Fizzlers

#### `custFizzler`:

**Aliases:** `custFizz`, `customFizzler`, `customFizz`  

Customises the various components of a custom fizzler item.

This should be executed on the base instance. Brush and MakeLaserField
are not permitted on laserfield barriers.
When executed, the $is_laser variable will be set on the base.
Options:
    * ModelName: sets the targetname given to the model instances.
    * UniqueModel: If true, each model instance will get a suffix to
        allow unique targetnames.
    * Brush: A brush entity that will be generated (the original is
     deleted.) This cannot be used on laserfields.
        * Name is the instance name for the brush
        * Left/Right/Center/Short/Nodraw are the textures used
        * Keys are a block of keyvalues to be set. Targetname and
          Origin are auto-set.
        * Thickness will change the thickness of the fizzler if set.
          By default it is 2 units thick.
        * Outputs is a block of outputs (laid out like in VMFs). The
          targetnames will be localised to the instance.
        * MergeBrushes, if true will merge this brush set into one
          entity for each fizzler. This is useful for non-fizzlers to
          reduce the entity count.
        * SimplifyBrush, if true will merge the three parts into one brush.
          All sides will receive the "nodraw" texture at 0.25 scale.
        * MaterialModify generates material_modify_controls to control
          the brush. One is generated for each texture used in the brush.
          This has subkeys 'name' and 'var' - the entity name and shader
          variable to be modified. MergeBrushes must be enabled if this
          is present.
    * MakeLaserField generates a brush stretched across the whole
      area.
        * Name, keys and thickness are the same as the regular Brush.
        * Texture/Nodraw are the textures.
        * Width is the pixel width of the laser texture, used to
          scale it correctly.

#### `fizzlerModelPair`:

Modify the instance of a fizzler to link with its pair.

Each pair will be given a name along the lines of "fizz_name-model1334".
Values:
    - StartInst, EndInst: The instances used for each end
    - MidInst: An instance placed every 128 units between emitters.
    - SingleInst: If the models are 1 block apart, replace both with this
        instance.
    - BrushKeys, LocalBrushKeys: If specified, a brush entity will be
       generated from some templates at the position of the models.
    - StartTemp, EndTemp, SingleTemp: Templates for the above.
    - SingleBrush: If true, the brush will be shared among the entirety
       of this fizzler.
    - uniqueName: If true, all pairs get a unique name for themselves.
      if False, all instances use the base instance name.


---------

### Global Properties

#### `styleVar`:

Set Style Vars.

The value should be a set of `SetTrue` and `SetFalse` keyvalues.

#### `has`:

Sets a number of Voice Attributes.

Each child property will be set. The value is ignored, but must
be present for syntax reasons.

#### `PreCacheModel`:

Precache the given model for switching.

This places it as a `prop_dynamic_override`.

#### `GetItemConfig`:

Load a config from the item config panel onto a fixup.

* `ID` is the ID of the group.
* `Name` is the name of the widget.
* `resultVar` is the location to store the value into.
* If `UseTimer` is true, it uses `$timer_delay` to choose the value to use.
* `Default` is the default value, if the config isn't found.


---------

### I/O

#### `AddOutput`:

Add an output from an instance to a global or local name.

Values:
- `output`: The output name. Can be `<ITEM_ID:activate>` or `<ITEM_ID:deactivate>`
  to lookup that item type.
- `target`: The name of the target entity
- `input`: The input to give
- `parm`: Parameters for the input
- `delay`: Delay for the output
- `only_once`: True to make the input last only once (overrides times)
- `times`: The number of times to trigger the input

#### `MarkLocking`:

Marks an output item for locked connections.

The parameter is an `instance:name;Output` value, which is fired when the
item resets. This must be executed before `LockingIO`.

This only applies if `$connectioncount` is 1.

#### `_MarkLinkedCube` (Deprecated):

Marks a cube to link it to a dropper.

This assumes some things about the item.

#### `LinkedCubeDropper` (Deprecated):

Link a cube and dropper together, to preplace the cube at a location.


---------

### Instance Generation

#### `addGlobal`:

Add one instance in a specific location.

Options:
    allow_multiple: Allow multiple copies of this instance. If 0, the
        instance will not be added if it was already added.
    name: The targetname of the instance. IF blank, the instance will
          be given a name of the form 'inst_1234'.
    file: The filename for the instance.
    Angles: The orientation of the instance (defaults to '0 0 0').
    Fixup_style: The Fixup style for the instance. '0' (default) is
        Prefix, '1' is Suffix, and '2' is None.
    Position: The location of the instance. If not set, it will be placed
        in a 128x128 nodraw room somewhere in the map. Objects which can
        interact with nearby object should not be placed there.

#### `addOverlay`:

**Aliases:** `overlayinst`  

Add another instance on top of this one.

If a single value, this sets only the filename.
Values:
    File: The filename.
    Fixup Style: The Fixup style for the instance. '0' (default) is
        Prefix, '1' is Suffix, and '2' is None.
    Copy_Fixup: If true, all the $replace values from the original
        instance will be copied over.
    move_outputs: If true, outputs will be moved to this instance.
    offset: The offset (relative to the base) that the instance
        will be placed. Can be set to '<piston_top>' and
        '<piston_bottom>' to offset based on the configuration.
        '<piston_start>' will set it to the starting position, and
        '<piston_end>' will set it to the ending position.
        of piston platform handles.
    angles: If set, overrides the base instance angles. This does
        not affect the offset property.
    fixup/localfixup: Keyvalues in this block will be copied to the
        overlay entity.
        If the value starts with $, the variable will be copied over.
        If this is present, copy_fixup will be disabled.

#### `addCavePortrait`:

A variant of AddOverlay for adding Cave Portraits.

If the set quote pack is not Cave Johnson, this does nothing.
Otherwise, this overlays an instance, setting the $skin variable
appropriately. Config values match that of addOverlay.


---------

### Instances

#### `rename`:

**Aliases:** `changeInstance`  

Set the file to a value.

#### `suffix`:

**Aliases:** `instSuffix`  

Add the specified suffix to the filename.

#### `setKey`:

Set a keyvalue to the given value.

The name and value should be separated by a space.

#### `instVar`:

**Aliases:** `instVarSuffix`  

Append the value of an instance variable to the filename.

Pass either the variable name, or a set of value->suffix pairs for a
lookup.

#### `setInstVar`:

Set an instance variable to the given value.

Values follow the format `$start_enabled 1`, with or without the `$`.
`$out $in` will copy the value of `$in` into `$out`.

#### `mapInstVar`:

Set one instance var based on the value of another.

The first value is the in -> out var, and all following are values to map.

#### `clearOutputs`:

**Aliases:** `clearOutput`  

Remove the outputs from an instance.

#### `removeFixup`:

**Aliases:** `deleteFixup`, `removeInstVar`, `deleteInstVar`  

Remove a fixup from the instance.

#### `localTarget`:

Generate a instvar with an instance-local name.

Useful with AddOutput commands, or other values which use
targetnames in the parameter.
The result takes the form `<prefix><instance name>[-<local>]<suffix>`.

#### `replaceInstance`:

Replace an instance with another entity.

`keys` and `localkeys` defines the new keyvalues used.
`targetname` and `angles` are preset, and `origin` will be used to offset
the given amount from the current location.
If keep_instance` is true, the instance entity will be kept instead of
removed.

#### `GlobalInput`:

Trigger an input either on map spawn, or when a relay is triggered.

Arguments:  

- `Input`: the input to use, either a name or an `instance:` command.
- `Target`: If set, a local name to send commands to.
- `Delay`: Number of seconds to delay the input.
- `Name`: If set the name of the `logic_relay` which must be triggered.
    If not set the output will fire `OnMapSpawn`.
- `Output`: The name of the output, defaulting to `OnTrigger`. Ignored
    if Name is not set.
- `Param`: The parameter for the output.

#### `ScriptVar`:

Set a variable on a script, via a logic_auto.

Name is the local name for the script entity.
Var is the variable name.
Value is the value to set.


---------

### Main Conditions

#### `debug`:

Displays text when executed, for debugging conditions.

If the text ends with an '=', the instance will also be displayed.
As a flag, this always evaluates as true.

#### `dummy`:

**Aliases:** `nop`, `do_nothing`  

Dummy result that doesn't do anything.

#### `timedRelay`:

Generate a logic_relay with outputs delayed by a certain amount.

This allows triggering outputs based $timer_delay values.

#### `condition`:

Check a different condition if the outer block is true.

#### `nextInstance`:

Skip to the next instance.

The value will be ignored.

#### `endCondition`:

**Aliases:** `nextCondition`  

Skip to the next condition.

The value will be ignored.

#### `switch`:

Run the same flag multiple times with different arguments.

'method' is the way the search is done - first, last, random, or all.
'flag' is the name of the flag.
Each property group is a case to check - the property name is the flag
argument, and the contents are the results to execute in that case.
For 'random' mode, you can omit the flag to choose from all objects. In
this case the flag arguments are ignored.

#### `staticPiston`:

Convert a regular piston into a static version.

This is done to save entities and improve lighting.
If changed to static pistons, the $bottom and $top level become equal.
Instances:
    Bottom_1/2/3: Moving piston with the given $bottom_level
    Logic_0/1/2/3: Additional logic instance for the given $bottom_level
    Static_0/1/2/3/4: A static piston at the given height.
Alternatively, specify all instances via editoritems, by setting the value
to the item ID optionally followed by a :prefix.

#### `GooDebris`:

Add random instances to goo squares.

Options:
    - file: The filename for the instance. The variant files should be
        suffixed with '_1.vmf', '_2.vmf', etc.
    - space: the number of border squares which must be filled with goo
             for a square to be eligible - defaults to 1.
    - weight, number: see the 'Variant' result, a set of weights for the
            options
    - chance: The percentage chance a square will have a debris item
    - offset: A random xy offset applied to the instances.


---------

### Monitors

#### `Monitor`:

Result for the monitor component.

    

#### `Camera`:

Result for the camera component.

    


---------

### Positioning

#### `SetBlock`:

Set a block to the given value.

This should be used only if you know what is in the position.
The offset is in block increments, with `0 0 0` equal to the mounting surface.

#### `forceUpright`:

Position an instance to orient upwards while keeping the normal.

The result angle will have pitch and roll set to 0. Vertical
instances are unaffected.

#### `setAngles`:

Set the orientation of an instance to a certain angle.

#### `OffsetInst`:

**Aliases:** `offsetinstance`  

Translate the instance locally by the given amount.

The special values `<piston>`, `<piston_bottom>` and `<piston_top>` can be
used to offset it based on the starting position, bottom or top position
of a piston platform.

#### `OppositeWallDist`:

Calculate the distance between this item and the opposing wall.

The value is stored in the `$var` specified by the property value.
Alternately it is set by `ResultVar`, and `offset` adds or subtracts to the value.
`GooCollide` means that it will stop when goo is found, otherwise it is
ignored.
`GooAdjust` means additionally if the space is goo, the distance will
be modified so that it specifies the surface of the goo.


---------

### Randomisation

#### `random`:

Randomly choose one of the sub-results to execute.

The "chance" value defines the percentage chance for any result to be
chosen. "weights" defines the weighting for each result. Wrap a set of
results in a "group" property block to treat them as a single result to be
executed in order.

#### `variant`:

This allows using a random instance from a weighted group.

A suffix will be added in the form "_var4".
Two properties should be given:
    Number: The number of random instances.
    Weights: A comma-separated list of weights for each instance.
Any variant has a chance of weight/sum(weights) of being chosen:
A weight of "2, 1, 1" means the first instance has a 2/4 chance of
being chosen, and the other 2 have a 1/4 chance of being chosen.  
The chosen variant depends on the position, direction and name of
the instance.

Alternatively, you can use "variant" "number" to choose from equally-weighted
options.

#### `RandomNum`:

Generate a random number and save in a fixup value.

If 'decimal' is true, the value will contain decimals. 'max' and 'min' are
inclusive. 'ResultVar' is the variable the result will be saved in.
If 'seed' is set, it will be used to keep the value constant across
map recompiles. This should be unique.

#### `RandomVec`:

A modification to RandomNum which generates a random vector instead.

'decimal', 'seed' and 'ResultVar' work like RandomNum. min/max x/y/z
are for each section. If the min and max are equal that number will be used
instead.

#### `randomShift`:

Randomly shift a instance by the given amounts.

The positions are local to the instance.


---------

### VBSP

#### `FaithBullseye`:

Replace the bullseye instances with textures instead.

#### `SetAreaTex`:

Force an area to use certain textures.

This only works in styles using the clumping texture algorithm.

#### `Pack`:

Add the files in the given packlist to the map.

#### `PackFile`:

Adda single file to the map.

#### `PackRename`:

Add a file to the packlist, saved under a new name.

