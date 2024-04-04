<!-- Don't edit. This is generated from text in the compiler code. -->

# VBSP_config Options List

This is a list of all current options for the config.
## `goo_mist` = `False` (True/False)
Add misty info_particle_systems to goo pits.

This appears most commonly in Portal 1 maps.
It can be disabled globally by a style var.

## `_tiling_template_` = `'__TILING_TEMPLATE__'` (Text)
Change the template used for generating brushwork. 

If changing this use caution and only modify texture orientations.
DO NOT change brush shapes or positions!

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

## `dynamic_pan_parent` = `'model_arms,panel_attach'` (Text)
The local name that the panel func_brush should parent to.
Adding the attachment name to the parent after a comma
automatically sets the attachment point for the brush.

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

## `goo_scale` = `1.0` (Decimal Number)
Scale of the goo textures.

## `pit_blend_light` (Text)
Color of lights in bottomless pits.

These are added at in the skybox and in the map, to blend together the
lighting. It should be set to the ambient light color.

## `superposition_ghost_alpha` = `50` (Whole Number)
The amount of transparency to give Quantum Superposition Ghost Cubes.

Ranges from 0-255.

## `goo_wall_scale_temp` (Text)
A template for rotation and scaling for `goo_wall` textures.

It should be a single brush cube - the wall is set to the same
rotation as the matching side. (The bottom is ignored).

## `generate_tidelines` = `False` (True/False)
Generate tideline overlays around the outside of goo pits.

The material used is configured by `overlays.tideline`.

## `global_pti_ents` = `'instances/bee2/global_pti_ents.vmf'` (Text)
The instance used for `global_pti_ents`.

This shouldn't need to be changed.

## `global_pti_ents_loc`(`-2400 -2800 0`) (Vector)
Location of global_pti_ents.

The default pos is next to `arrival_departure_ents`.
Note that many other entities are added at this point, since it's
sealed from the void.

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

## `sky_draw_first` = `False` (True/False)
(Automatic) Override r_sky_draw_last to fix issues with certain skyboxes.

## `voice_id` = `'<NONE>'` (Text)
(Automatic) The ID of the selected voice pack.

## `voice_char` = `''` (Text)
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

