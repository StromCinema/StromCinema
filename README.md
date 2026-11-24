
STRØM CINEMA for Windows  -  version 0.1.0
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



StrømCinema 0.1.0 – First Public Release
Welcome to the first public release of StrømCinema!

StrømCinema is available for Windows, Android TV and Samsung Tizen TVs.

Windows Installation
Watch the installation guide

Download Strom_0.1.0-win32-x64.zip.

Extract the ZIP file.

Open the folder and run strom.exe.

Note: Windows Defender or SmartScreen may show a warning because the application is currently unsigned. Select More info → Run anyway if prompted.

2. First-time Setup
When launching StrømCinema for the first time:

Add your movie and TV series folders.

Select the correct content type (Movies or TV Series).

Add your TMDB API key or token to enable posters, artwork and metadata.

Configure your desktop player (mpv) and audio passthrough if needed.

Customise your preferred settings.

Click Save when finished. Your library is ready!

3. Android TV / Google TV Installation
You can install StrømCinema using Downloader or a web browser.

Install Downloader or a compatible browser.

Enable Install unknown apps in Android TV settings.

Open the download link:

Download StrømCinema APK

Download and install the APK.

Open StrømCinema and enjoy!

4. Samsung Tizen TV Installation
StrømCinema now also includes a Samsung Tizen .wgt installation package.

Download the .wgt file and follow the Tizen installation instructions to install StrømCinema on your compatible Samsung TV.

Thank You!

Thank you for trying StrømCinema 0.1.0!

This is the first public release, and feedback, suggestions and bug reports are always welcome.

Enjoy your cinema! 🍿


CLEANING UP / RESETTING
-----------------------
Close Strøm first.

  - Delete trickplay\ or converted\       : safe, they are made again when
                                            needed.
  - Delete data\tv-posters\               : posters are downloaded again
                                            from TMDB when needed.
  - Delete data\tv-progress.json          : forgets all resume positions.
  - Delete data\tv-metadata.json          : titles and posters are looked up
                                            at TMDB again.
  - Delete strom-config.json              : resets all settings, including
                                            your folders and TMDB key.
  - Delete the whole %APPDATA%\Strom      : completely fresh start.



CREDITS
-------
This product uses the TMDB API but is not endorsed or certified by TMDB.
