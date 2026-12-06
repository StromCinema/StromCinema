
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



StrømCinema 0.2.0 – Your Cinema, Your Hardware, Your Rules

A huge step forward for StrømCinema.

Version 0.2.0 introduces live audio conversion for Samsung and LG TVs, a complete Windows installer, significantly faster subtitles, and a smoother experience across supported devices.

No subscriptions. No middleman. No unnecessary hardware.

Your library. Your hardware. Your cinema.

📺 Available Platforms
=====================================

StrømCinema currently supports:
Windows – Media server
Android TV / Google TV – Native TV app
Samsung Tizen TVs – Native TV app
LG webOS TVs – IPK package (testing stage)

✨ What's New in 0.2.0
=====================================

🔊 Live Audio Conversion – Samsung & LG
-Audio compatibility just got a major upgrade.
-Movies containing DTS, DTS-HD MA, Dolby TrueHD, and other unsupported audio formats can now play without manually converting your files.
-StrømCinema handles the conversion automatically:
-Video is passed through untouched, preserving original picture quality.
-Unsupported audio is converted to Dolby Digital 5.1.
-Playback starts within seconds.
-Resume playback is supported.
-Seeking works during playback.
-Switching audio tracks works during playback.
-Supported formats such as Dolby Digital, Dolby Digital Plus / Atmos, and AAC continue to play directly.



🪟 A Complete Windows Installer
=====================================

Introducing Strom-Setup-0.2.0.exe.

-Installing StrømCinema is now easier than ever. Everything is included in one installer – no separate mpv or FFmpeg downloads required.
Installer features:
-Includes all required components.
-Start Menu shortcut.
-Optional desktop shortcut.
-Option to launch StrømCinema automatically when Windows starts.
-Automatically configures a Windows Firewall rule for local network access.

Upgrades existing installations without removing your settings or library.

Simply install, launch, and let your TVs find your server.

💬 Faster & Better Subtitles
=====================================

-Subtitles have received several important improvements:
-Embedded SRT subtitles now load within seconds, even in large movie files.
-Fixed Samsung subtitle selection issues involving multiple tracks and forced subtitles.
-Improved handling of two-line subtitles.
-Samsung subtitles now preserve line breaks and are limited to 70% of the screen width.
-Selected audio and subtitle tracks are remembered for future playback and Resume.

📺 Samsung Tizen Improvements
=====================================
-A smoother experience from start to finish:
-Faster navigation and reduced processing per button press.
-Smaller cover images (500 × 750) for faster decoding.
-Improved shelf performance when holding navigation buttons.
-Smoother startup intro.
-General performance improvements.

📺 LG webOS Improvements
=====================================
-Updated video player interface, now fully in English.
-Fixed Back button behaviour inside the app.
-No more unwanted exit confirmation pop-ups when navigating backwards.
-Live audio conversion for DTS and TrueHD.
-Performance and subtitle improvements matching the Samsung version.

Note: The LG version is still in testing. See the limitations section below.

⚙️ Server Improvements
=====================================
Detailed logging for live audio streams, making troubleshooting and bug reports easier.

-Smaller cover images downloaded for TV devices.
-General stability and performance improvements.

🚀 Installation Guide
=====================================

1. Windows Installation
Download Strom-Setup-0.2.0.exe from the Releases section.
Run the installer and follow the instructions.
Keep "Let the TVs on my home network reach the Strøm server" enabled.
Launch StrømCinema from the Start Menu.
Windows security notice
Windows Defender or SmartScreen may display a warning because the application is currently unsigned.
If prompted, select More info → Run anyway.


TVs can't find your server?
-Make sure your Windows network profile is set to Private:
-Settings → Network & internet → Network properties.

First-Time Setup
=====================================

When launching StrømCinema for the first time:
-Add your movie and TV series folders.
-Select the correct content type (Movies or TV Series).
-Configure audio passthrough if needed. mpv is already included.

Customise your preferred settings.

Click Save.
That's it! Your library is ready.

3. Android TV / Google TV
=====================================

You can install StrømCinema using Downloader or a compatible web browser.

Install Downloader or a compatible browser.
Enable Install unknown apps in your Android TV settings.
Open the StrømCinema APK download link.
Download and install the APK.
Launch StrømCinema.

Enjoy your cinema!

4. Samsung Tizen TV
=====================================
Download the .wgt package and follow the Samsung Tizen installation instructions for your compatible TV.

Dolby Atmos Setup Tip

To get Dolby Digital Plus / Atmos audio to your soundbar or receiver:

Navigate to:
Settings → Sound → Expert Settings → Digital Output Audio Format
2019 models: Select Dolby Digital+.
2020 and newer models: Select Auto.
Connect your soundbar or receiver using HDMI ARC.

5. LG webOS TV
   =====================================
   

Download the .ipk package and follow the LG webOS installation instructions for your compatible TV.

Please note: The LG webOS version is currently in testing. Live audio conversion for DTS and TrueHD is included, but has not yet been confirmed on real LG hardware.

Feedback from LG TV owners is especially welcome!

⚠️ Known Limitations
=====================================

A few things to be aware of:

Subtitle support
Text-based subtitles (SRT) are supported.

Image-based subtitles (PGS / VobSub), commonly found in Blu-ray rips, are not yet supported on Samsung and LG TVs.
PGS support is planned.

Audio conversion
Converted audio is Dolby Digital 5.1.
TrueHD and DTS 7.1 audio will be converted to 5.1.
Atmos metadata from TrueHD is not preserved during conversion.
Dolby Digital Plus / Atmos tracks that the TV supports are passed through directly.

Live conversion

Seeking over large distances during live audio conversion may take a few seconds while the new playback position is prepared.
LG webOS
Live audio conversion has not yet been verified on physical LG TV hardware.

Behaviour may vary depending on TV model and media file.

📦 Third-Party Software

The Windows installer includes:

mpv – Media playback engine.

FFmpeg – Audio and media processing.

Both are distributed under their respective GPL licences.

Licence files are included with StrømCinema, and their source code is available from their respective projects.

❤️ Thank You

A big thank you to everyone who tested StrømCinema 0.1.0, shared feedback, reported bugs, and helped shape this release.

StrømCinema is evolving, and there's plenty more to come.

Bug reports, suggestions, and contributions are always welcome!

Enjoy your cinema. 🍿

Project: https://github.com/StromCinema/StromCinema


CREDITS
-------
This product uses the TMDB API but is not endorsed or certified by TMDB.
