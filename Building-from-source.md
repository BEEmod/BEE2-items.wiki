# Building BEE2.4 from source

Build on the same OS you plan to run BEE2 on. The current build workflow targets 64-bit Python 3.12.

## Requirements and source

Install Git and 64-bit Python 3.12 or later. On Windows, install Git and Python with Tcl/Tk.  
On Linux, also install the distro’s Python Tk bindings, `python3-venv`, and the `libspatialindex` runtime library. 
```bash
# Debian/Ubuntu
sudo apt install git python3 python3-venv python3-tk libspatialindex-dev  

# Arch Linux
sudo pacman -S git python tk spatialindex
```

Clone the default branch, or use the `dev` branch instead:

```bash
git clone --recurse-submodules https://github.com/BEEmod/BEE2.4.git
# Or: git clone --branch dev --recurse-submodules https://github.com/BEEmod/BEE2.4.git
cd BEE2.4
```

For an existing checkout, run `git submodule update --init --recursive` from its root.

## Install and build

Create and activate a virtual environment from the repository root:

```bash
# Linux
python3 -m venv .venv
source .venv/bin/activate

# Windows PowerShell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies and build the compiler first, then the app:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install --upgrade 'pyglet>=2.1.19'
cd src
python -m PyInstaller --distpath ../dist/64bit/ -y compiler.spec
python -m PyInstaller --distpath ../dist/64bit/ -y BEE2.spec
cd ..
```

The app is in `dist/64bit/BEE2/` (`BEE2` on Linux, `BEE2.exe` on Windows). `dev-requirements.txt` is only needed for tests and development tools. The build may refresh generated localization files; review `git status` and keep your translation edits.

### Windows FFmpeg

