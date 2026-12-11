# Firefox configuration

A compact Firefox layout for macOS. The left sidebar holds vertical tabs,
the address field, Back, and a Bookmarks folder shortcut. Opening Bookmarks
docks Firefox’s live folder tree below the expanded sidebar. Click the folder
again to close the tree. Firefox manages the folder contents and open state.

Move the pointer to the top edge to reveal the toolbar. Press **⌘T** to open
a New Tab and focus the address field, or **⌘E** to focus the current address.
The sidebar fades between layouts and respects macOS Reduce Motion. New Tab opens to a plain graphite page with the address field ready to type.

## Install

1. Open `about:support` in Firefox and locate **Profile Folder**. Open it in Finder.
2. Quit Firefox and back up any existing files with the following names.
3. Copy `user.js` and `customKeys.json` to the profile folder. Copy
   `chrome/userChrome.css` and `chrome/userContent.css` into the profile’s
   `chrome` folder. If you already use these files, merge the changes you
   want to keep.
4. Relaunch Firefox. Expand the sidebar and click the folder icon to show
   the Bookmarks tree.

This was tested on Firefox 162 for macOS. Firefox updates may change the
internal UI selectors the styles use. The repository contains configuration
only. Your bookmarks, history, and session data stay in your profile.

## Revert

Quit Firefox, restore the files you backed up, and relaunch. Firefox
persists preferences read from `user.js`. To reset those preferences as well,
restore their earlier values or reset them in `about:config`.
