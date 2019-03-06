This is a list of known bugs in the current release of the BEE2 (version 4.32.2). Because the developers of the mod already know about these issues, they do not need to be reported on GitHub, and have most likely been fixed for the next release. If an issue was originally reported on GitHub, the page will be linked here.

## Known Issues

### Music Preview Crash

**Bug:** Attempting to preview music crashes the BEE2. ([BEE2.4#1035](https://github.com/BEEmod/BEE2.4/issues/1035))

**Workaround:** Just don't use the in-app music preview, it will work fine in-game. Alternatively, you can open music files yourself in an external program, or use PR31.

**Status:** Fixed for next release

### Custom Thumbnail Crash

**Bug:** Attempting to set a custom thumbnail crashes the BEE2.

**Workaround:** Create a `config` folder in the BEE2 directory.

**Status:** Fixed for next release

### 1960's Compile Error

**Bug:** 1960's maps will not compile.

**Workaround:** Switch the observation grate to the room variant. The issue is caused by a missing instance for the grate.

**Status:** Fixed for next release

### Broken Co-op Exit

**Bug:** The Co-op exit door won't open in Clean style, even when both players stand in front of it.

**Workaround:** Use a different style (may not fix the problem), or an old version of the BEE2 from before the bug was introduced.

**Status:** Not fixed