<div align="center">

<img src="assets/logo.png" width="120" alt="SOHAM_AE CarPlay">

# SOHAM_AE CarPlay

**A live CarPlay-style screen for the Coaches DLC buses of Euro Truck Simulator 2.**<br>
Your coach's map and right mirror, your music, YouTube, Netflix and Prime Video, on a monitor right on the dashboard.

<a href="https://github.com/SOHAM222YT/soham_ae-carplay-releases/releases/latest"><img src="https://img.shields.io/badge/download-for%20windows-2ea44f?style=for-the-badge" alt="Download for Windows"></a>
<a href="https://discord.gg/fSrxHrPA2n"><img src="https://img.shields.io/badge/join%20us%20on-discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join us on Discord"></a>
<a href="https://ko-fi.com/techwalatalks"><img src="https://img.shields.io/badge/support%20on-ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Support on Ko-fi"></a><br>
<img src="https://img.shields.io/badge/windows-10%20%7C%2011-555?style=for-the-badge" alt="Windows 10 and 11">
<img src="https://img.shields.io/badge/ETS2-1.62-555?style=for-the-badge" alt="ETS2 1.62">
<img src="https://img.shields.io/badge/licence-free%20to%20use-555?style=for-the-badge" alt="Free to use">

[Features](#features) · [How it works](#how-it-works) · [Install](#install) · [Using it](#using-it) · [Privacy](#privacy) · [Help](#help-and-support)

<br>

<img src="assets/screens/banner.jpg" width="820" alt="Mirror Monitor with CarPlay Live in a coach">

</div>

SOHAM_AE CarPlay turns the **Mirror Monitor for Coaches DLC** mod into a real, living screen. The monitor sits on your coach's dashboard and shows a phone-style car screen made by this app: a clock and your speed in the sidebar, your coach's own navigation and right mirror on the dashboard, a home screen of apps, music and settings. You use it with your mouse while holding a key, just like reaching over to a real touch screen.

## Features

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/screens/01_live_dashboard.jpg" alt="Live dashboard">

### Your coach's live map, CarPlay style

The coach's built-in navigation and the right-side mirror side by side, so you can check the door side without turning your head. When you reverse, the map turns into the rear camera by itself, exactly like the coach's own screen.
</td>
<td width="50%" valign="top">
<img src="assets/screens/02_music.jpg" alt="Music">

### Music and videos on the truck screen

Play your own songs, control whatever is playing on your PC, or open **Spotify, Apple Music, YouTube, Netflix and Prime Video** right on the dashboard. Videos play on the screen too, at about 30 frames a second.
</td>
</tr>
<tr>
<td valign="top">
<img src="assets/screens/03_touch_in_cab.jpg" alt="Touch in the cab">

### Touch it from the driver's seat

Hold **Left Alt** and use your mouse: tap, drag to scroll, swipe through lists. Tap a search box and type with your own keyboard. **Enter** searches, **Esc** takes you back to driving.
</td>
<td valign="top">
<img src="assets/screens/04_wide.jpg" alt="Wide screen">

### Hide the mirror, go wide

One tap on the sidebar hides the mirror and every screen stretches across the whole monitor: the map, music, home and settings.
</td>
</tr>
<tr>
<td valign="top">
<img src="assets/screens/05_themes.jpg" alt="Light and dark">

### Light and dark

Auto mode turns the screen dark at night or when you switch your headlights on, like a real car's light sensor. Or pick light or dark yourself.
</td>
<td valign="top">
<img src="assets/screens/06_boot.jpg" alt="Boot animation">

### Boots up with the ignition

Switch the electrics on and the screen starts with its own boot animation and sound.
</td>
</tr>
</table>

**Works in Convoy.** The app only runs on your own PC. Other drivers in your convoy don't need anything installed.

**Keeps itself up to date.** When a new version is out, the app shows a green **Update** button. One press and it's done.

## How it works

<p align="center"><img src="assets/how_it_works.png" width="900" alt="How it works: the game, the plugin, SohamCarPlay.exe and the monitor"></p>

Think of it as two halves working together. **SohamCarPlay.exe** is the brain: it runs on your PC, builds the whole CarPlay screen and hosts the music and video players in a browser of its own. **The plugin** is the hands inside the game: it tells the app what your coach is doing, paints each new picture onto the Mirror Monitor, and passes your mouse taps back. Only the parts of the screen that change get sent, so it stays light on your PC. The navigation, reverse camera and mirror are never redrawn by us: they come straight from the coach itself.

## Coaches

The Mirror Monitor fits all three coaches of the **Coaches DLC**, placed for each one from its own cabin so it never covers the built-in screens or the AC vents:

* **MAN Lion's Coach**
* **Scania Touring**
* **Volvo 9700**

The mod comes in seven versions, all in the Upgrade shop under **Interior > Accessories > Dashboard Sets**:

| Version | What it is | Needs the app? |
|---|---|---|
| **Mirror Monitor - CarPlay Live** | The full live screen: touch, music, videos, boot animation | Yes (without it, it looks like CarPlay Style) |
| CarPlay Style | CarPlay look with clock, app icons and speed | No |
| CarPlay Style Large | A bigger CarPlay Style screen on a stand | No |
| CarPlay Style Cover | CarPlay Style over the coach's centre screen | No |
| Mirror Monitor | A tablet on a stand | No |
| Mirror Monitor Large | A bigger tablet on a stand | No |
| Mirror Monitor Cover | Fitted flat over the centre screen | No |

## Install

1. **Subscribe** to [Mirror Monitor for Coaches DLC](https://steamcommunity.com/sharedfiles/filedetails/?id=3849468505) on the Steam Workshop.
2. **Download** `SohamCarPlay.exe` from the [latest release](https://github.com/SOHAM222YT/soham_ae-carplay-releases/releases/latest).
3. Close the game, run `SohamCarPlay.exe` and press **Install**. It finds ETS2 through Steam, sees your Workshop subscription and only adds the small game plugin.
4. Press **Start ETS2**. When the game asks about **Advanced SDK features**, press OK.
5. In the Mod Manager, turn on **Mirror Monitor for Coaches DLC**.
6. In your coach, go to the Upgrade shop and fit **Mirror Monitor - CarPlay Live**.

Keep `SohamCarPlay.exe` running while you drive. Closing its window puts it in the system tray, where it keeps working and uses almost no CPU.

**Windows says "Windows protected your PC"?** The app isn't code-signed yet. Click **More info** and then **Run anyway**.

**Requirements:** Windows 10 or 11 (64-bit), Euro Truck Simulator 2 version 1.62 with the DirectX 11 renderer (the default), the Coaches DLC, and Microsoft Edge WebView2 (part of Windows 11; on Windows 10 the app tells you if it's missing).

## Using it

* **Touch:** hold **Left Alt** and move the mouse. A cursor appears on the screen and the camera stops. Click to tap, use the wheel or drag to scroll. Let go of Alt to look around again. The key can be changed in Settings.
* **Sidebar:** Maps opens the dashboard, then Music, Phone and the grid for Home. The small button above the grid hides or shows the mirror.
* **Your own songs:** put them in `Documents\Euro Truck Simulator 2\music` or your Windows Music folder, and they show up in **Library**.
* **This PC:** shows and controls what's playing on your computer, with the PC volume slider at the top.
* **Spotify, Apple Music, YouTube, Netflix, Prime Video:** sign in once from the app window (**Music on the truck screen > Sign in**), then pick the app's icon on the Music screen. YouTube's full screen button fills the whole monitor.
* **Typing:** tap a search box and a blue bar appears. Your keyboard now types into the player and the truck ignores it. **Enter** searches, **Esc** goes back to driving.
* **Settings:** touch key, km/h or mph, 12 or 24 hour clock, theme, boot sound and brightness.

Music, videos and the boot sound play through your PC speakers. When you switch the ignition off, the music pauses with it.

## Privacy

SOHAM_AE CarPlay has no servers, no accounts of its own and no analytics. It doesn't collect or send anything about you.

* You sign in to Spotify, Apple Music, YouTube, Netflix and Prime Video on their own pages, inside the app's own browser profile on your PC, just like in a normal browser. The app keeps no account data of its own, and **Sign out** removes it.
* The app talks only to the services you open, and to GitHub to look for updates.
* While you type a search, the app reads your keyboard only to type into the player. Nothing is saved.

## Help and support

Questions, bugs and ideas: come and talk on our Discord.

<a href="https://discord.gg/fSrxHrPA2n"><img src="https://img.shields.io/badge/join%20us%20on-discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join us on Discord"></a>

When something goes wrong, a screenshot plus `Documents\soham_carplay.log` helps a lot.

SOHAM_AE CarPlay and all my mods are free. If they make your drives better, you can buy me a coffee:

<a href="https://ko-fi.com/techwalatalks"><img src="assets/kofi_button.png" width="200" alt="Support me on Ko-fi"></a>

## Credits

Made by **SOHAM_AE MODS**, with special thanks to **Harsh** and **S20 Sarr**.
Built from scratch: our own 3D models, artwork and code.

This repository only holds the downloads. Please don't re-upload the files anywhere else: share this page instead.

<sub>SOHAM_AE CarPlay is an independent project, not affiliated with or endorsed by Apple, SCS Software, Spotify, Google, Netflix, Amazon or the coach makers. CarPlay, Apple Music, Spotify, YouTube, Netflix, Prime Video and the coach makers' names are trademarks of their owners, used only to name what the app works with. The CarPlay-style screen and icons are original artwork. The screenshots use made-up songs.</sub>
