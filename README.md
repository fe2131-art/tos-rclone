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
