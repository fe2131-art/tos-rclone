# Rclone for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Rclone](https://github.com/rclone/rclone)
— rsync for cloud storage, syncing files to and
from cloud storage providers — for TerraMaster NAS
devices running TOS 7.0+.

Single container running `rclone rcd`, the
authenticated remote-control API on port 5572.
There is no web interface (the upstream GUI needs
a second browser-facing API port, and
`--rc-web-gui` was removed upstream); use an
rclone client or the rc API. A random password is
generated on first start and saved as
`config/.password` in the app folder (user
`admin`); keep it private. Remote definitions and
their credentials are stored in the app folder.
FUSE mounting is not available. Packaged from the
official Docker Hub image, `rclone/rclone:1.76.0`
(amd64 + arm64).

## License

Rclone is released under the **MIT** license; see
`upstream-LICENSE.txt`.

## First run

WARNING: the API is unencrypted HTTP, so use it
only on a trusted LAN and never expose it to the
internet. The first download is about 35 MB.

## Package contents

The submitted package (`rclone-fe2131art.tar.gz`,
one per architecture) contains `config.ini`,
`docker-compose.yml`, `rclone-fe2131art.lang` and
`rclone-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-rclone#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
