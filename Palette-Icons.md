**To-do:** This guide is over-complicated, you don't need to decompile and recompile everything, you can just rename the files or edit the registry to change which model the camera data is associated with. Update the article with these methods.

**To-do:** It's possible to use Blender to create infinite-perspective renders of things (this is what the Minecraft Wiki does for its [block renders](https://minecraft.gamepedia.com/Minecraft_Wiki:Standardized_views)). Look into this, it would probably work better than screenshotting the model.

**Note:** Konclan has started work on a blender plugin for rendering icons https://github.com/Konclan/blender-icon-renderer

---

There is a special way to get a fixed angle using Model Viewer which allow us to make nice Palette Icons for all styles. For this method, you'll need to get the [Crowbar](steamcommunity.com/groups/CrowbarTool) decompile tool.  
 
1. Launch Model Viewer:  
 
![Image](https://user-images.githubusercontent.com/12244376/33600087-f9b10268-d986-11e7-9901-4000bbc8e972.png) 

2. Load the Clean version of the model and set the desired angle by dragging **Left Click** on the model, and use **Right Click** to **Zoom in/out:**   
 
![sin titulo](https://user-images.githubusercontent.com/12244376/33601275-7ab4a0ec-d98a-11e7-8e9e-972e291e1984.png) 
 
3. Choose your favorite background color. It is recommended that you use the same one as the original palette icons has:  
 Color:
* RGB = 229, 233, 233
* HEX = #e5e9e9

![sin titulo](https://user-images.githubusercontent.com/12244376/33608912-c9630976-d9a4-11e7-8ddf-8b33bc89b19a.png) 
 
 
4. Once you are sure about the desired angle, close Model Viewer. 
 
5. Launch [Crowbar](steamcommunity.com/groups/CrowbarTool) to decompile the styled versions of that model you previously loaded on Model Viewer.  
 
6. Make separated folders for each decompiled model, then rename each decompiled model to the same name of the Clean one by editing the line that contains the model´s name on the QC file: `$ModelName "insert_the_name_here.mdl` 
  
7. Recompile the models and drag the one of the style you want to start making the screenshot, to the `props_map editor` folder which is located at `Portal 2\bee2\models\props_map_editor` and replace the clean version for it.  
 
8. Launch BEEmod and set the style of the dragged model. **Note that BEEmod will not be able to change Style successfully unless you have closed Portal 2 Authoring Tools.** 
 
9. Now launch Model Viewer and load the model. You will have it in the fixed angle.  
 
10. Unfortunately, due to some application´s deficiencies, the "take screenshot" option in Model Viewer will generate a defective picture, so you will have to hit the key "Prt Src" seen in the picture from below, and paste the image in some image editor and cutting it. 
 
![wfwf](https://user-images.githubusercontent.com/12244376/33609295-5571d568-d9a6-11e7-875d-758e8baae388.png) 
 
_________________________________________________________ 
 
 
**The result of this method:** 
 
![reclined_fizzler](https://user-images.githubusercontent.com/12244376/33599396-cfb0aaba-d984-11e7-871a-f4e5257b2d3d.png) 
![reclined_fizzler](https://user-images.githubusercontent.com/12244376/33599502-1bf3a300-d985-11e7-8e55-992bf6a4fb98.png) 
![reclined_fizzler](https://user-images.githubusercontent.com/12244376/33599466-0495f67c-d985-11e7-807d-356191db6938.png) 
![reclined fizzler](https://user-images.githubusercontent.com/12244376/33599495-161f5bfe-d985-11e7-9ffc-60ebe3c1eef5.png) 
![reclined_fizzler](https://user-images.githubusercontent.com/12244376/33599510-234c5a48-d985-11e7-8e6b-2bb2ac11a0ef.png) 
 