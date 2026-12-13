# tariff-optimiser for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for tariff-optimiser 1.3.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/colfin22/tariff-optimiser
Help / documentation: https://github.com/colfin22/tariff-optimiser
Source repository: https://github.com/fe2131-art/tos-tariff-optimiser
Publisher: fe2131-art

## Package contents

The submitted package (`tariff-optimiser-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `tariff-optimiser-fe2131art.lang`, `tariff-optimiser-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-tariff-optimiser#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-tariff-optimiser (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the app makes no automatic external calls. Only when you press the Scrape rates now button (or POST /api/scrape) does it fetch the per-supplier rate cards from selectra.ie (six pages, one per supplier) and queue any rate differences as suggestions for you to review; nothing is auto-applied. If you configure Home Assistant in Settings, the app posts short notification messages to your own Home Assistant instance only. There is no telemetry or analytics. The app has no login, no accounts and no default password; keep port 19107 on a trusted LAN only and never forward it to the internet. It is useful only in Ireland, for ESB Networks smart-meter customers.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the app makes no automatic external calls. Only when you press the Scrape rates now button (or POST /api/scrape) does it fetch the per-supplier rate cards from selectra.ie (six pages, one per supplier) and queue any rate differences as suggestions for you to review; nothing is auto-applied. If you configure Home Assistant in Settings, the app posts short notification messages to your own Home Assistant instance only. There is no telemetry or analytics. The app has no login, no accounts and no default password; keep port 19107 on a trusted LAN only and never forward it to the internet. It is useful only in Ireland, for ESB Networks smart-meter customers.
