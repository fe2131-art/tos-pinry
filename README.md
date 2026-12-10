# pinry for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for pinry 2.1.15,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/pinry/pinry
Help / documentation: https://pinry.github.io/pinry/install-with-docker/
Publisher: fe2131-art

## Package contents

The submitted package (`pinry-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `pinry-fe2131art.lang`, `pinry-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the BSD-2-Clause licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no external service is contacted by default; pins, images, database and settings stay on this NAS. Creating a pin from a URL makes the server download that user-specified URL, avatar images may be loaded from Gravatar using a hash of the user's e-mail address, and plugins contact only what the admin configures. Root-start exemption: the official getpinry/pinry image declares no user and its start script must start as root to collect static files, migrate the database, chown /data and start nginx; Pinry itself runs as uid 1000 (www-data)

## Licence

Upstream licence: BSD-2-Clause
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no external service is contacted by default; pins, images, database and settings stay on this NAS. Creating a pin from a URL makes the server download that user-specified URL, avatar images may be loaded from Gravatar using a hash of the user's e-mail address, and plugins contact only what the admin configures.
