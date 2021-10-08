This is a list of known bugs in the current release of the BEE2 (version 4.34.x). Because the developers of the mod already know about these issues, they do not need to be reported on GitHub, and have most likely been fixed for the next release. If an issue was originally reported on GitHub, the page will be linked here.

## Known Issues

### [BEEMOD2 Config folder is not being generated (FileNotFoundError: No such file or directory)](https://github.com/BEEmod/BEE2.4/issues/1624)
* Version: `4.40.1`
* Error: `BEEmod crashes immediately when it is started on Windows for first time BEEmod users.`
* Workaround:
```
Press WINDOWS+R or type run in the start menu.
Enter %AppData%.
Open the folder "BEEMOD2", if it doesn't exist them make it.
Make a new folder and name it "Config"
```