The **Standing Fizzler** is an item in BEE2.4 created by [Lautaro](http://steamcommunity.com/profiles/76561198046602127/). It is a fizzler in standing position which is supported by 4x1x1 sized blocks at each side of it, which makes it very much practical since you do not have to add any surfaces on each side just to support their frames. Good if you want to free up geometry space around the fizzler when you have to use it for specific spots.

## Usage

This item can be used to replace the fizzler from the vanilla editor for some situations where adding extra block geometry just to support their frames would not look good and would be a waste of geometry space. Here are some basic examples with illustrative pictures, showing the item´s possibilites where it could be used to be placed in a block where the player or test elements are supposed to go across:

![20171222131728_1](https://user-images.githubusercontent.com/12244376/34308790-b7ea6446-e72d-11e7-94e8-b2ac87bb37ca.jpg)


Also it could be used to stop players from using certain test elements such as Light Bridges in a specific spot until the fizzler is disabled via connection/s: 

![20171222131815_1](https://user-images.githubusercontent.com/12244376/34308862-fd4cb534-e72d-11e7-85ba-c408a9cb7c11.jpg)

Another example would be on a corridor made of blocks which conducts the player from the side of a puzzle to another as shown on the picture from below:

![20171222131855_1](https://user-images.githubusercontent.com/12244376/34308549-b5dd7dec-e72c-11e7-9a2c-d147611b4720.jpg)


-------------------------------------------------------------------------------------------

## Special Features

**Auxiliary pillars and colour of the surface:** each pillar will match the colour of the surface it is mounted on. If the block where the pillar/s is supposed to be attached is not present, auxiliary pillar/s with their appropriate size will be added to keep supporting the fizzler and the colour will be taken from there:

![20171222192818_1](https://user-images.githubusercontent.com/12244376/34314156-ae377cc8-e74f-11e7-806f-2899ad1c1fd9.jpg)

**Gridded surfaces:** these will be generated on the surfaces where the pillars are mounted on:

![20171222163541_1](https://user-images.githubusercontent.com/12244376/34313096-8fd35c82-e747-11e7-9388-56116efff2b2.jpg)

**Free of texture overlaps:** there is an intelligent system in the configuration file of the item which was developed for particular situations. When any of the pillars are inside of a block, this system prevents issues such as texture overlaps from appearing:

![20171222184608_1](https://user-images.githubusercontent.com/12244376/34314482-d6f8a5bc-e752-11e7-909e-f8c31c980380.jpg)

## Properties

* It can be resized up to 3 levels by using their **ButtonType Property**.
* It is able to be placed in 8 different positions like a light strip within a block.
* Connect to... - Used to connect this item to another, through inputs and outputs. *Connection visibility* controls how this connection appears, and *Remove connections* will remove an existing connection.
    * This item supports inputs, to toggle the field on/off.
    * Set a custom field type by connecting this item to a standard fizzler of that type (which will be removed).
* Start Enabled - Choose whether or not the fizzler should start active.

## Gallery

Palette icon:

![standing_fizzler](https://raw.githubusercontent.com/BEEmod/BEE2-items/master/packages/Lautaro/standing_reclined_fizzlers/resources/BEE2/items/standing_fizzler/clean/standing_fizzler.png)

Custom fields:

![image](https://user-images.githubusercontent.com/5349111/87888023-dfa0c700-c9de-11ea-8dc1-f783eec40f59.png)
![image](https://user-images.githubusercontent.com/5349111/87888076-31495180-c9df-11ea-92a7-844eb2696a0f.png)