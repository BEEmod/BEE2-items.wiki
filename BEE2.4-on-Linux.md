Support for BEE2.4 on Linux is currently experimental, so we do not yet provide downloads for it alongside the main releases. Linux builds of BEE2.4 can be obtained either from [GitHub Actions](https://github.com/BEEmod/BEE2.4/actions/workflows/build.yml) (requires an account) or by [[building from source]] yourself.

Note that Wine/Proton cannot currently be used to run the Windows version of BEE2.4. This is caused by an incompatibility with a core library we use and not fixable by us. As a result, you **must** use the native Linux version of Portal 2, and not the Proton version. To check or modify the version used, open the game's properties in Steam and go to the compatibility tab. The compatibility tool to use should be set to "Steam Linux Runtime 1.0".

## Current known issues
- **The Puzzlemaker is entirely broken on Linux by default** - see [[below|BEE2.4 on Linux#Fixing the Puzzlemaker]] for a workaround
- Some assets fail to be packed due to case-sensitivity issues, so you might notice missing sounds, and published maps will have some assets missing.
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

## Troubleshooting
If BEE2 isn't starting and you're not getting an error dialog, try running it from a terminal, which should allow the error to display there. If the error mentions an incompatible `glibc` version, make sure you have the latest system updates installed, as the requirements for this in the CI builds recently increased.

If it's still not starting after installing system updates, or the error you get is something different, please [open an issue](https://github.com/BEEmod/BEE2.4/issues/new?template=app-crash.yml) with the error output included.

## Use on Steam Hardware
Steam Deck support is officially tested and verified to work as well as desktop Linux systems. Steam Machine and Steam Frame are untested as far as we know, but it should work in theory. If you have used BEE2 on one of these systems, please edit this page to note if it works as well as any specific quirks you encountered.

We recommend using BEE2 in desktop mode, as the multi-window setup doesn't play nicely with gaming mode. If you do choose to use BEE2 in gaming mode, expect to do a lot of manually switching between windows using the Steam menu. You'll also need to set up a controller configuration which allows you to use the mouse (the built-in "Web Browser" template is more than sufficient for this).