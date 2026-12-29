# Release notes

## 29 December 2026: Portal Pro 1.16

[Download Portal Pro 1.16](https://github.com/Fillarus/portal/raw/main/download/Portal-Pro-Setup.exe). These notes cover everything since 1.12.

**Select several files at once**
- **Ctrl** and click adds or removes one file. **Shift** and click selects a range.
- Drag the group to the desktop, a folder, another portal or another app. **Delete** and **Ctrl+Z** work on the whole group.
- Selecting this way doesn't interrupt the music or video that is playing.

**Colors for each portal**
- Right-click an empty spot in a portal and open **Portal color**. There are 13 new themes, plus the original colors of the five kinds of portal, which any portal can now use.
- Choose **Glass**, **Medium** or **Solid** at the bottom of the list. The menu stays open so you can try different themes.
- Folders, the selected file, the preview pane and the player buttons follow the theme. Existing portals keep their original color until you change it.

**New portal menu**
- A portal's right-click menu now matches its color, and the layer options are grouped in **Layer of this portal**.

**Updating:** run the new installer over the old version. It closes the running app, and your portals are kept.

**Testing:** 1.16 is installed and running on one real Windows PC. Its features were mostly checked in an emulated Windows environment (Wine). Try moving or deleting several files at once with unimportant files first.

**SHA-256**
```
39f67aaabf2d7006f58d16e389acf913e0b839fbdf63815799288612bc9a45b8  Portal-Pro-Setup.exe
```

## 26 December 2026: Portal Pro 1.12

- Photos in Portal Doc no longer sit on a solid beige background. The pane shows through around them, as in Portal Images, and around PDF pages too.
- Drag the empty area around a photo to move the pane, or drag the photo itself to drag the file.

## 26 December 2026: Portal Pro 1.11

These notes cover everything since 1.7.

**The shortcut to bring portals back is now Win+Shift+O**, instead of Win+Shift+P. Then press 1 to 5 within 2 seconds, with or without Win and Shift still held.

**Portal Doc**
- PDFs now open directly inside the pane, with no PDF app needed. Scroll through the pages, or hold **Ctrl** and scroll to zoom from 50% to 300%.
- Fixed the flickering when opening a PDF, and the lag when moving the pane.
- Photos now open in Portal Doc too, so you can browse a folder of mixed documents and pictures.
- PDFs are view only: you can't select text, click links or fill in forms. Password-protected PDFs can't be previewed.

**Delete, rename and undo on a portal**
- **Delete** sends the file to the Recycle Bin. **Shift+Delete** removes it for good, and Windows asks first.
- **F2** renames a file in place. If the name is already taken, the app tells you and never overwrites the other file.
- **Ctrl+Z** on a portal undoes a recent delete to the Recycle Bin or a rename, up to 50 steps, until you quit the app or move files into a portal by dragging.

**Browsing and playback**
- Click a photo, video or music pane, then scroll the mouse wheel to go to the next or previous file. In Portal Doc the wheel still scrolls the page.
- The wheel no longer changes the volume. Portal Video has a volume slider next to the speaker button instead.

**Startup**
- Each portal reopens in the subfolder you last had open. If the drive is not connected yet, the portal waits for it.
- Portals set to hide start hidden each time the app opens.

**Updating:** run the new installer over the old version. It closes the running app, and your portals are kept.

**Testing:** this update has been used on one real Windows PC so far, and most features were also checked in an emulated Windows environment (Wine). Try deleting and moving with unimportant files first.

## 25 December 2026: Portal Pro 1.7

**New: hide portals and bring them back with a shortcut**
- Right-click a portal's title and open **Hide this portal**. Choose **Hide the portal, keep its preview pane** or **Hide both the portal and its preview pane**. A plain Portal has no preview pane, so it only offers **Hide the portal**.
- To bring it back, press **Win+Shift+P**, release, then press a number within 2 seconds. Do the same to hide it again.

| Number | Brings back |
|---|---|
| 1 | Portal |
| 2 | Portal Doc |
| 3 | Portal Music |
| 4 | Portal Images |
| 5 | Portal Video |

**Good to know**
- The shortcut only affects portals you have set to hide. Others of the same kind stay as they are.
- Music keeps playing while Portal Music is hidden. A video pauses when its preview pane is hidden.
- A portal kept at the bottom comes back underneath your open windows. Choose **Float like a window** if you want it in front.
- From 1.8 the shortcut is Win+Shift+O.
- If another app already uses Win+Shift+P, bring portals back from the tray icon.

**Updating:** run the new installer over the old version. It closes the running app, and your portals are kept.

**Testing:** this update was tested in an emulated Windows environment (Wine), not yet on real PCs.

## 24 December 2026: Portal Pro 1.6, first release

- Switch the interface between English and Vietnamese.
- Dropping files into a portal, or from a portal onto the desktop or a folder, moves them. Dropping them into another app leaves the original in place.
- A single drag image follows the pointer, in the colour of each portal.
- Choose how each frame is layered, and select files with the arrow keys.
