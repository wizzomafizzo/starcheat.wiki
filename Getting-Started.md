# Getting Started
New to starcheat or just want to brush up on what it can do? This guide is intended to be a _thorough_ walkthrough of everything. It will not hold your hand and go through stuff like editing items but will explain what all the buttons and menus do.

First and foremost, **don't forget to back up your save files** if you're doing crazy stuff with starcheat. While starcheat does a pretty good job of avoiding save file corruption during normal use, it's primarily targeted at advanced users and makes it very easy to screw things up.

## First Startup
When starcheat first runs it will do some basic first setup and try to detect where Starbound is installed. If everything goes as planned, you should see:
* A yes/no dialog confirming that the detected Starbound folder is correct.
    * If you don't think it is, clicking no will open up a dialog to pick the folder manually.
* A progress bar showing the current status of Starbound assets being indexed.
    * Why does starcheat need to do this? Starbound has 10s of thousands of assets now which takes forever to search through. This process flicks through every assets, picks out the most common information and stores it in an internal database. This means that viewing and searching Starbound assets is _much faster_. The index needs to be updated periodically to match up with Starbound and mods, but starcheat should do a pretty good job of detecting when this is required.
* A dialog confirming how many assets were indexed.
* A dialog listing all players available to edit.

This step is relatively complicated and one of the parts of starcheat most prone to error. If you get any crashes or error dialogs but you're certain everything is correct, please post a new bug report to the [issues](https://github.com/wizzomafizzo/starcheat/issues) section.

## Open Players
This dialog displays every time starcheat starts up or if you want to switch to a different player. It is pretty basic and just consists of:
* Listing of all editable players.
    * Icons on the left of each entry is a live preview of your characters.
    * The center text is your player's name.
    * The number in square brackets is your current total play time.
    * Invalid players will be silently skipped.
* Trash player button.
    * This will not delete your player, it will move all relevant files from the Starbound folder to starcheat's own config folder. It will display a dialog to confirm you actually want to trash the player, this dialog will say exactly where it will get moved to.
* Refresh players button.
    * This will recheck the player folder and update the editable player list. This button exists because starcheat keeps a copy of all players in memory each time it starts up, which may not reflect what is currently on disk. It does this because players can take a long time to load up initially when you have a lot, this feature improves the speed of switching open players significantly.

Click the Open button to open the player (duh) and the cancel button to close the dialog. Cancelling the dialog on first load will close starcheat completely. Cancelling while in starcheat will not do anything else.

## Main Window
This is the meat of starcheat, where you will access everything else.

First we'll run through the menu items at the top:
* File
    * **Open**: launches the open player dialog as mentioned in the previous section.
    * **Reload**: rereads the player file from disk. This is good if you're actively editing and checking a player in Starbound.
    * **Save**: save all current changes to disk.
    * **Export...**: exports a copy of the player file to the specified file. Basically makes a copy of the save.
    * **Export JSON...**: exports a copy of the player file as a JSON text file. This is the same format that Starbound items/mods are in and lets you edit places even starcheat doesn't support.
    * **Import JSON...**: imports files from the above command. This overwrites keys in the save file, it is possible to make a JSON file that only specifies some keys to overwrite, the rest will be untouched.
    * **Quit**: quit starcheat, prompts if there are unsaved changes.
* Tools
    * Item Browser
    * Image Browser
    * Mods
    * Options