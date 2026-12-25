This page sets up a working copy of RealUI that you can edit and run in the game. RealUI supports retail WoW and WoW Forever from the same code. The steps are written for Windows, with notes for macOS.

## Make a Fork
Make sure you have a [GitHub account](https://github.com/signup), then [fork RealUI](https://github.com/RealUI/RealUI/fork). Untick **Copy the `main` branch only**, because you will need the `develop` branch.

The skin that RealUI applies is a separate project, [Aurora](https://github.com/RealUI/Aurora). If you want to change it, [fork Aurora](https://github.com/RealUI/Aurora/fork) the same way.


## Clone to Your Computer
Install [git](https://git-scm.com/downloads), or a git GUI like [Fork](https://git-fork.com/), and set up your [Git identity](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) so your commits are attributed to you.

Create a project folder outside your WoW installation. In that folder, clone RealUI, Aurora and [oUF](https://github.com/oUF-wow/oUF), the unit frame framework that RealUI uses:

``` bash
git clone -b develop https://github.com/RealUI/RealUI.git
git clone -b develop https://github.com/RealUI/Aurora.git
git clone https://github.com/oUF-wow/oUF.git
```

If you made a fork, clone your fork's URL instead, and add the original as `upstream` so you can keep it updated:

``` bash
cd RealUI
git remote add upstream https://github.com/RealUI/RealUI.git
```

You need all three folders, even if you only plan to change RealUI. Keep RealUI and Aurora on the same branch, since `develop` in one can depend on `develop` in the other.

**Which branch?** Work happens on `develop`, and `main` only receives releases. Start your topic branch from `develop`, and open your pull request against `develop`. To bring in newer changes, merge `upstream/develop` into your branch. Please don't rebase or force-push once the pull request is open.


## Link the AddOns Into WoW
WoW loads addons from its `AddOns` folder, so that folder needs links to your working copy. After that, you edit files in your project folder and see the changes in the game.

Before you start:

  * Back up the `WTF` folder of the client you will use. It holds your settings.
  * If RealUI, Aurora or oUF is already in `Interface\AddOns`, remove it there first.
  * If you use an addon manager, make it ignore RealUI, Aurora and oUF. Otherwise an update could overwrite your working copy through the links.

### Windows
Save this as `link-addons.ps1` in your project folder, next to the three clones:

``` powershell
param(
    [Parameter(Mandatory)] [string]$WowPath,
    [string]$Client = "_retail_"
)

$addons = Join-Path $WowPath "$Client\Interface\AddOns"
if (-not (Test-Path -LiteralPath $addons)) { throw "Folder not found: $addons" }

# Every folder in the RealUI repo that has a .toc of the same name is an addon.
$folders = @(Get-ChildItem -LiteralPath "$PSScriptRoot\RealUI" -Directory |
    Where-Object { Test-Path -LiteralPath "$($_.FullName)\$($_.Name).toc" } |
    ForEach-Object { $_.FullName })
$folders += "$PSScriptRoot\Aurora", "$PSScriptRoot\oUF"

foreach ($folder in $folders) {
    $name = Split-Path $folder -Leaf
    $link = Join-Path $addons $name
    if (-not (Test-Path -LiteralPath $folder)) {
        Write-Warning "$name is not cloned, skipped"
    } elseif (Test-Path -LiteralPath $link) {
        Write-Warning "$name is already in AddOns, skipped"
    } else {
        New-Item -ItemType Junction -Path $link -Target $folder | Out-Null
        Write-Host "Linked $name"
    }
}
```

Then run it from the project folder with the path to your WoW installation:

``` powershell
powershell -ExecutionPolicy Bypass -File .\link-addons.ps1 -WowPath "C:\Program Files (x86)\World of Warcraft"
```

For WoW Forever, add `-Client _forever_`. The script creates directory junctions, which do not need administrator rights but do need both folders to be on local drives. Run it again if a new addon folder is added to RealUI.

To remove a link without touching your working copy, use `rmdir` in a Command Prompt, without `/s`:

``` bat
rmdir "C:\Program Files (x86)\World of Warcraft\_retail_\Interface\AddOns\RealUI"
```

### macOS
Run this from the project folder. Change the path if WoW is installed somewhere else.

``` bash
addons="/Applications/World of Warcraft/_retail_/Interface/AddOns"
for dir in "$PWD"/RealUI/*/ "$PWD/Aurora/" "$PWD/oUF/"; do
    name=$(basename "$dir")
    if [ -f "$dir$name.toc" ] && [ ! -e "$addons/$name" ]; then
        ln -s "${dir%/}" "$addons/$name"
    fi
done
```


## Download Libraries
Most of the libraries RealUI uses are not in the repo. The packager adds them when a release is built. In a working copy they have to be installed as separate addons.

Install these like any other addon, straight into `AddOns` and not in your project folder:

  * [Ace3](https://www.curseforge.com/wow/addons/ace3)
  * [AceGUI-3.0-SharedMediaWidgets](https://www.curseforge.com/wow/addons/ace-gui-3-0-shared-media-widgets)
  * [HereBeDragons](https://www.curseforge.com/wow/addons/herebedragons)
  * [LibDualSpec-1.0](https://www.curseforge.com/wow/addons/libdualspec-1-0)
  * [LibIconFonts](https://www.curseforge.com/wow/addons/libiconfonts)
  * [LibQTip-2.0](https://www.curseforge.com/wow/addons/libqtip-2-0)
  * [LibRangeCheck-3.0](https://www.curseforge.com/wow/addons/librangecheck-3-0): take the newest **alpha** file, because the last release is from 2024
  * [LibSharedMedia-3.0](https://www.curseforge.com/wow/addons/libsharedmedia-3-0)
  * [LibTextDump-1.0](https://www.curseforge.com/wow/addons/libtextdump-1-0)
  * [LibWindow-1.1](https://www.curseforge.com/wow/addons/libwindow-1-1)

LibActionButton-1.0, LibDataBroker-1.1 and BugGrabber are already in the repo. The libraries a release ships with are listed in [`.pkgmeta`](https://github.com/RealUI/RealUI/blob/develop/.pkgmeta).


## Start the Game
On the character select screen, open the **AddOns** list:

  * Tick **Load out of date AddOns**. Several of the libraries are not marked for the newest patch, but still work.
  * Enable the RealUI addons, oUF and the libraries.
  * **Disable Aurora.** RealUI Skins loads Aurora's files from the linked folder by itself, so the folder has to be there, but the addon should be off. Enable it only when you test Aurora without RealUI.

Your working copy has two addons that are not in the release: `RealUI_Dev`, with developer tools and tests, and `RealUI_Chat`.

Some commands to know:

| Command | What it does |
| --- | --- |
| `/reload` | Reloads the UI so your changes take effect. If you added a new file, restart the game instead. |
| `/realdev` | Lists the developer commands and in-game tests. `/realdev <name>` runs one. |
| `/realui devcheck` | Reports developer settings that were left on. |


## Install Editor and Plugins
[Visual Studio Code](https://code.visualstudio.com/) is the most common choice for WoW addons, because of its tooling for Lua and for WoW.

 - [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) applies the repo's whitespace rules
 - [Lua](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) (lua-language-server) adds IntelliSense, diagnostics and annotations
 - [WoW API](https://marketplace.visualstudio.com/items?itemName=ketho.wow-api) teaches the language server the WoW API

WoW uses Lua 5.1, so set `Lua.runtime.version` to `Lua 5.1` if your editor does not pick it up.

Blizzard's own UI code is the best reference for how a frame works. [wow-ui-source](https://github.com/Gethe/wow-ui-source) has a copy for each client: branch `live` for retail and `forever` for WoW Forever.


## Check Your Code
Pull requests are checked with [luacheck](https://github.com/lunarmodules/luacheck), and have to pass. On Windows, download `luacheck.exe` from its [releases page](https://github.com/lunarmodules/luacheck/releases) and put it in a folder on your `PATH`. Then run it from the RealUI or Aurora folder:

``` bash
luacheck . -q
```

Before you open a pull request, read the [code standards](https://github.com/RealUI/RealUI/wiki/Styleguide-reference) and [how to contribute](https://github.com/RealUI/RealUI/blob/develop/CONTRIBUTING.md), and test your change in the game. Say in the pull request which client you tested on.

If you get stuck, ask on the [RealUI Discord](https://discord.gg/sasExJYxgf).
