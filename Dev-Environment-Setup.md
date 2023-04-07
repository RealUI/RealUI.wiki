## Make a Fork
Make sure you have a [GitHub account](https://github.com/signup/free), then [fork](https://github.com/RealUI/RealUI/fork) this repository. If you want to contribute to the skin that RealUI applies, you should also fork [Aurora](https://github.com/Gethe/Aurora/fork)


## Clone to Your Computer
Be sure you have [git](https://git-scm.com/downloads) installed or a git gui client like [Fork](https://git-fork.com/) and set up your [Git identity](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) so your commits are attributed to your name and email address properly.

Once that's done, it's recommended to create a project folder outside of your actual WoW installation. In this separate folder, clone [RealUI](https://github.com/RealUI/RealUI) as well as [Aurora](https://github.com/Gethe/Aurora) and [oUF](https://github.com/Gethe/oUF). 

``` bash
git clone https://github.com/RealUI/RealUI.git
git clone https://github.com/Gethe/Aurora.git
git clone https://github.com/Gethe/oUF.git
```
**Note**: For RealUI and Aurora, you'll need to change these to match the url of your own fork if you made one.

Once done, you'll need to switch oUF's branch to RealUI:
``` bash
cd oUF
git checkout RealUI
```

## Create Symlinks
In order to load your working copy of RealUI in WoW, you will need to have the UI "installed" just like if you install any addon in WoW. This can be accomplished by creating directory symbolic links from your project folder to the AddOns folder. 

For Windows users, there is a [Powershell script](https://gist.github.com/Gethe/aa3325ed88b2a92d23ec276c7383e034) that can do this for you. This script assumes you have all three linked repos cloned in the same folder.


## Download Libraries
Most of the libraries RealUI uses are not included in the repo. Instead, they are downloaded as part of the packaging process to ensure that only the most recent versions are used. These libraries will need to be installed separately to ensure RealUI works properly.

They can be downloaded from Curse, and can be installed as you would any other addon rather than be placed in the project folder.

  * [Ace3](https://www.curseforge.com/wow/addons/ace3)
  * [AceGUI-3.0-SharedMediaWidets](https://www.curseforge.com/wow/addons/ace-gui-3-0-shared-media-widgets)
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


## Install Editor and Plugins
There are of course several good editors out there, but for WoW addons [Visual Studio Code](http://code.visualstudio.com/) is most commonly used due to the tooling available for Lua as well as specifically for WoW.

 - [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) Enforce whitespace rules
 - [vscode-lua](https://marketplace.visualstudio.com/items?itemName=trixnz.vscode-lua) Lua syntax highlighting and linting
 - [lua-language-server](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) Lua IntelliSense, snippets, and annotations 
 - [vscode-wow-api](https://marketplace.visualstudio.com/items?itemName=ketho.wow-api) language server plugin for WoW API
Install an [EditorConfig](https://editorconfig.org/) plugin for your text editor to automatically follow our indenting rules.