Windows builds require 64-bit **LGPL shared** FFmpeg DLLs. Create `libs/` and place one [BtbN FFmpeg shared ZIP](https://github.com/BtbN/FFmpeg-Builds/releases) there (the build workflow uses `ffmpeg-master-latest-win64-lgpl-shared.zip`). Alternatively, extract its `bin/` DLLs into `lib-64/`. Do not use the Windows archive on Linux; Linux audio has separate runtime requirements.

### Linux sound effects

Linux UI sounds use Pyglet’s FFmpeg decoder and OpenAL output. Install the system runtime libraries:

```bash
# Debian/Ubuntu
sudo apt install ffmpeg libopenal1

# Arch
sudo pacman -S ffmpeg openal
```

## Add packages and run

For release packages, download the `*_packages.zip` (and optionally `*_music.zip`) from [BEE2-items releases](https://github.com/BEEmod/BEE2-items/releases). Put the `.bee_pack` files in `dist/64bit/BEE2/packages/` and use compatible app/package versions.

To compile development packages, clone the two package repositories beside `BEE2.4`:

```bash
cd ..
git clone --branch dev https://github.com/BEEmod/BEE2-items.git dev-items
git clone --branch dev https://github.com/BEEmod/BEE2-music.git music-dev-items
cd dev-items
source ../BEE2.4/.venv/bin/activate  # PowerShell: ..\BEE2.4\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python compile_packages.py --confirm --overwrite --zip "" \
  --output build-output/packages packages ../music-dev-items/packages
cp build-output/packages/*.bee_pack ../BEE2.4/dist/64bit/BEE2/packages/  # PowerShell: Copy-Item instead of cp
```

`--overwrite` clears only `build-output/packages`; keep other files out of that directory. Launch `dist/64bit/BEE2/BEE2` on Linux or `dist/64bit/BEE2/BEE2.exe` on Windows.

### Linux Shortcut

Create a file named `bee2.desktop` with these contents, replacing `/path/to/BEE2.4` with the full path to your checkout:

```ini
[Desktop Entry]
Type=Application
Name=BEE2.4
Comment=Launch BEE2.4
Exec=/path/to/BEE2.4/dist/64bit/BEE2/BEE2
Path=/path/to/BEE2.4/dist/64bit/BEE2
Terminal=false
Categories=Game;
```

Make it executable, then launch it:

```bash
chmod +x bee2.desktop
```

You can move the file to your desktop or applications folder. If your desktop environment asks, allow it to launch.

### Windows Shortcut

In File Explorer, open `dist\64bit\BEE2`, right-click `BEE2.exe`, and click **Create shortcut**. Move the shortcut wherever you want.


## Linux Portal 2 workaround

Portal 2’s Puzzle Maker is broken on new Linux installs. Replace `filesystem_stdio.so` with the older copy from depot `661`: open Steam’s console with `steam -console` and run `download_depot 620 661 2854055004190207766`. Then back up the installed file and copy the downloaded one into place:

```bash
cp -n "$HOME/.steam/steam/steamapps/common/Portal 2/bin/linux32/filesystem_stdio.so" \
      "$HOME/.steam/steam/steamapps/common/Portal 2/bin/linux32/filesystem_stdio.so.bak" &&
cp "$HOME/.steam/steam/ubuntu12_32/steamapps/content/app_620/depot_661/bin/linux32/filesystem_stdio.so" \
   "$HOME/.steam/steam/steamapps/common/Portal 2/bin/linux32/filesystem_stdio.so"
```

This swaps in an older game library; keep the backup. Steam paths vary, and Steam may replace the file during verification. See [ValveSoftware/portal2#403](https://github.com/ValveSoftware/portal2/issues/403#issuecomment-2868773822) if yours differs.

## Automated Linux build

Save the script below as `bee-builder.sh` in a writable build directory. It builds the app. For packages, it can either compile the development repositories or download the latest BEE2-items release archives instead. It will also applie the Portal 2 so to fix the puzzlemaker, and will rebuild `BEE2.4/dist/` while replacing only `build/compiled-packages` and make a shortcut if enabled.

<details>
<summary>Linux build script</summary>

```bash#!/usr/bin/env bash
set -Eeuo pipefail

ROOT="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
BRANCH=dev
ITEMS_BRANCH=dev
MUSIC_BRANCH=dev
BUILD_PACKAGES=true
DOWNLOAD_PACKAGES=false
RUN_AFTER_BUILD=false
FIX_PORTAL2=true
SKIP_APP_BUILD=false
DESKTOP_ENTRY=false

APP_URL=https://github.com/BEEmod/BEE2.4.git
ITEMS_URL=https://github.com/BEEmod/BEE2-items.git
MUSIC_URL=https://github.com/BEEmod/BEE2-music.git
APP_DIR="$ROOT/BEE2.4"
ITEMS_DIR="$ROOT/dev-items"
MUSIC_DIR="$ROOT/music-dev-items"
VENV="$ROOT/.venv"
PACKAGE_OUT="$ROOT/build/compiled-packages"

usage() {
    cat <<'HELP'
Usage: ./bee-builder.sh [options]

Options:
  -b, --branch NAME        BEE2.4 application branch (default: dev)
  -i, --items-branch NAME  BEE2-items package branch (default: dev)
  -m, --music-branch NAME  BEE2-music package branch (default: dev)
  -d, --download-packages  Download packages from BEE2-items
  -u, --skip-app-build     Skip PyInstaller; use the existing built app
  -x, --no-portal2-fix     Do not check or change Portal 2's Linux library
  -k, --desktop-entry      Make a destop entry next to the script
  -n, --no-packages        Build only the BEE2.4 application and compiler
  -r, --run                Launch BEE2 after building
  -h, --help               Show this help
HELP
}

die() {
    printf 'Error: %s\n' "$*" >&2
    exit 1
}

while (($#)); do
    case "$1" in
        -b|--branch)
            (($# >= 2)) || die "$1 requires a branch name"
            BRANCH=$2
            shift 2
            ;;
        -i|--items-branch)
            (($# >= 2)) || die "$1 requires a branch name"
            ITEMS_BRANCH=$2
            shift 2
            ;;
        -m|--music-branch)
            (($# >= 2)) || die "$1 requires a branch name"
            MUSIC_BRANCH=$2
            shift 2
            ;;
        -d|--download-packages)
            DOWNLOAD_PACKAGES=true
            shift
            ;;
        -x|--no-portal2-fix)
            FIX_PORTAL2=false
            shift
            ;;
        -u|--skip-app-build)
            SKIP_APP_BUILD=true
            shift
            ;;
        -k|--desktop-entry)
            DESKTOP_ENTRY=true
            shift
            ;;
        -n|--no-packages)
            BUILD_PACKAGES=false
            shift
            ;;
        -r|--run)
            RUN_AFTER_BUILD=true
            shift
            ;;
        -h|--help)
            usage
            exit 0
            ;;
        *)
            usage >&2
            die "Unknown option: $1"
            ;;
    esac
done

if [[ "$BUILD_PACKAGES" == false && "$DOWNLOAD_PACKAGES" == true ]]; then
    die "--no-packages cannot be combined with --download-packages"
fi

# Download the *_packages.zip and *_music.zip archives from the latest
# BEE2-items release and extract their .bee_pack files into the app folder.
download_packages() {
    local download_dir="$ROOT/build/downloaded-packages" json name url
    local -a asset_urls=()

    command -v curl >/dev/null 2>&1 || die "Install 'curl' to download packages"
    command -v unzip >/dev/null 2>&1 || die "Install 'unzip' to extract packages"

    json=$(curl -fsSL \
        https://api.github.com/repos/BEEmod/BEE2-items/releases/latest) \
        || die "Could not query the latest BEE2-items release"

    mapfile -t asset_urls < <(
        printf '%s' "$json" | "$PYTHON" -c '
import json, sys
for asset in json.load(sys.stdin).get("assets", []):
    name = asset["name"]
    if name.endswith("_packages.zip") or name.endswith("_music.zip"):
        print(asset["browser_download_url"])
'
    )
    ((${#asset_urls[@]} > 0)) \
        || die "The latest BEE2-items release has no package archives"

    mkdir -p "$download_dir" "$APP_OUT/packages"
    for url in "${asset_urls[@]}"; do
        name=${url##*/}
        if [[ ! -f "$download_dir/$name" ]]; then
            printf 'Downloading %s...\n' "$name"
            curl -fL --retry 3 -o "$download_dir/$name" "$url" \
                || die "Could not download $name"
        fi
        unzip -n -j "$download_dir/$name" '*.bee_pack' -d "$APP_OUT/packages" \
            || die "Could not extract $name"
    done
}

# Apply the documented Puzzle Maker workaround by default. The depot must
# already have been downloaded through Steam's console.
fix_portal2() {
    local game_so="${PORTAL2_DIR:-$HOME/.steam/steam/steamapps/common/Portal 2}/bin/linux32/filesystem_stdio.so"
    local depot_so='' steam_root candidate game_hash depot_hash

    if [[ ! -f "$game_so" ]]; then
        printf 'Skipping Portal 2 workaround: game library not found at %s\n' "$game_so"
        return 0
    fi

    for steam_root in "$HOME/.steam/steam" "$HOME/.local/share/Steam"; do
        for candidate in \
            "$steam_root/steamapps/content/app_620/depot_661/bin/linux32/filesystem_stdio.so" \
            "$steam_root/ubuntu12_32/steamapps/content/app_620/depot_661/bin/linux32/filesystem_stdio.so" \
            "$steam_root/steamrt64/steamapps/content/app_620/depot_661/bin/linux32/filesystem_stdio.so"
        do
            if [[ -f "$candidate" ]]; then
                depot_so=$candidate
                break 2
            fi
        done
    done
    if [[ -z "$depot_so" ]]; then
        printf 'Skipping Portal 2 workaround: depot 661 copy not found.\n'
        printf 'Download it with: steam -console, then download_depot 620 661 2854055004190207766\n'
        return 0
    fi

    command -v sha256sum >/dev/null 2>&1 || die "Install 'sha256sum' to compare Portal 2 libraries"
    game_hash=$(sha256sum "$game_so" | cut -d ' ' -f 1)
    depot_hash=$(sha256sum "$depot_so" | cut -d ' ' -f 1)
    if [[ "$game_hash" == "$depot_hash" ]]; then
        printf 'Portal 2 already has the depot 661 filesystem_stdio.so; no change needed.\n'
        return 0
    fi

    if [[ ! -e "$game_so.bak" ]]; then
        cp -p -- "$game_so" "$game_so.bak" \
            || die "Could not back up Portal 2 library to '$game_so.bak'"
        printf 'Backed up current Portal 2 library to %s\n' "$game_so.bak"
    else
        printf 'Keeping existing Portal 2 backup: %s\n' "$game_so.bak"
    fi
    cp -- "$depot_so" "$game_so" \
        || die "Could not replace Portal 2 library at '$game_so'"
    printf 'Replaced Portal 2 filesystem_stdio.so with the depot 661 copy.\n'
}

create_desktop_entry() {
    local applications_dir="$ROOT"
    local desktop_file="$applications_dir/bee2-$BRANCH.desktop"
    local icon_file="$APP_DIR/dev/BEEmod Icon/BEE2.png"

    [[ -f "$icon_file" ]] || die "BEE2 icon not found at '$icon_file'"
    command -v desktop-file-validate >/dev/null 2>&1 || true

    mkdir -p "$applications_dir"
    cat > "$desktop_file" <<EOF
[Desktop Entry]
Type=Application
Name=BEE2.4 ($BRANCH)
Comment=The Portal 2 extended-puzzle-maker BEE2
Exec="$APP_OUT/BEE2"
Path=$APP_OUT
Icon=$icon_file
Terminal=false
Categories=Game;Utility;
EOF
    chmod 744 "$desktop_file"

    if command -v desktop-file-validate >/dev/null 2>&1; then
        desktop-file-validate "$desktop_file" > /dev/null \
            || die "Desktop entry validation failed: '$desktop_file'"
    fi
    printf 'Created desktop entry: %s\n' "$desktop_file"
}

for command in git python3; do
    command -v "$command" >/dev/null 2>&1 || die "Install '$command' first"
done

python3 -c 'import sys; sys.exit(0 if sys.version_info >= (3, 12) else 1)' \
    || die "Python 3.12 or later is required"

# Dirty checkouts on the requested branch are left untouched and built as-is.
sync_repo() {
    local directory=$1 url=$2 branch=$3 current dirty

    if [[ ! -e "$directory" ]]; then
        git clone --branch "$branch" --recurse-submodules "$url" "$directory" \
            || die "Could not clone $url"
        REPO_WAS_DIRTY=false
        return 0
    fi

    git -C "$directory" rev-parse --is-inside-work-tree >/dev/null 2>&1 \
        || die "'$directory' exists but is not a Git checkout; move it or choose another build directory"

    current=$(git -C "$directory" branch --show-current)
    dirty=$(git -C "$directory" status --porcelain --untracked-files=all)
    if [[ -n "$dirty" ]]; then
        [[ "$current" == "$branch" ]] \
            || die "'$directory' has local changes on '$current'; refusing to switch it to '$branch'"
        printf 'Keeping local changes in %s; building this checkout without updating it.\n' "$directory"
        REPO_WAS_DIRTY=true
        return 0
    fi

    git -C "$directory" fetch origin \
        "+refs/heads/$branch:refs/remotes/origin/$branch" \
        || die "Could not fetch origin/$branch in '$directory'"
    if git -C "$directory" show-ref --quiet --verify "refs/heads/$branch"; then
        git -C "$directory" switch "$branch" \
            || die "Could not switch '$directory' to '$branch'"
    else
        git -C "$directory" switch --track -c "$branch" "origin/$branch" \
            || die "Could not create branch '$branch' in '$directory'"
    fi
    git -C "$directory" merge --ff-only "origin/$branch" \
        || die "Could not fast-forward '$directory' to origin/$branch"
    REPO_WAS_DIRTY=false
    return 0
}

sync_repo "$APP_DIR" "$APP_URL" "$BRANCH"
if [[ "$REPO_WAS_DIRTY" == false ]]; then
    git -C "$APP_DIR" submodule update --init --recursive
elif [[ ! -d "$APP_DIR/hammeraddons/src" ]]; then
    die "HammerAddons is missing from the dirty checkout; initialize its submodule manually"
fi

if [[ "$BUILD_PACKAGES" == true && "$DOWNLOAD_PACKAGES" == false ]]; then
    sync_repo "$ITEMS_DIR" "$ITEMS_URL" "$ITEMS_BRANCH"
    sync_repo "$MUSIC_DIR" "$MUSIC_URL" "$MUSIC_BRANCH"
fi

if [[ ! -x "$VENV/bin/python" ]]; then
    python3 -m venv "$VENV"
fi
PYTHON="$VENV/bin/python"
"$PYTHON" -c 'import sys; sys.exit(0 if sys.version_info >= (3, 12) else 1)' \
    || die "The existing .venv uses Python older than 3.12; recreate it manually"

APP_OUT="$APP_DIR/dist/64bit/BEE2"

if [[ "$SKIP_APP_BUILD" == false ]]; then
    "$PYTHON" -m pip install --upgrade pip
    "$PYTHON" -m pip install -r "$APP_DIR/requirements.txt"
    "$PYTHON" -m pip install --upgrade 'pyglet>=2.1.19'

    (
        cd "$APP_DIR/src"
        "$PYTHON" -m PyInstaller --distpath ../dist/64bit/ -y compiler.spec
        "$PYTHON" -m PyInstaller --distpath ../dist/64bit/ -y BEE2.spec
    )
elif [[ ! -x "$APP_OUT/BEE2" ]]; then
    die "--skip-app-build was requested, but '$APP_OUT/BEE2' does not exist"
fi

[[ -x "$APP_OUT/BEE2" ]] || die "The BEE2 executable was not created at '$APP_OUT/BEE2'"

if [[ "$BUILD_PACKAGES" == true && "$DOWNLOAD_PACKAGES" == true ]]; then
    download_packages
elif [[ "$BUILD_PACKAGES" == true ]]; then
    "$PYTHON" -m pip install -r "$ITEMS_DIR/requirements.txt"
    "$PYTHON" "$ITEMS_DIR/compile_packages.py" \
        --confirm --overwrite --zip "" --output "$PACKAGE_OUT" \
        "$ITEMS_DIR/packages" "$MUSIC_DIR/packages"

    shopt -s nullglob
    package_files=("$PACKAGE_OUT"/*.bee_pack)
    ((${#package_files[@]} > 0)) || die "No .bee_pack files were created"
    mkdir -p "$APP_OUT/packages"
    ln -sfn -- "${package_files[@]}" "$APP_OUT/packages/"
else
    shopt -s nullglob
    package_files=("$PACKAGE_OUT"/*.bee_pack)
    ((${#package_files[@]} > 0)) || die "No .bee_pack files exist"
    mkdir -p "$APP_OUT/packages"
    ln -sfn -- "${package_files[@]}" "$APP_OUT/packages/"
fi

if [[ "$FIX_PORTAL2" == true ]]; then
    fix_portal2
fi

if [[ $DESKTOP_ENTRY == true ]]; then
    create_desktop_entry
fi

printf '\nBuild complete: %s\n' "$APP_OUT"
if [[ "$RUN_AFTER_BUILD" == true ]]; then
    (cd "$APP_OUT" && ./BEE2)
else
    printf 'Run with: cd "%s" && ./BEE2\n' "$APP_OUT"
fi
```

</details>

```bash
chmod +x bee-builder.sh
./bee-builder.sh                     # Build dev app and compile dev packages
./bee-builder.sh -d                  # Build the app, download release packages
./bee-builder.sh -b master           # Use the master BEE2.4 branch
./bee-builder.sh -i dev -m master    # Choose package branches separately
./bee-builder.sh -x                  # Skip the Portal 2 workaround check
./bee-builder.sh -k                  # Make a desktop entry next to the script
./bee-builder.sh -n                  # Skip packages
./bee-builder.sh -u                  # Skip app compile, use the existing built app
./bee-builder.sh -r                  # Run after building
./bee-builder.sh -h                  # Show options
```
