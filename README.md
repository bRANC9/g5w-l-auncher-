# g5w-l-auncher — SCOURGE launcher + app manager

Home of the SCOURGE launcher (the AppHomeScreen app hub) and its app
manager: the App Store page plus the localhost store daemon that downloads,
verifies (SHA-256) and installs prebuilt package zips on the head unit.

This GitHub Pages site is also the package registry the launcher queries:

- Registry index: https://branc9.github.io/g5w-l-auncher-/store-index.json
- Browseable list: https://branc9.github.io/g5w-l-auncher-/

## Layout

- packages/launcher/ — the launcher package (hub page, tile face, App Store
  page, store daemon in src/store_daemon.c, installers, tests).
- packages/common/ — the shared helpers the launcher build needs, vendored
  with the package (qml_shared.sh, apps.sh, components.sh, install_io.sh,
  qml/component/*.qml).
- packages/ambient/scripts/qml_inject.sh — vendored copy the launcher
  payload ships for its card injection.
- index.html / store-index.json — the Pages registry (see below).

The package sources were moved here from bRANC9/hkg_SCOURGE
(packages/launcher). hkg_SCOURGE keeps shipping the launcher in MODE=all
combos until installing the launcher itself through the store is proven;
keep the two copies in sync until then (this repo is the source home).

## Registering a package in the store

1. Build the package USB tree on the maintainer machine
   (packages/<pkg>/scripts/build_payload.sh) and zip the whole tree
   (run_stuff.sh at the zip root, payload/ below).
2. Upload the zip as a release asset (hkg_SCOURGE releases, tag store-v1).
3. Run packages/launcher/scripts/make_store_index.py --app
   packages/<pkg>/apps/<pkg>.app --zip <pkg>.zip --url <release-url>
   --index store-index.json to fill sha256/size.
4. Commit the updated store-index.json here and push. The Pages site and
   the car pick it up immediately.

Entries with an all-zero sha256 (or size 0) are registered but unpublished:
the daemon refuses them, the web list shows them as not published yet.

## Build

    sh packages/launcher/scripts/build_payload.sh /tmp/launcher-out

Produces the USB tree with the hub pages, the store daemon binary
(prebuilt with the host compiler, static), the systemd unit and the
App Store tile manifest. Nothing is compiled on the car.

## On-car configuration

/rw_data/launcher/store.conf (written by the installer):

    PORT=8097
    WORK_DIR=/rw_data/launcher/store
    INDEX_URL=https://branc9.github.io/g5w-l-auncher-/store-index.json

See packages/launcher/STORE.md for the daemon API, index format and trust
model.

## Registration guide

See REGISTERING.md in this repository for the step-by-step registration workflow (build, publish, index PR, review checklist).
