# ghost for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ghost 6.83.0-next-alpine3.24,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/TryGhost/Ghost
Help / documentation: https://github.com/TryGhost/Ghost
Publisher: fe2131-art

## Package contents

The submitted package (`ghost-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ghost-fe2131art.lang`, `ghost-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: Ghost e-mail sending (SMTP or Mailgun), paid memberships (Stripe) and other integrations connect only if the owner configures them; by default mail uses direct sending, which may not deliver. The admin UI may load the signup-form script from the jsDelivr CDN, use Gravatar avatars, and contact Ghost embed/explore services. On first access create the owner account at /ghost/ immediately: until then anyone who can reach the port can claim the site. Plain HTTP, trusted LAN only unless behind your own HTTPS reverse proxy. Root-start exemption: the container starts as root only so the upstream entrypoint can prepare and chown the TOS data folder; Ghost then runs as the unprivileged uid/gid 1000:1000 via gosu, exactly as upstream

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: Ghost e-mail sending (SMTP or Mailgun), paid memberships (Stripe) and other integrations connect only if the owner configures them; by default mail uses direct sending, which may not deliver. The admin UI may load the signup-form script from the jsDelivr CDN, use Gravatar avatars, and contact Ghost embed/explore services. On first access create the owner account at /ghost/ immediately: until then anyone who can reach the port can claim the site. Plain HTTP, trusted LAN only unless behind your own HTTPS reverse proxy.
