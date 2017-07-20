# Overview
`vbsp_config` is the main config file for the compiler. It defines all the transformations which occur, and all the options set in items. The final file is produced by joining together all the sub-files in each item, style, and other object as appropriate. There are many top-level blocks, all with different purposes.

# General style options

This sets many style-specific options, which changes how the compiler behaves for each style. This is generally only set in each style, but can be also set in items. All options either have a default value or are optional.

The format is very simple:

	"Options"
		{
		"Option Name" "Value"
		}

[[List of all options|vbsp_config_options]]

# Conditions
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

See the [[list of all Conditions.|vbsp_config_conditions]] for config options.

## Metaconditions

"Metaconditions" are additional conditions automatically run in the compiler. These are not directly configurable, but do have a priority value. This allows running other conditions before or after the specific event.

## Special Filenames
In many `vbsp_config` values, special names can be used to refer to instances set in editoritems, so the same config can apply to multiple editoritems. This takes the form:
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