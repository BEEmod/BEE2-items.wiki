#Packages

Packages are container files which hold all needed resources and instructions for a set of items or anything else. They can be either a zip file, or a folder with specific contents.

# Folder Structure

```
- <Package>
  - items
    - <Style>
      - editoritems.txt
      - properties.txt 
      - vbsp_config.cfg
  - resources
    - BEE2
    - instances
    - materials
    - music_samp
    - models
    - sound
    - scripts
  - info.txt
```


#info.txt
All packages must contain an `info.txt` file located in the zip root. This defines what objects are present inside the package. 

	"ID" "BEE2_PACK_EXAMPLE"
	"Name" "Example Package"
	"Prerequisites"
		{
		"Package" "OTHER_PACKAGE_1"
		"Package" "OTHER_PACKAGE_2"
		}
	
	"Item"
		{ ... }
	"Override"
		{
		"Item"
			{ ... }
		}
All packages must have a unique `ID` to identify themseleves. The `Name` should be a short human-readable string describing the package. This will be displayed in the _Manage Packages_ window in the BEE2. If a package contains a `Prerequisites` section, all the listed package IDs must be installed. If any are missing, the package will be ignored entirely. This makes it possible to refer to objects or resources in another package, without errors or missing content.  As a special case, `<MEL_MUSIC>` and `<TAG_MUSIC>` cause a package to only be active if the music for the given game is found.

All other blocks define object types. These must also have an `ID` to uniquely identify them, but vary in their other contents. If object definitions are placed in an `"Overrides"` block, they are instead used to 'override' an existing item from another package. The ID should match another item (if no match is found, the definition is ignored). The configuration is merged with the original item config. This can be used to add additional styles to items for example, or otherwise extend objects.

#Resources
The `resources` subfolder contains all the resources needed for the package contents to be used. These will be copied to the correct places as needed. The `instances` folder is copied to `sdk_content/maps/instances/BEE2/`, and should hold the instances by items. The `BEE2` folder holds PNG images used in the application UI (since the BEE2 cannot currently read VTFs). `music_samp` should contain short OGG copies of music tracks, for preview in the app. All other folders are directly copied to the game.

#Object Types

## `"Item"`
Items define items that can appear on the palette. The `ID` matches the `Type` in `editoritems.txt`.

	"Item"
		{
		"ID" "ITEM_XXX"
		"Description" ...
		"AllDescLast" "0"
		"needsUnlock" "0"
		
		"Version"
			{
			"ID"   "VER_DEFAULT"
			"Name" "Regular"
			"Styles"
				{
				"STYLE_ID" "folder_name"
				}
			}
		}

## `"Style"`

## `"PackList"`
This defines a list of files which can be packed into the map. 