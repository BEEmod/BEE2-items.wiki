<!-- Don't edit. This is generated from text in the compiler code. -->

# VBSP_config Options List

This is a list of all current options for the config.

## `goo_mist` = `False` (True/False)
Add misty info_particle_systems to goo pits.

This appears most commonly in Portal 1 maps.
It can be disabled globally by a style var.

## `remove_info_lighting` = `False` (True/False)
Remove the glass/grating info_lighting entities.
This should be used when the border is made of brushes.

## `remove_pedestal_plat` = `False` (True/False)
Remove the PeTI-generated pedestal button platforms.

## `remove_exit_signs` = `False` (True/False)
Remove the exit sign overlays for singleplayer.

## `rotate_edge` = `False` (True/False)
Rotate squarebeams textures 90 degrees.

## `reset_edge_off` = `False` (True/False)
Set the offset of squarebeams to 0.

## `edge_scale` = `0.15` (Decimal Number)
The scale on squarebeams textures.

## `rotate_edge_special` (True/False)
Rotate squarebeams textures on angled/flip panels 90 degrees.
If unset, the default is read from `TYPE.BOOL`.

## `reset_edge_off_special` (True/False)
Set the offset of squarebeams on angled/flip panels to 0.
If unset, the default is read from `TYPE.BOOL`.

## `edge_scale_special` (Decimal Number)
The scale on angled/flip panel squarebeams textures.
If unset, the default is read from `TYPE.FLOAT`.

## `tile_texture_lock` = `True` (True/False)
If disabled, reset offsets for all white/black brushes.

This makes EmbedFace textures contiguous, for irregular textures.

## `fizz_border_vertical` = `False` (True/False)
For fizzler borders, indicate that the texture is vertical.

## `fizz_border_thickness` = `8` (Whole Number)
For fizzler borders, set the width of the generated overlays.

## `fizz_border_repeat` = `128` (Whole Number)
For fizzler borders, the distance before the
texture will repeat again.

## `fizz_visibility` = `True` (True/False)
Whether fizzlers should be visible.

When `False`, this disables fizzler sounds and implies
`fizz_scanline` is also `False`.

## `force_fizz_reflect` = `False` (True/False)
Force fast reflections on fizzlers.

## `force_brush_reflect` = `False` (True/False)
Force fast reflections on func_brushes.

## `flip_sound_start` = `'World.a3JumpIntroRotatingPanelTravel'` (Text)
Set the starting sound for Flip Panel brushes.

## `flip_sound_stop` = `'World.a3JumpIntroRotatingPanelArrive'` (Text)
Set the stopping sound for Flip Panel brushes.

## `staticPan` (Text)
Folder for static panels.

Instances follow the pattern `ang_type.vmf`,
where ang = (`00`, `30`, `45`, `60`, `90`) and type=(`glass`, `surf`).

## `static_pan_temp_flat` = `'BEE2_STATIC_PAN_FLAT'` (Text)
Template used for 0-degree static panels.

This should be a panel sticking slightly out of the surface.

## `static_pan_temp_white` = `'BEE2_STATIC_PAN_ANGLED'` (Text)
Template used for angled portalable static panels.

## `static_pan_temp_black` = `'BEE2_STATIC_PAN_ANGLED'` (Text)
Template used for angled non-portalable static panels.

## `dynamic_pan_temp` (Text)
If set, replace panel func_brushes with this.

The top texture should be set to `black_wall_metal_002c`.

## `dynamic_pan_parent` = `'model_arms,panel_attach'` (Text)
The local name that the panel func_brush should parent to.
Adding the attachment name to the parent after a comma
automatically sets the attachment point for the brush.

## `signInst` (Text)
Adds this instance on all the signs.

The origin is positioned on the surface.

## `signSize` = `32` (Whole Number)
Set the size of the sign overlays.

## `signPack` (Text)
Packlist to use when `signInst` is added.

## `broken_antline_chance` = `0.0` (Decimal Number)
The chance an antline will be 'broken'.

For each antline, this is checked. If true, `broken_antline_distance`
at most become broken.

## `broken_antline_distance` = `3` (Whole Number)
The maximum distance of a single broken section.

## `goo_scale` = `1.0` (Decimal Number)
Scale of the goo textures.

## `pit_blend_light` (Text)
Color of lights in bottomless pits.

These are added at in the skybox and in the map, to blend together the
lighting. It should be set to the ambient light color.

## `glass_clip` = `'BEE2/glass_player_clip'` (Text)
Texture used for glass player clips.

## `grating_clip` = `'BEE2/grate_player_clip'` (Text)
Texture used for grating player clips.

## `keep_barrier_inst` = `False` (True/False)
Keep glass/grating brush instances. If glass_clip or grating_clip
is set, they are removed by default. This disables that behaviour.

## `glass_pack` = `'PACK_PLAYER_CLIP_GLASS'` (Text)
Packlist for glass clips.

