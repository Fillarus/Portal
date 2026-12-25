# Release notes

## 25 December 2026: Portal Pro 1.7

[Download Portal Pro 1.7](https://github.com/Fillarus/portal/raw/main/download/Portal-Pro-Setup.exe). The five single apps have not changed.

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
- If another app already uses Win+Shift+P, bring portals back from the tray icon.

**Updating:** run the new installer over the old version. It closes the running app, and your portals are kept.

**Testing:** this update was tested in an emulated Windows environment (Wine), not yet on real PCs.

**SHA-256**
```
4a15ebb91be33f6284f74906ec6061429376c554000c46d7b9d1992e8c44aa1f  Portal-Pro-Setup.exe
```

## 24 December 2026: first release

Not sure which one to get? Download **Portal-Pro-Setup.exe**. It includes all five kinds of portal.

| Installer | Version |
|---|---|
| Portal-Pro-Setup.exe | 1.6 |
| Portal-Setup.exe | 1.9 |
| Portal-Images-Setup.exe | 1.5 |
| Portal-Video-Setup.exe | 1.4 |
| Portal-Doc-Setup.exe | 1.3 |
| Portal-Music-Setup.exe | 1.6 |

**In this release**
- Switch the interface between English and Vietnamese.
- Dropping files into a portal, or from a portal onto the desktop or a folder, moves them. Dropping them into another app leaves the original in place.
- A single drag image follows the pointer, in the colour of each portal.
- Choose how each frame is layered, and select files with the arrow keys.

**Installing:** the apps are not code-signed yet, so Windows may show a warning. Click **More info**, then **Run anyway**.

**Testing:** This release was tested in an emulated Windows environment (Wine), not yet on a wide range of real PCs. Try it with unimportant files first, since dragging moves files.

**SHA-256** checksums to verify your download:
```
ce42fe5b050c45f10982fc878818846c30b5d7dc4a4aaf4f88fbd9b2054928b0  Portal-Pro-Setup.exe (1.6, replaced by 1.7)
66180a874e303732bf1c7f90f98935db015247800e4b7571b6381c98a373a529  Portal-Setup.exe
1ac35ed57de24714210d2fb42504be3aa326d2dc3c67e20702ef12354e3254af  Portal-Images-Setup.exe
6ffa30afabe0be986dd44dee2d86156d3316cbb1f1cb5fbb69e4cd7743c35735  Portal-Video-Setup.exe
1c4941782af716ea10a3d65953f88d692abf4009c480b95a706b75af3d4e2f3a  Portal-Doc-Setup.exe
1987501e3fcca4a265998dae36f8864d723535fd6aa33423b1a07ae08f5530b7  Portal-Music-Setup.exe
```
