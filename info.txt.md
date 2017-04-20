**To do:** Describe the definitions / conditions / config lines, inside this text file. This helps a lot to the community to understand how to perform a self-creation of addon´s package.

________________________________________________________________________________________

The concept from below is taken from the Half Grate item as an easy way to descrive how info.txt files works...

`"ID" "LAUTARO_HALF_GRATE"` // **This ID can be anything, since it doesn´t affect the package´s function at all.**      

`"Name"  "Half Grate"` // **If the item´s folder doesn´t have a property.txt file with a containing Description / Name of the item, the Beemod palette will be taking the one from the info.txt file. But if properties.txt exist and contains Name / Description, it will overwritte the one from info.txt.**     

`"Desc"  "Useful to walk a half block out"` // **The same from adove goes also for this patch.**     	
````
"Item"
{
"ID" "ITEM_LAUTARO_HALF_GRATE"` // This ID needs to be the same from the editoritem´s file, located in the item´s folder.

"All_conf" "half_grate"  // This patch is for a config file that will take effect in all the styled versions of the Item.    
"Version"  // I do not have idea what this patch is for, please fill this with the actual function...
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
}    <---- These three closing brackets are required to tell beemod to split between other things such as new items additions.
}
````