This is used for `glass_clip`.

## `grating_pack` = `'PACK_PLAYER_CLIP_GRATE'` (Text)
Packlist for grating clips.

This is used for `grating_clip`.

## `glass_template` (Text)
A template for rotation and scaling of glass.

This overrides `glass_scale` if set. It should be a single brush
cube - the glass is set to the same rotation as the matching side.

## `grating_template` (Text)
A template for rotation and scaling of grates.

This overrides `grating_scale` if set. It should be a single brush
cube - the grate is set to the same rotation as the matching side.

## `goo_wall_scale_temp` (Text)
A template for rotation and scaling for `goo_wall` textures.

It should be a single brush cube - the wall is set to the same
rotation as the matching side. (The bottom is ignored).

## `glass_scale` = `0.15` (Decimal Number)
Scale of glass textures.

This is overridden by `glass_template`.

## `grating_scale` = `0.15` (Decimal Number)
Scale of grating textures.

This is overridden by `grating_template`.

## `glass_floorbeam_temp` (Text)
Template for beams in the middle of large glass floors.

The template should be two brushes for the texture scaling.

## `glass_floorbeam_sep` = `2` (Whole Number)
Number of blocks between beams.

## `clump_wall_tex` = `False` (True/False)
Use the clumping wall algorithm.

This creates groups of the same texture.
`clump_size`, `clump_width`, and `clump_number` must be set.

## `clump_size` = `4` (Whole Number)
The maximum length of a clump.

Clumps are rectangular, and this indicates the long dimension.

## `clump_width` = `2` (Whole Number)
The maximum width of a clump.

Clumps are rectangular, and this indicates the short dimensions.

## `clump_number` = `6` (Whole Number)
The amount of clumps created.

The actual number of clumps is equal to
`surfaces / clump_max_area * clump_number`.

## `clump_ceil` = `False` (True/False)
Apply clumping to ceilings as well.

## `clump_floor` = `False` (True/False)
Apply clumping to floors as well.

## `music_location_sp`(`-2000 2000 0`) (Vector)
The location of music entities in SP.

The default is the location of the entry elevator instance.

## `music_location_coop`(`-2000 -2000 0`) (Vector)
The location of music entities in Coop.

The default is the location of the disassembly room instance.

## `global_pti_ents` = `'instances/BEE2/global_pti_ents.vmf'` (Text)
The instance used for `global_pti_ents`.

This shouldn't need to be changed.

## `global_pti_ents_loc`(`-2400 -2800 0`) (Vector)
Location of global_pti_ents.

The default pos is next to `arrival_departure_ents`.
Note that many other entities are added at this point, since it's
sealed from the void.

## `model_changer_loc`(`-2400 -2800 -256`) (Vector)
Location of the model changer instance (if used).

## `global_ents_loc`(`-2400 0 0`) (Vector)
Location of global entities.

A 128x128 room is added there, and logic ents are added inside.

## `bee2_loc` (Text)
(Automatic) The location of the BEE2 application.

## `game_id` = `'620'` (Text)
(Automatic) The game's steam ID.

## `music_id` = `'<NONE>'` (Text)
The ID of the selected music.

## `music_instance` (Text)
The instance for the chosen music.

## `music_soundscript` (Text)
The soundscript for the chosen music.

## `music_looplen` = `0` (Whole Number)
If set, re-trigger music after this number of seconds.

## `skybox` = `'sky_black'` (Text)
The skybox name to use for the map.

## `elev_type` = `'RAND'` (Text)
What type of elevator script to use:

This should be set to one of `RAND`, `FORCE`, `NONE` or `BSOD`

## `elev_horiz` (Text)
The horizontal elevator video to use.

## `elev_vert` (Text)
The vertical elevator video to use.

## `voice_id` = `'<NONE>'` (Text)
The ID of the selected voice pack.

## `voice_char` (Text)
Comma-separated list of characters in the pack.

## `cave_port_skin` (Whole Number)
If a Cave map, indicate which portrait to use.

* 0: 50's Cave
* 1: 80's Cave
* 2: 70's Cave 
* 3: 70's Cave with Caroline

## `voice_studio_inst` (Text)
Instance to use for monitor backdrop.

## `voice_studio_inter_chance` = `0.0` (Decimal Number)
Chance to switch to the voice character.

## `voice_studio_cam_loc`(`0 0 0`) (Vector)
Offset for the camera in the studio.

## `voice_studio_cam_pitch` = `0.0` (Decimal Number)
Pitch direction of the camera.

## `voice_studio_cam_yaw` = `0.0` (Decimal Number)
Yaw direction of the camera.

## `voice_studio_actor` (Text)
Indicates that an actor is in the instance.

If set, no bullseye is output with this name in voicelines.

## `voice_studio_should_shoot` = `False` (True/False)
Should turrets shoot at this character when shown?

