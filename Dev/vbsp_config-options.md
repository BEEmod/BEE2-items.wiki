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

## `_tiling_template_` = `'__TILING_TEMPLATE__'` (Text)
Change the template used for generating brushwork. 

If changing this use caution and only modify texture orientations.
DO NOT change brush shapes or positions!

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

## `force_brush_reflect` = `False` (True/False)
Force fast reflections on func_brushes.

## `flip_sound_start` = `'World.a3JumpIntroRotatingPanelTravel'` (Text)
Set the starting sound for Flip Panel brushes.

## `flip_sound_stop` = `'World.a3JumpIntroRotatingPanelArrive'` (Text)
Set the stopping sound for Flip Panel brushes.

## `static_pan_thickness` = `2` (Whole Number)
Thickness of static angled panel brushes. 

Must be either 2, 4 or 8.

## `dynamic_pan_temp` (Text)
If set, replace panel func_brushes with this.

The top texture should be set to `black_wall_metal_002c`.

## `dynamic_pan_parent` = `'model_arms,panel_attach'` (Text)
The local name that the panel func_brush should parent to.
Adding the attachment name to the parent after a comma
automatically sets the attachment point for the brush.

## `dynamic_pan_thickness` = `2` (Whole Number)
Thickness of moveable angled panel brushes. 

Must be either 2, 4 or 8.

## `dynamic_pan_nodraw` = `False` (True/False)
If set, apply nodraw to the side and bottom of dynamic 
angled panels.

## `ind_pan_check_switching` = `'custom'` (Text)
Specify the type of switching behaviour used in the instance.

This can allow optimising control of antlines. The $indicator_name
fixup value should be used for the names of overlays. If the option is
set to 'internal', one instance contains the toggle/panel entity. If it 
is set to 'external', one is generated for the instance(s). If set to 
'custom' (default), no optimisation is done (other than skipping the
proxy).

## `ind_pan_timer_switching` = `'custom'` (Text)
Specify the type of switching behaviour used in the instance.

This can allow optimising control of antlines. The $indicator_name
fixup value should be used for the names of overlays. If the option is
set to 'internal', one instance contains the toggle/panel entity. If it 
is set to 'external', one is generated for the instance(s). If set to 
'custom' (default), no optimisation is done (other than skipping the
proxy).

## `timer_sound` = `'Portal.room1_TickTock'` (Text)
The soundscript used for timer tick-tock sounds. 

Re-played every second, so it should not loop.

## `timer_sound_cc` (Text)
Closed caption soundscript for tick-tock sounds.

We mimic this soundscript when `timer_sound` is played.
Set to "" to disable adding additional closed captions.

## `signInst` (Text)
Adds this instance on all the signs.

The origin is positioned on the surface.

## `signSize` = `32` (Whole Number)
Set the size of the sign overlays.

## `signPack` (Text)
Packlist to use when `signInst` is added.

## `signExitInst` (Text)
Use an instance for a double exit sign instead of overlays.

The instance is placed at the midpoint of the two overlays, and two vars
are set:
- $orient is set to "horizontal" or "vertical" to indicate if the pair
  is positioned horizontally or vertically.
- $arrow is set to "north", "south", "east" or "west" to indicate the 
  direction the arrow should point relative to the sign.

## `remove_exit_signs` = `False` (True/False)
Remove the exit sign overlays for singleplayer.

This does not apply if signExitInst is set and the overlays are next to
each other.

## `remove_exit_signs_dual` = `True` (True/False)
Remove the exit sign overlays if signExitInst is set and they're 
next to each other.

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

## `superposition_ghost_alpha` = `50` (Whole Number)
The amount of transparency to give Quantum Superposition Ghost Cubes.

Ranges from 0-255.

## `glass_hole_temp` (Text)
Template used to generate glass/grating holes. This should have 
'large' and 'small' visgroup sections. It should range from x=60-64.

## `glass_pack` = `'PACK_PLAYER_CLIP_GLASS'` (Text)
Packlist for glass clips.

This is used for `glass_clip`.

## `grating_pack` = `'PACK_PLAYER_CLIP_GRATE'` (Text)
Packlist for grating clips.

This is used for `grating_clip`.

## `glass_template` = `'BEE2_GLASS_TEMPLATE'` (Text)
A template for rotation and scaling of glass.

## `grating_template` = `'BEE2_GRATING_TEMPLATE'` (Text)
A template for rotation and scaling of grates.

## `goo_wall_scale_temp` (Text)
A template for rotation and scaling for `goo_wall` textures.

It should be a single brush cube - the wall is set to the same
rotation as the matching side. (The bottom is ignored).

## `generate_tidelines` = `False` (True/False)
Generate tideline overlays around the outside of goo pits.

The material used is configured by `overlays.tideline`.

## `glass_floorbeam_temp` (Text)
Template for beams in the middle of large glass floors.

The template must be a single brush, aligned on the X axis.

## `glass_floorbeam_sep` = `2` (Whole Number)
Number of blocks between beams.

## `glass_hole_size_small` = `32.0` (Decimal Number)
Size of the small glass hole. 

This is used for glass floor beams.

## `glass_hole_size_large` = `160.0` (Decimal Number)
Size of the large glass hole. 

This is used for glass floor beams.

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

## `global_pti_ents` = `'instances/bee2/global_pti_ents.vmf'` (Text)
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

## `dev_mode` = `False` (True/False)
(Automatic) Whether 'development mode' is enabled in the app.

This enables extra outputs for assisting with package development.

## `game_id` = `'620'` (Text)
(Automatic) The game's steam ID.

## `music_instance` (Text)
(Automatic) The instance for the chosen music.

## `error_translations` = `''` (Text)
(Automatic) Set to the `.mo` translation to use for error text.

## `music_looplen` = `0` (Whole Number)
(Automatic) If set, re-trigger music after this number of seconds.

## `music_sync_tbeam` = `False` (True/False)
(Automatic) If set, funnel music syncs with the main track.

## `skybox` = `'sky_black'` (Text)
(Automatic) The skybox name to use for the map.

## `elev_type` = `'RAND'` (Text)
(Automatic) What type of elevator script to use:

This should be set to one of `RAND`, `FORCE`, `NONE` or `BSOD`

## `elev_horiz` (Text)
(Automatic) The horizontal elevator video to use.

## `elev_vert` (Text)
(Automatic) The vertical elevator video to use.

## `voice_id` = `'<NONE>'` (Text)
(Automatic) The ID of the selected voice pack.

## `voice_char` (Text)
(Automatic) Comma-separated list of characters in the pack.

## `cave_port_skin` (Whole Number)
(Automatic) If a Cave map, indicate which portrait to use.

* 0: 50's Cave
* 1: 80's Cave
* 2: 70's Cave 
* 3: 70's Cave with Caroline

## `voice_studio_inst` (Text)
(Automatic) Instance to use for monitor backdrop.

## `voice_studio_inter_chance` = `0.0` (Decimal Number)
(Automatic) Chance to switch to the voice character.

## `voice_studio_cam_loc`(`0 0 0`) (Vector)
(Automatic) Offset for the camera in the studio.

## `voice_studio_cam_pitch` = `0.0` (Decimal Number)
(Automatic) Pitch direction of the camera.

## `voice_studio_cam_yaw` = `0.0` (Decimal Number)
(Automatic) Yaw direction of the camera.

## `voice_studio_actor` (Text)
(Automatic) Indicates that an actor is in the instance.

If set, no bullseye is output with this name in voicelines.

## `voice_studio_should_shoot` = `False` (True/False)
(Automatic) Should turrets shoot at this character when shown?

