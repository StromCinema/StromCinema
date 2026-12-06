
STRØM CINEMA for Windows, Android, Tizen and LG webOS  -  version 0.2.0
=====================================

Strøm Cinema is a movie shelf with a built-in server and mpv playback. The same
program also serves your library to the Strøm Android TV app on your network.


<img width="2139" height="896" alt="Screenshot 2026-11-16 220541" src="https://github.com/user-attachments/assets/57afe829-1d8f-44ab-a155-1c9ffd4a685a" />

<img width="2182" height="932" alt="Screenshot 2026-11-16 220655" src="https://github.com/user-attachments/assets/be10591e-b895-4533-ae1d-29e86a2e420a" />

<img width="2119" height="909" alt="Screenshot 2026-11-16 220734" src="https://github.com/user-attachments/assets/5059c03c-b159-4832-9df4-eb3bbf28b59c" />
<img width="2179" height="932" alt="Screenshot 2026-11-16 220713" src="https://github.com/user-attachments/assets/a4f1f362-ccf4-4abb-9c51-ac3b94b35de5" />
<img width="2160" height="873" alt="Screenshot 2026-11-16 220755" src="https://github.com/user-attachments/assets/f720f20c-6246-4b35-928c-6966959da017" />
<img width="682" height="658" alt="Screenshot 2026-11-16 220817" src="https://github.com/user-attachments/assets/e5b2a18e-b51a-43a7-bce2-c3adc7c6b99e" />

<img width="989" height="809" alt="Screenshot 2026-11-16 220851" src="https://github.com/user-attachments/assets/9764ef07-3151-4b8a-8822-544c6fad6388" />



StrømCinema 0.2.0 – Live Audio, Windows Installer & Smoother TVs
StrømCinema 0.2.0 brings live audio conversion for Samsung and LG TVs, a proper Windows installer with everything included, faster subtitles and a smoother experience on TVs.

Your library. Your hardware. No middleman.

StrømCinema is available for:

Windows
Android TV / Google TV
Samsung Tizen TVs
LG webOS TVs (IPK package)
✨ What's new in 0.2.0
Live audio conversion (Samsung & LG)
Films with DTS, DTS-HD MA, TrueHD and other audio formats that the TV can't play now play straight away. You don't have to convert anything first.

The server leaves the video untouched (same picture quality) and converts only the audio to Dolby Digital 5.1.
Playback starts within a few seconds, from the beginning or from where you left off.
Seeking and changing audio tracks work during playback.
Audio the TV already supports (Dolby Digital, Dolby Digital Plus / Atmos, AAC) is still played directly.
Windows installer
New Strom-Setup-0.2.0.exe: one installer with everything included, so mpv and FFmpeg no longer need to be downloaded separately.
Start menu shortcut, optional desktop shortcut and an option to start Strøm with Windows so your TVs always find the server.
Adds a Windows Firewall rule so the TVs on your home network can reach the server.
Installing a newer version updates Strøm in place. Your settings and library are kept.
Subtitles
Embedded text subtitles (SRT) now appear within seconds, even for large films. Previously the first load could take minutes.
Samsung: fixed embedded subtitles not starting or showing the wrong track (e.g. "English" playing the Forced track) in films with many subtitle tracks.
Samsung: two-line subtitles keep their line break, and subtitles are limited to 70 % of the screen width.
A subtitle or audio track picked during playback is now remembered: the film card shows it and it is used again on Resume.
Samsung Tizen
Faster, smoother navigation: less work per key press and smaller covers (500 × 750) to decode.
Holding an arrow key no longer makes the shelf lag behind.
Smoother start-up intro.
LG webOS
The video player is now fully in English.
The Back button now works inside the app (no more "Do you want to exit the app?" pop-up).
Live audio conversion for DTS / TrueHD (see above).
Same performance and subtitle improvements as on Samsung.
Server
Each live stream is logged in detail, which makes bug reports easier.
Covers are now downloaded in a smaller size for TVs.
1. Windows Installation
Download Strom-Setup-0.2.0.exe.
Run it and follow the steps.
Keep "Let the TVs on my home network reach the Strøm server" ticked.
Start Strøm from the Start menu.
Note: Windows Defender or SmartScreen may show a warning because the application is currently unsigned. Select More info → Run anyway if prompted.

Upgrading from 0.1.0 (ZIP version): close the old Strøm, then run the installer. Your settings and library are kept. Afterwards you can delete the old ZIP folder.

TVs can't find the server? Make sure your home network is set to Private in Windows (Settings → Network & internet).

2. First-time Setup
When launching StrømCinema for the first time:

Add your movie and TV series folders.
Select the correct content type (Movies or TV Series).
Add your TMDB API key or token to enable posters, artwork and metadata.
Configure audio passthrough if needed (mpv is already included).
Customise your preferred settings.
Click Save when finished.
Your library is ready!

3. Android TV / Google TV Installation
You can install StrømCinema using Downloader or a compatible web browser.

Install Downloader or a compatible browser.
Enable Install unknown apps in Android TV settings.
Open the download link: Download StrømCinema APK
Download and install the APK.
Open StrømCinema and enjoy!
4. Samsung Tizen TV Installation
Download the .wgt file and follow the Tizen installation instructions to install StrømCinema on your compatible Samsung TV.

Dolby Atmos tip: to get Dolby Digital Plus / Atmos to your soundbar or receiver, set the TV to Settings → Sound → Expert Settings → Digital Output Audio Format → Dolby Digital+ (2019 models) or Auto (2020 and later), and connect the soundbar or receiver with HDMI ARC.

5. LG webOS TV Installation
Download the .ipk package and follow the LG webOS installation instructions for your compatible TV.

The LG webOS version is still in a testing stage. Live audio conversion for DTS / TrueHD is included but has not yet been confirmed on a real LG TV. Feedback from LG owners is very welcome!

Known Limitations
Picture-based subtitles (PGS / VobSub), common on Blu-ray rips, are not yet shown on Samsung and LG. Text subtitles (SRT) work. PGS support is planned.
Converted audio is Dolby Digital 5.1. Atmos and 7.1 from TrueHD / DTS tracks become 5.1. Dolby Digital Plus (Atmos) tracks play directly with Atmos.
A long jump during live conversion takes a few seconds while the new position is prepared.
LG webOS: live audio conversion is not yet tested on real LG hardware.
Behaviour may vary depending on your TV model and media file.
Third-party software
The Windows installer includes mpv and FFmpeg (GPL). Their licence files are installed with StrømCinema, and their source code is available from their projects.

Thank You!
Thank you for all the feedback since 0.1.0 – it shaped this release.
Bug reports and suggestions are always welcome.

Enjoy your cinema! 🍿



CREDITS
-------
This product uses the TMDB API but is not endorsed or certified by TMDB.
