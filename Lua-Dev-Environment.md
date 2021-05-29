# Setting up the environment

## Clone the Repository

Clone the WeakAuras repository anywhere, using your favorite Git Repository app with the URL `https://github.com/RealUI/RealUI.git`, or use this command in your favorite CLI: 
```
git clone https://github.com/RealUI/RealUI.git
```

*Note: cloning the repository anywhere in the World of Warcraft folder directly is not recommended. See [below](https://github.com/RealUI/RealUI/wiki/Lua-Dev-Environment#create-symlinks) for directions on how to load your dev environment in World of Warcraft.*

## Setup Libraries

Most of the libraries RealUI uses are not included in the repo. Instead, they are downloaded as part of the packaging process to ensure that only the most recent versions are used. These libraries will need to be installed separately to ensure RealUI works properly.

Most can be downloaded from Curse:
  * [Ace3](https://www.curseforge.com/wow/addons/ace3)
  * [AceGUI-3.0-SharedMediaWidets](https://www.curseforge.com/wow/addons/ace-gui-3-0-shared-media-widgets)
  * [Aurora](https://www.curseforge.com/wow/addons/aurora) - Use the alpha version
  * [HereBeDragons](https://www.curseforge.com/wow/addons/herebedragons)
  * [LibChatAnims](https://www.curseforge.com/wow/addons/libchatanims)
  * [LibDualSpec-1.0](https://www.curseforge.com/wow/addons/libdualspec-1-0)
  * [LibIconFonts](https://www.curseforge.com/wow/addons/libiconfonts)
  * [LibItemUpgradeInfo-1.0](https://www.curseforge.com/wow/addons/libitemupgradeinfo-1-0)
  * [LibObjectiveProgress](https://www.curseforge.com/wow/addons/libobjectiveprogress-1-0)
  * [LibQTip-1.0](https://www.curseforge.com/wow/addons/libqtip-1-0)
  * [LibRangeCheck-2.0](https://www.curseforge.com/wow/addons/librangecheck-2-0)
  * [LibSharedMedia-3.0](https://www.curseforge.com/wow/addons/libsharedmedia-3-0)
  * [LibTextDump-1.0](https://www.curseforge.com/wow/addons/libtextdump-1-0)
  * [LibWindow-1.1](https://www.curseforge.com/wow/addons/libwindow-1-1)


In addition to those libraries, you will also need to clone or download the [RealUI branch of oUF](https://github.com/Gethe/oUF/tree/RealUI).

## Create Symlinks

In order to load your working copy of RealUI in WoW, you will need to have the UI "installed" just like if you install any addon in WoW. Fortunately this is fairly simple to set up by creating directory symbolic links in Interface/Addons/ which points to each of the addons in the UI. 

For Windows users, there is a [Powershell script](https://gist.github.com/Gethe/aa3325ed88b2a92d23ec276c7383e034) that can do this for you.

## A proper Editor

There are of course several good editors out there for Lua development. [Atom](https://atom.io/) or [Visual Studio Code](http://code.visualstudio.com/) are popular options since they have tons of good plugins available for Lua/WoW dev.

### Atom
 - [Language Lua WoW](https://atom.io/packages/language-lua-wow)
 - [Language ToC WoW](https://atom.io/packages/language-toc-wow)

### Visual Studio Code
 - [vscode-lua](https://marketplace.visualstudio.com/items?itemName=trixnz.vscode-lua)

## Installing a Linter
[Luacheck](https://github.com/luarocks/luacheck), which also serves as a static analyzer, is the Lua Linter to use and RealUI comes with a `.luacheckrc` config file that tells it what to look for and it will point out any mistakes you may make.

You can download a statically linked binary with all deps included from [here](https://github.com/mpeterv/luacheck/releases/download/0.22.1/luacheck.exe) and put it somewhere on your `PATH`.

### Getting a plugin for your editor

#### Atom
 - [Base Linter](https://atom.io/packages/linter)
 - Plugins:   
 	- [Linter Luacheck](https://atom.io/packages/linter-luacheck)

#### Visual Studio Code
 - Base Linter: Not needed.
 - Plugins:
	 - For Luacheck: Not needed, comes with vscode-lua.