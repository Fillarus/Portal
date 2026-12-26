# Release notes

## 26 December 2026: Portal Pro 1.12

[Download Portal Pro 1.12](https://github.com/Fillarus/portal/raw/main/download/Portal-Pro-Setup.exe). It includes everything in 1.11 below.

- Photos in Portal Doc no longer sit on a solid beige background. The pane shows through around them, as in Portal Images, and around PDF pages too.
- Drag the empty area around a photo to move the pane, or drag the photo itself to drag the file.

**Updating:** run the new installer over the old version. It closes the running app, and your portals are kept.

**SHA-256**
```
d1c9ccc44d232665a58a4cc5bb51c4d92753ab47cf6af46c85253a92b691af0e  Portal-Pro-Setup.exe
```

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
