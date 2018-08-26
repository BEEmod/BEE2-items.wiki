This is a list of answers to questions that have been frequently asked by users. If you are having problems with BEE2.4, check here.

If you can't find the answer to your question, ask on [Discord](https://discord.me/beemod). Do not open an issue to ask a question.

If you *do* open an issue, make sure it follows the [BEE2.4 Contributing Guidelines](https://github.com/BEEmod/BEE2-items/blob/master/.github/contributing.md). **Failing to do so may result in your issue getting closed and, in extreme cases, your account getting banned**.

## General

#### How do I update BEEmod / I got an error, what should I do?

These general instructions, written by Lautaro, tend to fix most issues related to updating BEEmod, as well as issues with errors with the executable, or errors with building puzzles: [[Updating BEEmod]]

#### Is BEE2.4 available on Mac?

Yes and no. While the app and compilers are fully Mac-compatible, release versions for Mac haven't been available since Pr23 due to some issues with Python. In order to use BEE2.4 on Mac, you would need to build it from source manually. There are [instructions to do that in the BEE2.4 README](https://github.com/BEEmod/BEE2.4#build-from-source-mac).

#### How do I uninstall BEE2.4?

The most common answer to this question would be "verify the game files". However, this is **not** the correct way of uninstalling - although the editor items and style will be restored to default, editor textures will not be reverted and many custom assets added by BEE2.4 will be left in the game files. To fully uninstall BEE2.4, select the game you want to uninstall it from and choose `File > Uninstall from Selected Game`. This will completely remove BEE2.4 from the game, including editor textures and custom assets.

To uninstall BEE2.4 itself, simply delete the application folder.

#### Do people playing my BEEmod maps need BEEmod installed to see the custom content, or play the map at all?

No. This was the case with the original BEEmod, but the BEE2 packs all custom content into the map automatically. (Or at least, it should. If something doesn't get packed, it's a bug; report it in the Issues section if it hasn't already been.)

#### What games does BEE2.4 support?	
BEE2.4 supports Portal 2 and Aperture Tag. Thinking With Time Machine support is planned, but not yet implemented. (BEE2.4 can be used with TWTM, but you will not have the time machine and several other things will be broken.) Destroyed Aperture support will also be added sometime after its release.
	
#### Why can't I add labels to my issues?
Only [members of the BEEmod organization](https://github.com/orgs/BEEmod/people) are able to add labels. Please don't attempt to put "fake labels" in the issue title, it looks stupid and is just going to be edited out when the actual labels are applied.

#### What's Gitter and why did you stop using it?	
[Gitter](https://gitter.im) is a chatting service similar to Discord, the main difference being that Gitter is specifically designed to work with GitHub. This worked great, but we decided to switch to Discord because it allows much more control over permissions and channels, and is also just designed better overall. Since it wasn't possible for us to copy the messages over, the old Gitter community and the chatrooms in it still exist, although they should not be used to chat. The BEEmod community can be found [here](https://gitter.im/BEEmod), and the *really* old BenVlodgi chatroom can be found [here](https://gitter.im/BenVlodgi/BEE2.4).

## Items

#### What's the difference between Regular Faith Plates and Mechanical Faith Plates/Regular buttons and Non-Embedded buttons?

In Old Aperture styles, Faith Plates are replaced with shaped Repulsion Gel. Switching the variant to Mechanical will change this to a prototype faith plate.

Non-Embedded buttons are only available on 1950s and 1960s. In these styles, Floor Buttons are embedded in the ground, which may cause placement errors with items below. Non-Embedded disables this, and puts the buttons directly on the floor. 1970s and 1980s never have embedded buttons.

#### How do I use Catwalks/Vactubes/Unstationary Scaffolds?

To use these items, you will need to connect them together with antlines. See their wiki pages: [[Vactubes]], [[Catwalks]] and [[Unstationary Scaffold]].

#### If an item like a button is connected to a Trigger Autosave, it'll save the game when that item is activated.

This isn't a question, but since people always seem to think this is the case I put it here anyway. No, the Trigger Autosave has no actual inputs or outputs. Its connections are used only for resizing it. However, [a suggestion has been made to include this functionality](https://github.com/BEEmod/BEE2-items/issues/1077).

#### In the Bomb Cube's description it says it can destroy breakable glass, but I don't see the Breakable Glass item anywhere in the BEE2.4. Where is it?

Breakable Glass hasn't been reimplemented yet, it is planned though which is why it's mentioned in the Bomb Cube description.

#### Why won't cube droppers drop any cubes/why isn't music working?

These issues are caused by the game using old resources from past releases. To solve them, you have to unmount Portal 2 (or Aperture Tag) from BEE2.4 and then remount it. Further instructions on the [[Updating BEEmod]] page.

## New Features

#### Can you add BEE2.2/tspenAddons items to BEE2.4?

This is in progress. See [#95](https://github.com/BEEmod/BEE2-items/issues/95).

#### When will the new style *x* be released?

New styles are planned for future versions. See [[Upcoming Features]].

#### When is the next update for BEE2.4?

Updates are released every few months. But if you can't wait that long, or you want to test new features before they're released, then you can check the README and install the development version.

#### Can you add Adhesion Gel to BEE2.4?

No. Adhesion Gel never functioned properly in any released version of Portal 2. It was replaced with Reflection Gel in the Peer Review update, keeping all the implemented Adhesion Gel effects (this is why it is "slightly sticky"). It is possible to re-create Adhesion Gel using various entities and scripts, but it involves tricks with rotating the map and wouldn't work in the Puzzlemaker. See [#426](https://github.com/BEEmod/BEE2-items/issues/426).

#### What about \<some other custom gel\>?

No, it's not possible to add custom gels.

#### Can you make it so more items can be added to the palette somehow?

No. Most of the editor is hard-coded into Portal 2, which means the palette size is fixed to 4x8 (32 items). We can't make it bigger, or add a scroll-bar, tabs, etc. The game also must be reloaded to change items, meaning we can't use any tricks with swapping out items while the game is running. This is the same reason we can't change property names, or add new movement handles - the existing ones are hard-coded into the game.

#### Can you add \<feature\> to puzzlemaker?

No. Like stated above, the editor is mostly hard-coded and outside our reach. While we can modify the compiler, in-game textures/models/animations, and add new puzzle elements, we cannot change how the editor itself behaves, such as adding custom labels to item settings (hence the "Button Type" option on many items), allowing items to be dragged into the game/palette, create new UIs, or change the behavior of features such as number/type of connections per items, antline routing, or merging non-compatible items.

#### Can you make item *x* always show a checkbox?

No. The exit door item type is hard-coded to do that, it can't be added to custom items. However, checkboxes appear on any item when it has multiple connections, meaning you can connect the item to a NOT Gate with Connection Visibility set to None to make it appear.

#### Can you add voicelines from Portal Stories: Mel/custom voicelines to BEE2.4?

No. The developers of Portal Stories: Mel said they don't want people using Virgil or AEGIS voicelines in their own maps. As for custom voicelines, those cannot be added because they lack features that regular voicelines possess, among which are subtitles and waiting for other voicelines so they don't overlap.