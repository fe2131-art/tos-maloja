# maloja for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for maloja 3.2.12,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/krateng/maloja
Help / documentation: https://github.com/krateng/maloja/blob/master/README.md
Source repository: https://github.com/fe2131-art/tos-maloja
Publisher: fe2131-art

## Package contents

The submitted package (`maloja-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `maloja-fe2131art.lang`, `maloja-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-maloja#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-maloja (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this package fetches artist, track and album images from MusicBrainz, CoverArtArchive and Deezer when a page needs them (no API key needed); the server downloads those images and serves them itself. Last.fm, Spotify and TheAudioDB are used only if you enter your own API keys in the settings. The server scrobbles to Last.fm or another Maloja instance only if you enable and configure it. The version check on the admin page runs in your browser against pypi.org, not from the server. No telemetry or analytics are sent by this package. Scrobble clients (apps and players) send track data to this NAS only, using the API key in the app data folder. Data stays in the app data folder on this NAS (SQLite files); nothing else leaves the NAS. This package is not affiliated with or endorsed by the Maloja project (krateng).

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this package fetches artist, track and album images from MusicBrainz, CoverArtArchive and Deezer when a page needs them (no API key needed); the server downloads those images and serves them itself. Last.fm, Spotify and TheAudioDB are used only if you enter your own API keys in the settings. The server scrobbles to Last.fm or another Maloja instance only if you enable and configure it. The version check on the admin page runs in your browser against pypi.org, not from the server. No telemetry or analytics are sent by this package. Scrobble clients (apps and players) send track data to this NAS only, using the API key in the app data folder. Data stays in the app data folder on this NAS (SQLite files); nothing else leaves the NAS. This package is not affiliated with or endorsed by the Maloja project (krateng).
