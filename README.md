<p align="center"><img src="images/logo.png" width="96" alt="Portal Pro logo"></p>

<h1 align="center">Portal</h1>

<p align="center">Put your folders on the Windows desktop. View photos, videos and documents, and play music, right where they are.</p>

<p align="center">
  <a href="https://github.com/Fillarus/portal/raw/main/download/Portal-Pro-Setup.exe"><b>Download Portal Pro</b></a> ·
  <a href="#install">How to install</a> ·
  <a href="RELEASE-NOTES.md">Release notes</a>
</p>

![Five kinds of portal together on one desktop](images/portal-pro.jpg)

Draw a frame on your desktop and pick a folder. Everything in that folder shows up inside the frame, called a portal. Click a file and its content opens in a pane beside it, with no other app to launch.

Free, under 1 MB per installer, no administrator rights needed. The apps are available in English and Vietnamese.

**New in Portal Pro 1.7:** hide any portal and bring it back with **Win+Shift+P**. See the [release notes](RELEASE-NOTES.md).

## Watch the 30-second intro (voice: elevenlabs.io)

[![Play the Portal intro clip](images/clip.jpg)](portal-gioi-thieu.mp4)

The narration is in Vietnamese. The clip and the pictures on this page are illustrations of the interface.

## Pick your version

**Portal Pro has all five kinds in one app**, so it is the one most people need. If you only want one kind, install that app on its own.

| App | Use it to | Download |
|---|---|---|
| **Portal Pro** | Do everything below | [Portal-Pro-Setup.exe](https://github.com/Fillarus/portal/raw/main/download/Portal-Pro-Setup.exe) |
| Portal | Open folders, files and shortcuts | [Portal-Setup.exe](https://github.com/Fillarus/portal/raw/main/download/Portal-Setup.exe) |
| Portal Images | View photos and slideshows | [Portal-Images-Setup.exe](https://github.com/Fillarus/portal/raw/main/download/Portal-Images-Setup.exe) |
| Portal Video | Watch videos and view photos | [Portal-Video-Setup.exe](https://github.com/Fillarus/portal/raw/main/download/Portal-Video-Setup.exe) |
| Portal Doc | Read text, Word, Excel, PowerPoint and PDF files | [Portal-Doc-Setup.exe](https://github.com/Fillarus/portal/raw/main/download/Portal-Doc-Setup.exe) |
| Portal Music | Play music | [Portal-Music-Setup.exe](https://github.com/Fillarus/portal/raw/main/download/Portal-Music-Setup.exe) |

## The five kinds of portal

<table>
<tr>
<td width="50%"><img src="images/portal.jpg" alt="Portal showing a Work folder"><br><b>Portal</b><br>Shows a folder on your desktop. Double-click a subfolder to open it inside the same frame, and click the orange-red button to return to the main folder.</td>
<td width="50%"><img src="images/portal-images.jpg" alt="Portal Images showing a photo"><br><b>Portal Images</b><br>Click once to view a photo. Run a slideshow at 5 seconds to 3 minutes per photo. Drag photos straight into your photo editor.</td>
</tr>
<tr>
<td><img src="images/portal-video.jpg" alt="Portal Video playing a clip"><br><b>Portal Video</b><br>Click once to play. Loop, go to the next file, or stop at the end. Drag clips straight into your video editor.</td>
<td><img src="images/portal-doc.jpg" alt="Portal Doc showing a document"><br><b>Portal Doc</b><br>Reads text, CSV, Word, Excel and PowerPoint files without Microsoft Office. The preview refreshes when the file is saved.</td>
</tr>
<tr>
<td><img src="images/portal-music.jpg" alt="Portal Music playing a song"><br><b>Portal Music</b><br>Click a song to play it, with cover art, seeking, repeat and shuffle. When it ends, the next song in the folder starts.</td>
<td></td>
</tr>
</table>

## Install

1. Download an installer from the table above and open it. You need 64-bit Windows 10 or 11.
2. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. This can appear because the apps are not code-signed yet.
3. Right-click the Portal icon in the system tray, next to the clock, and choose **New Portal**, **New Portal Images** and so on in Portal Pro, or **Draw a new portal** in the single apps. Draw a frame on the desktop, then pick a folder.

Portal starts with Windows. You can turn that off in the tray menu.

**Language:** right-click the tray icon, open **Language (Ngôn ngữ)**, then choose **English** or **Tiếng Việt**. If the menu is in Vietnamese, the item reads **Ngôn ngữ (Language)**.

**Update:** download the new installer and run it over the old version. Your portals are kept. **Uninstall:** go to Settings > Apps, as with any other app.

## Tips

- **Layering:** right-click a frame's title to keep it at the bottom, let it float like a normal window, or keep it always on top.
- **Hide a portal (Portal Pro):** right-click its title, open **Hide this portal**, and choose whether its preview pane hides too. To bring it back, press **Win+Shift+P**, release, then press a number within 2 seconds: **1** Portal, **2** Doc, **3** Music, **4** Images, **5** Video. Do the same to hide it again.
- **Arrow keys:** click a portal, then use the arrow keys to select another file.
- **Dropping files into a portal** **moves** them into that portal's folder. It does not copy them.
- **Dragging files out of a portal** **moves** them when you drop them on the desktop or in a folder. Dropping them into an app such as Lightroom or CapCut leaves the original where it is. Hold **Ctrl** while dragging to a folder to copy instead.

## Good to know

- This release was tested in an emulated Windows environment (Wine), not yet on a wide range of real PCs. Try it with unimportant files first, since dragging moves files.
- Portal Doc shows Word, Excel and PowerPoint files with simpler formatting than the original. PDFs and older Office files (.doc, .xls, .ppt) need a preview handler already installed in Windows.
- Portal Video uses the decoders in Windows. If one is missing, for example for HEVC or AV1, the pane tells you and links to its Microsoft Store page.

## Feedback and bugs

Open an [issue](https://github.com/Fillarus/portal/issues) and include your Windows version, which app you use, and the steps that cause the problem.

---

Made by **Faro** · © 2026
