## Git Commit Messages ##

Start the message with what kind of change it is, then say what changed in one line:

* `fix:` a bug fix
* `add:` something new
* `chg:` a change to something that already exists

``` text
fix: bottom tab borders follow the color mode
```

* Say what is different now, not which lines you edited.
* Need to explain why? Leave a blank line after the first line and write it below.
* Keep unrelated changes in separate commits.

In [Aurora](https://github.com/RealUI/Aurora), end the line with the game version it affects: `[mainline]`, `[forever]`, `[mists]`, `[tbc]`, `[vanilla]`, `[all]`, or `[shared]` for code that isn't tied to one. Several are separated by a slash: `[mainline/forever]`.

## Lua Styleguide ##

WoW uses Lua 5.1. Every pull request is checked with luacheck; [Dev Environment Setup](https://github.com/RealUI/RealUI/wiki/Dev-Environment-Setup) explains how to run it yourself.

### Whitespace ###

* Use four spaces when indenting code blocks
* Use spaces around operators
    * `a = 1` instead of `a=1`
* Use spaces after commas (unless separated by newlines)
* For spaces inside table braces, follow the file you are editing. Both `{a = 1}` and `{ a = 1 }` are in use.
* End a file with a new line

If your editor supports [EditorConfig](https://editorconfig.org/), it sets the indenting and line endings for you.

### Variables ###

* Use locals instead of globals whenever possible
* Write `_G.` in front of Blizzard's functions and frames: `_G.CreateFrame` instead of `CreateFrame`
* Variable names should generally use [lowerCamelCase](https://en.wikipedia.org/wiki/Camel_case), though functions should be UpperCamelCase.
* Capitalize initialisms and acronyms, unless it's the first word, which should be lower-case:
    * function: `GetUIScale` instead of `getUiScale`
    * variable: `uiScale` instead of `UiScale`
* If a variable is not expected to change (e.g. a constant), consider using `ALL_CAPS` with an underscore separating each word.

### Combat ###

* Blizzard blocks addons from moving, showing or hiding protected frames during combat. Check `_G.InCombatLockdown()` first, and wait until combat ends if it returns true.
