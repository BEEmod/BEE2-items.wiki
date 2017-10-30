**Work In Progress** *This page is a work in progress. As such, it is incomplete. You can contribute using the "Edit" button at the top of the page.*

**To do:** Describe the definitions/conditions/blocks inside this text file. This greatly helps to the community to understand how to perform the self-creation of an addon´s package.

________________________________________________________________________________________

The concept below is taken from the Half Grate item as an easy way to describe how info.txt files work.

`"ID" "LAUTARO_HALF_GRATE"` // **This ID can be anything, since it doesn´t affect the package´s function at all.**      

`"Name"  "Half Grate"` // **If an item´s folder doesn´t have a property.txt file containing a description or a name, the Beemod palette will take the data from the info.txt file. But if properties.txt exists and contains Name / Description, it will override the data from info.txt.**     

`"Desc"  "Useful to walk a half block out"` // **The same from above also goes for this patch.**     	
````
"Item"
{
"ID" "ITEM_LAUTARO_HALF_GRATE"` // This ID needs to be the same from the editoritem file, located in the item´s folder.

"All_conf" "half_grate"  // This patch is for a config file that will take effect in all of the styled versions of the Item.    
"Version"  // _This patch's function is unknown. If you know, please help the BEEMod community and add information!_
{
"Styles"  // This patch meets the funtion of detecting the whole string of styled items from below.
{
"BEE2_CLEAN" "half_grate_clean" // <--- This patch tells Beemod which style is using your item. The folder´s name of the item, at the end of the name it must have the style´s name: "example_clean". 
"BEE2_OVERGROWN" "half_grate_over" //        ""       ""
"BEE2_1950s" "half_grate_50s"  //            ""       ""
"BEE2_1980s" "half_grate_80s"  //            ""       ""
"BEE2_PORTAL_1" "half_grate_p1" //           ""       ""
"BEE2_BTS" "half_grate_bts"  //              ""       ""     
} 
}    <---- These three closing brackets are required to split between other things such as new items additions on this file.
}
````
