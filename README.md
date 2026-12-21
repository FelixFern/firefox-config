# Firefox configuration

A compact Firefox layout for macOS. The left sidebar holds vertical tabs,
Back, Forward, Reload, and Downloads above the address field, and a Bookmarks folder
shortcut at the bottom.
Click the folder to open or close Firefox’s native Bookmarks panel. Drag the
edge between the expanded sidebar and the page to adjust its width.

Use **⌘⇧←** to go back and **⌘⇧→** to go forward in the current tab.
Move the pointer to the top edge to reveal the toolbar. Press **⌘T** to open
a New Tab and focus the address field, or **⌘E** to focus the current address.
Use **⌘⇧A** to find an open tab and **⌘⇧E** to toggle the sidebar. The sidebar
fades between layouts and respects macOS Reduce Motion. The address field expands into a centered input while editing. New Tab and
the sidebar use a dark, translucent macOS background. Enable Reduce Transparency
in macOS for solid backgrounds. Websites control their own page backgrounds.

## Install

1. Open `about:support` in Firefox and locate **Profile Folder**. Open it in Finder.
2. Quit Firefox and back up any existing files with the following names.
3. Copy `user.js` and `customKeys.json` to the profile folder. Copy
   `chrome/userChrome.css` and `chrome/userContent.css` into the profile’s
   `chrome` folder. If you already use these files, merge the changes you
   want to keep.
4. Relaunch Firefox. Click the folder icon at the bottom of the sidebar
   to open Bookmarks.

This was tested on Firefox 162 for macOS. Firefox updates may change the
internal UI selectors the styles use. The repository contains configuration
only. Your bookmarks, history, and session data stay in your profile.

## Revert

Quit Firefox, restore the files you backed up, and relaunch. Firefox
persists preferences read from `user.js`. To reset those preferences as well,
restore their earlier values or reset them in `about:config`.
