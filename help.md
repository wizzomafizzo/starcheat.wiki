This is stuff you can do when starcheat stops working. [Clearing local settings](#reset-all-settings) and checking you did the setup correctly is always a good first step.

**If you've tried all this stuff but starcheat is still broken, please post a bug report in the [GitHub issues](https://github.com/wizzomafizzo/starcheat/issues) for support.**

# Known issues

*  If you get a **System Error dialog** as soon as you run starcheat, you probably need [this Windows update](http://www.microsoft.com/en-au/download/details.aspx?id=14632).

# Reporting a new error

If starcheat still doesn't work at all you can try these steps:
 1.  Follow [these](#reset-all-settings) instructions and then try run starcheat again.
 2.  If that doesn't work, please post a new bug report in the [GitHub issues](https://github.com/wizzomafizzo/starcheat/issues) section. An ideal bug report contains [this information](https://github.com/wizzomafizzo/starcheat/blob/master/CONTRIBUTING.md).

# Troubleshooting

## Reset all settings

This will remove all locally stored data for starcheat and force a new setup dialog next run.

### Windows

 1.  Press the Windows key and R (Win+R) to bring up the **Run...** dialog.
 2.  Type **`%APPDATA%\starcheat`** and press Enter.
 3.  Delete **`assets.db`** and **`starcheat.ini`** from the folder that pops up.

### Linux

In a terminal:

    $ rm ~/.starcheat/assets.db
    $ rm ~/.starcheat/starcheat.ini

### Mac

In Finder:
 1.  Open the **Go** menu and click **Go to Folder** (or press Cmd+Shift+G).
 2.  Type **`~/Library/Application Support/starcheat`** and press Enter.
 3.  Delete **`assets.db`** and **`starcheat.ini`** from the folder that pops up.

## How to get logs

This will point you to where the starcheat logs are stored. If you're trying to report an error, you only need to upload the **`starcheat.log`** file. If you need a place to upload it, use a pastebin site like [gist](https://gist.github.com/).

### Windows

 1.  Press the Windows key and R (Win+R) to bring up the **Run...** dialog.
 2.  Type **`%APPDATA%\starcheat`** and press Enter.

### Linux

In a terminal:

    $ cd ~/.starcheat

### Mac

In Finder:

 1.  Open the **Go** menu and click **Go to Folder** (or press Cmd+Shift+G).
 2.  Type **`~/Library/Application Support/starcheat`** and press Enter.