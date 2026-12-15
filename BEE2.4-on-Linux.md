Support for BEE2.4 on Linux is currently experimental, so we do not yet provide downloads for it alongside the main releases. Linux builds of BEE2.4 can be obtained either from [GitHub Actions](https://github.com/BEEmod/BEE2.4/actions/workflows/build.yml) (requires an account) or by [[building from source]] yourself.

> [!IMPORTANT]
> **BEE2 and its compiler hooks will currently fail to run in Wine/Proton**, due to a compatibility issue which cannot be fixed by us. By extension, this means you **must** use the native Linux version of Portal 2, and not the Windows version in Proton.
>
> To select the version of the game used, open its properties in Steam and go to the compatibility tab. The compatibility tool to use should be set to "Steam Linux Runtime 1.0".

## Current known issues
- **The Puzzlemaker is entirely broken on Linux by default** - see [[below|BEE2.4 on Linux#Fixing the Puzzlemaker]] for a workaround
- Some assets fail to be packed due to case-sensitivity issues, so you might notice missing sounds, and published maps will have some assets missing for players without BEE2.
  - This is fixed in the latest version of [srctools](https://github.com/TeamSpen210/srctools), so if you are building from source you can pull and install that instead of the version from PyPI in order to fix the issue.
- Various UI bugs, especially when running under XWayland:
  - Subpanes won't move until they've been dragged once, and might jump around when doing certain actions
  - Certain dialogs appear unusably small by default
  - Tooltips are buggy, they might appear in the top-left corner of the screen, or repeatedly appear/disappear on top of the hovered option instead of next to it.

## Fixing the Puzzlemaker
Valve broke the Puzzlemaker on Linux in a 2023 Portal 2 update, and has yet to fix it as of November 2026. You will need to downgrade `filesystem_stdio.so` to a working version in order to get it functional again. The easiest and safest way to do this is through the Steam console. Paste the following URL into your browser, and click OK if a dialog appears:
```
steam://open/console
```

This will open Steam and focus the normally-hidden console tab, which will now remain visible until the next time Steam is restarted. In the console, run the following command:
```
download_depot 620 661 2854055004190207766
```

Wait a bit for the download to finish, which will be indicated with the message `Depot download complete`. Once it's done, copy `bin/linux32/filesystem_stdio.so` from the location specified in the message to the corresponding location in your Portal 2 install.

> [!TIP] 
> If you have the game installed to the root drive and are running the latest version of the Steam client, this can be done with the following command in your regular terminal:
> ```
> cp "$HOME/.steam/steam/steamrt64/steamapps/content/app_620/depot_661/bin/linux32/filesystem_stdio.so" \
>    "$HOME/.steam/steam/steamapps/common/Portal 2/bin/linux32/filesystem_stdio.so"
> ```

Lastly, if you think it's dumb that you had to do this in the first place, go [leave a comment on the issue](https://github.com/ValveSoftware/portal2/issues/403) and [contact Steam Support](https://help.steampowered.com/en/wizard/HelpWithGameIssue/?appid=620&issueid=705) to let Valve know that you want this fixed.

The downloaded depot will never be deleted unless you manually download a different version through the console. Thus, if the patch is ever undone by a Portal 2 update or file validation, you only need to repeat the copy step.

## Use on SteamOS
Steam Deck support is officially tested and verified to work as well as desktop Linux systems. Steam Machine, Steam Frame, and third-party SteamOS devices have not been tested as far as we know, but they should work in theory. If you have used BEE2 on one of these systems, please edit this page to note if it works as well as any specific quirks you encountered.

We recommend using BEE2 in desktop mode, as the multi-window setup doesn't play nicely with gaming mode. If you do choose to use BEE2 in gaming mode, expect to do a lot of manually switching between windows using the Steam menu. You'll also need to set up a controller configuration which allows you to use the mouse (the built-in "Web Browser" template is more than sufficient for this).

## Troubleshooting
### BEE2 doesn't start and no error dialog appears
Try running BEE2 from a terminal, which should allow the error to display there. If the error mentions a missing `glibc` version, make sure you have the latest system updates installed. If this doesn't fix the problem, the CI builds are likely not compatible with your distro and you'll need to [[build from source|building from source]].

### Map compiling gets stuck at the very start
You need to apply the [[Linux Puzzlemaker fix|BEE2.4 on Linux#Fixing the Puzzlemaker]]. (Even if you've done it before, it could have been reverted by a Portal 2 update or file validation.)

### Maps fail to compile
Open the developer console, the compile log should have been printed as a large block of red text. If you don't see it, run the command `developer 1` and then try compiling the map again.

If the last line of the compile log says something like `Could not open instance file instances/bee2_corridor/.../corr_<NUMBER>.vmf`, then the BEE2 compiler hooks aren't being run. This most likely indicates that you're using the Proton version of Portal 2. To switch to the native Linux version, open Portal 2's properties in Steam, go to the compatibility tab, and set the used compatibility tool to "Steam Linux Runtime 1.0". You'll then need to [[fix the Puzzlemaker|BEE2.4 on Linux#Fixing the Puzzlemaker]] and re-export.

### Something else

If the above sections didn't fix your problem or you're having a different issue, please [open an issue](https://github.com/BEEmod/BEE2.4/issues/new?template=app-crash.yml) with any error output included.