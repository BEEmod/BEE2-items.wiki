This is a list of answers to questions that have been frequently asked by users. If you are having problems with BEE2.4 or want to ask about a feature, check here.

If you can't find the answer to your question, ask on [Discord](https://discord.gg/hnGFJrz). Do not open an issue to ask a question.

If you *do* open an issue, make sure it follows the [BEE2.4 Contributing Guidelines](https://github.com/BEEmod/BEE2-items/blob/master/.github/contributing.md). **Failing to do so may result in your issue getting closed and, in extreme cases, your account getting banned**.

## General

#### Where is the executable?

The executable is located in the root of the extracted folder. If it's not there, you probably downloaded the wrong file. Make sure you download the mod from the [releases page](https://github.com/BEEmod/BEE2.4/releases), and *not* using the "Clone or download" button on the main page, as this will download the mod's source code rather than a compiled release.

#### How do I update BEEmod / I got an error, what should I do?

These general instructions, written by Lautaro, tend to fix most issues related to updating BEEmod, as well as issues with errors with the executable, or errors with building puzzles: [[Updating BEEmod]]. If you get an error while trying to compile a map, read up on [[How to report compiler errors]].

#### My anti-virus program flagged BEE2.4 as malware?

This is a known issue. Often, these programs will assume that if a file isn't commonly downloaded, it must be malware. Additionally, BEE2.4 does a lot of things that a virus might - copying a bunch of files into the folder for another program (Portal 2), and replacing executables with its own versions (the compilers). However, we can assure you that BEE2.4 does not contain any malicious code. If you don't believe us, [check for yourself](https://github.com/BEEmod/BEE2.4/tree/master/src); the entire project is open-source.

To solve this issue, simply add the folder where BEE2.4 is located and Portal 2's `bin/` folder to the antivirus exception/exclusion list.

#### How do I uninstall BEE2.4?

The most common answer to this question would be "verify the game files". However, this is **not** the correct way of uninstalling - although the editor items and style will be restored to default, editor textures will not be reverted and many custom assets added by BEE2.4 will be left in the game files. To fully uninstall BEE2.4, select the game you want to uninstall it from and choose `File > Uninstall from Selected Game`. This will completely remove BEE2.4 from the game, including editor textures and custom assets.

To uninstall BEE2.4 itself, simply delete the application folder.

#### BEE2 immediately crashes on startup with an error about `basemodui.txt`. How so I fix it?

Valve broke the syntax of this file in a Portal 2 update, causing BEEmod to be unable to properly read the file and crash. On Windows, this has been fixed in [v4.36.0](https://github.com/BEEmod/BEE2.4/releases/tag/2.4.36.1_) and later, so just updating will solve the problem. If you are using BEE2 on Mac, or need to keep using an old version of the mod for some reason, you'll want to open up `Portal 2/portal2_dlc2/resource/basemodui_english.txt` (regardless of your language) and add an extra `}` on a new line at the end of the file.

#### Do people playing my BEEmod maps need BEEmod installed to see the custom content, or play the map at all?

No. This was the case with the original BEEmod, but the BEE2 packs all custom content into the map automatically. (Or at least, it should. If something doesn't get packed, it's a bug; report it in the Issues section if it hasn't already been.)

#### What games does BEE2.4 support?	

BEE2.4 supports Portal 2 and Aperture Tag. Thinking With Time Machine support is planned, but not yet implemented. (BEE2.4 can be used with TWTM, but you will not have the time machine and several other things will be broken.) Destroyed Aperture support will also be added sometime after its release.

#### I exported my BEE2.4 map to Hammer and it won't compile/music won't play/<some other issue\>.

`puzzlemaker_export` does not work with BEE2.4, as the custom compiler is not able to modify the map and make it actually able to compile. To use BEE2 maps in Hammer, set Spawn Point to Elevator and disable Restart When Reaching Exit. Compile your map in Puzzlemaker, then open `maps/styled/preview.vmf` in Hammer and resave it under a different filename so it doesn't get overwritten. This method still has issues, however, and it's generally not a good idea to export Puzzlemaker maps to Hammer even without BEE2.

#### I'm using a pirated/cracked version of Portal 2, why won't BEE2.4 work?

We do not support cracked versions of Portal 2. If you want to use the BEE2, buy the game.

#### When is the next update for BEE2.4?

There are no set release dates for BEE2 updates. Sometimes they will be released every few weeks, and sometimes there will be months between updates. Instructions to run development versions of BEE2.4 can be found in the readme, if you want to test new features before they have been released.
	
#### Why can't I add labels to my issues?

Only [members of the BEEmod organization](https://github.com/orgs/BEEmod/people) are able to add labels. Please don't attempt to put "fake labels" in the issue title, it looks stupid and is just going to be edited out when the actual labels are applied.

#### What's Gitter and why did you stop using it?
	
[Gitter](https://gitter.im) is a chat service similar to Discord, the main difference being that Gitter is specifically designed to work with GitHub. Initially, Gitter was used for BEEmod chat. The Discord server was created in early 2017. While it was originally intended to exist alongside the Gitter chatrooms, everyone quickly moved to Discord and it became the main place to discuss BEEmod. Additionally, Discord allows much more control over permissions and channels, and is also just designed better overall. The original Gitter chatrooms still exist for archiving purposes, but they should not be used to chat for the reasons explained above. The BEEmod community can be found [here](https://gitter.im/BEEmod), and BenVlodgi's *really* old chatroom can be found [here](https://gitter.im/BenVlodgi/BEE2.4).

## Items and Styles

#### What's the difference between Regular Faith Plates and Mechanical Faith Plates/Regular buttons and Non-Embedded buttons?

In Old Aperture styles, Faith Plates are replaced with shaped Repulsion Gel. Switching the variant to Mechanical will change this to a prototype faith plate.

Non-Embedded buttons are only available on 1950s and 1960s. In these styles, Floor Buttons are embedded in the ground, which may cause placement errors with items below. Non-Embedded disables this, and puts the buttons directly on the floor. 1970s and 1980s never have embedded buttons.

#### How do I use Catwalks/Vactubes/Unstationary Scaffolds?

To use these items, you will need to connect them together with antlines. See their wiki pages: [[Vactubes]], [[Catwalks]] and [[Unstationary Scaffold]].

#### If an item like a button is connected to a Trigger Autosave, it'll save the game when that item is activated.

This isn't a question, but since people always seem to think this is the case it's here anyway. No, the Trigger Autosave has no actual inputs or outputs. Its connections are used only for resizing it. However, [a suggestion has been made to include this functionality](https://github.com/BEEmod/BEE2-items/issues/1077).

#### In the Bomb Cube's description it says it can destroy breakable glass, but I don't see the Breakable Glass item anywhere in the BEE2.4. Where is it?

Breakable Glass hasn't been reimplemented yet, it is planned though which is why it's mentioned in the Bomb Cube description.

#### When I change the angle of Portal 1 panels it makes a high-pitched/corrupted noise, how do I fix it?

This is a known issue which seems to be related to audio caching, as the audio files themselves sound correct. One fix that seems to work is running the command `snd_updateaudiocache` in the console, then restarting the game. There's no way currently to make the mod apply this automatically, which is why the issue hasn't properly been fixed.

#### Can you add BEE2.2/tspenAddons items to BEE2.4?

This is in progress. See [#95](https://github.com/BEEmod/BEE2-items/issues/95).

#### When will the new style *x* be released?

Styles take a lot of work to create and maintain. A list of planned styles can be found on the [[Upcoming Features]] page, though these have no set release dates.

## Disconfirmed Features
Features which are commonly requested but will not be added to the mod, either due to technical constraints or for other reasons.

#### Can you add Adhesion Gel/<some other custom gel\> to BEE2.4?

No. Adhesion Gel never functioned properly in any released version of Portal 2. It was replaced with Reflection Gel in the Peer Review update, keeping all the implemented Adhesion Gel effects (this is why it is "slightly sticky"). Gels are hard-coded into the game, so it's not possible to properly implement Adhesion Gel, or any other custom gel type. It is possible to [re-create Adhesion Gel](https://steamcommunity.com/sharedfiles/filedetails/?id=860192232) using various entities and scripts, but this involves tricks with rotating the map and can't be implemented in the Puzzlemaker. See [#426](https://github.com/BEEmod/BEE2-items/issues/426).

<!-- ADHESION GEL IS GREEN -->

#### Can you change the color of Reflection Gel to be different than Conversion Gel?

Once again, no. Reflection Gel is hardcoded to use the color of Conversion Gel (`portal_paint_color`) when on a surface, and the color of Propulsion Gel (`speed_paint_color`) on light bridges and when splashed on the screen. We can separately change the color of the blobs though, which has been done, making them a dark gray.

#### Can you expand the palette/add <feature\> to puzzlemaker?

No. Most of the Puzzlemaker is hard-coded and outside our reach. While we can modify the compiler, in-game textures/models/animations, and add new puzzle elements, we cannot change how the editor itself behaves, such as adding custom labels to item settings (hence the "Button Type" option on many items), allowing items to be dragged into the game/palette, create new UIs, or change the behavior of features such as number/type of connections per items, antline routing, or merging non-compatible items.

#### Can you make item *x* always show a checkbox?

No. The exit door item type is hard-coded to do that, it can't be added to custom items. However, checkboxes always appear on items with multiple connections, so you can connect the item to a NOT Gate with Connection Visibility set to None to make it appear. The gate itself will be removed during compile, so this will not increase the entity count.

#### Can you add custom voicelines / voicelines from mod *x* to BEE2.4?

It's not possible to properly pack voice lines into maps; while we can pack the actual lines easily, we can't pack the choreo files that are used for localization, subtitles, and chaining lines. Additionally, the developers of most mods (including Portal Stories: Mel) have said that they do not want people using their custom voice lines in maps.

#### Wait, but [15.ai](https://fifteen.ai) can generate custom voicelines for GLaDOS and Wheatley!

Great! Read the question above.

#### Can you add the ability to colorize buttons, so that they can only be activated by a matching cube?

This is possible, but it isn't going to be implemented because:
- It would be somewhat complicated to get working properly, might be confusing, and doesn't have much use.
- Cube colors can be customized, so the mapper could choose two colors that were so close together that they were indistinguishable but didn't work together.
- Some players may have colorblindness, again making the cubes hard to distinguish.

The purpose of the cube colorizer is to make it easier to tell which cubes came from which droppers, if one of them needs to be respawned as part of the puzzle. In this case it's fine if they can't be distinguished, since the player can just keep track of that themselves (as if the cubes were uncolored).

#### Can you add the ability to colorize light strips?

This is also possible; however, the refraction shader used by light strips isn't compatible with the property used to color other things (e.g. cubes). The app would need to generate individual textures for each selected color, then those would be applied in-game. For this reason, the feature isn't currently being worked on, but could possibly be added in the future.

#### Can you add lights that are toggled by an input?

The Source engine has very strict limits on toggleable lights. Only two dynamic lights can affect a single surface, and only 32 possible combinations of light states can exist across the entire map. This makes toggleable lights infeasible for a mod such as BEE2, as the majority of users are not going to be aware of these restrictions. Additionally, darkness is not meant to be used as a test element. It doesn't actually affect the puzzle in any way and is just annoying. So while this is technically possible to an extent, it's not going to be implemented either way.