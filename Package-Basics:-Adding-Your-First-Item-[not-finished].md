# Making packages [for beginners]

## The package structure
Your folder should resemble something around the lines of this:
```
Package Name
│   info.txt
│
├───items
│   └───your_item
│           editoritems.txt
│           properties.txt
│           vbsp_config.cfg
│
└───resources
    ├───BEE2
    │   └───items
    │       └───clean
    │               your_item.png //this is the item icon displayed in the bee gui
    │
    ├───instances
    │   └───clean
    │       └───items
    │           └───your_item
    │                   your_item.vmf //this is what is added into the level wherever you place your item
    │
    ├───materials
    │   ├───BEE2
    │   │   └───models
    │   │       └───props_map_editor
    │   │           └───your_item
    │   │                   your_item.vmt //this is the texture used by the in-game editor
    │   │
    │   └───models
    │       └───props_map_editor
    │           └───palette
    │               └───bee2
    │                       your_item.vtf //this is the palette icon in the in-game editor
    │
    └───models
        ├───props_map_editor
        │       your_item.dx90.vtx //these files are the model that is displayed in the editor
        │       your_item.mdl
        │       your_item.vvd
        │
        └───puzzlemaker
                selection_your_model.3ds //this file determines where the editor considers the model to be
```

### What is info.txt?
info.txt is what tells bee what your package contains and where to find its contents. This file should be at the root of every package.

### What is editoritems.txt?
editoritems.txt defines how your item will behave in the in-game editor as well as how it will turn out when in an actual map.

### What is properties.txt?
properties.txt is a small file that gives bee a little more information about your item. The info put here will be displayed in the bee gui when your item is clicked on.

### What is vbsp_config.cfg?
vbsp_config.cfg lets bee give your item more flexibility by allowing you to change how your item will behave in levels. This allows for things such as rotation-based variants, random variants, and different items for different portalability.

## How to make an info.txt
> Not done yet


## How to add an item
#### How to make a properties.txt
> Not done yet


#### How to make an editoritems.txt
> Not done yet

## How to add subtypes
#### The Different Subtypes
> Not done yet

#### When vbsp_config.cfg is needed
> Not done yet


## How to make a 3d model for the editor
#### Making models
> Not done yet

#### Exporting models
> Not done yet

#### Compiling models
> Not done yet

