When using BEE2.4 after installing a new version, old resources from past releases will not be overwritten, resulting in bugs that were fixed still being present and some things not working correctly. In order to solve this problem, you will have to do the following:

1. Make sure your antivirus is not blocking the BEE2.4 compilers that are located in the Portal 2 `bin` folder. Add the entire `bin` folder in your antivirus exception list; if the exception list only allows individual files, add `vbsp.exe` and `vrad.exe`. Otherwise, this can cause a compile error when building your puzzle.

2. Open BEEmod and click on `File > Uninstall From Selected Game`, and choose Yes in the dialog that appears.

3. Wait 1 minute while BEEmod resources are removed from Portal 2.
<!-- Shouldn't be necessary? Re-add if these steps suddenly stop working. Don't forget to fix the numbering!
4. Verify the Game Cache Files. 
-->
4. Make sure to have downloaded and unzipped the same Packages and Application version, otherwise bugs may occur. The latest version can be found at these links: [Application](https://github.com/BEEmod/BEE2.4/releases) and [Packages](https://github.com/BEEmod/BEE2-items/releases).

5. Click on: `File > Options`. Go to the Development tab, and uncheck the option `Preserve Game Directories`.

6. Choose your favorite Items & Style and export your palette to the game.

7. Happy mapmaking!