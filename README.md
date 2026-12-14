![plex-studio](images/plex-studio-logo.svg)

# plex-assets

Public images for the Plex libraries' READMEs and NuGet packages. nuget.org and Visual Studio show a README image only
from a public address on a trusted domain, so the libraries (private repositories) link here:

| File | Used as |
| --- | --- |
| `images/plex-studio-logo.svg` | the logo at the top of each README, as Markdown `![plex-studio](https://raw.githubusercontent.com/NamNguyen09/plex-assets/master/images/plex-studio-logo.svg)`: nuget.org shows README HTML as text. 200 px wide on its own (`width`/`height`; the copy in plex-studio is 640) |
| `images/plex-studio-icon.png` | the 512x512 package icon (each library packs its own copy as `icon.png`) |
| `images/plex-studio-logo-obsolete.svg` | the README logo of a package that is no longer maintained: grey, the eye switched off, an OBSOLETE stamp (`https://raw.githubusercontent.com/NamNguyen09/plex-assets/master/images/plex-studio-logo-obsolete.svg`) |
| `images/plex-studio-icon-obsolete.png` | the 512x512 package icon of a package that is no longer maintained (pack a copy as `icon.png` in its last version) |

A changed file here changes every README that links it at once, including those of versions already published.

Copyright (c) 2024-2026 Tom Lee / Plex-Solution Software, Inc.
