RPMS provides out-of-the-box an instance of LMS with near-standard LMS-settings. You can find the changes made within RPMS [here](https://github.com/markbaaijens/rpmusicserver/wiki/Record-LMS%E2%80%90settings#2-change-lms-settings). The most important change is the usage of the Material-theme. 

Optionally, some personal settings can be made after the install of RPMS. Description of the how-to is based on the Material Skin-theme (default within RPMS).

- Language
  - choose the language as desired:
    - Settings, Server, Basic settings, Language: [choice]
- Music and Artist Information
  - this plugin will give info about the artist, album, song (song-text), as well as artist-pictures: 
    - Settings, Server, Manage Plugins
      - activate 'Music and Artist Information' (3rd party)
- Full auto-rescan (not recommended)
  - this (already enabled) plugin can correct any scan-errors b/c the complete collection gets a rescan:
    - Settings, Server, Rescan Music Library, Settings:
      - Rescan Timer: on
      - Set Rescan Time: 04:00 AM
      - Rescan Type: Clear library and rescan everything
  - Note: all clients must be reset afterwards by refreshing the LMS-page/info due to some refresh-problems, which can be quite annoying