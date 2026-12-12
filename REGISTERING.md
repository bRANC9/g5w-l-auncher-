# Registering a package in the SCOURGE App Store

The store registry lives in this repository (store-index.json, served by
GitHub Pages).  The launcher on the car reads it from
https://branc9.github.io/g5w-l-auncher-/store-index.json and shows every
registered package with all its published releases, dates and change
notes; the user picks a version and the car downloads that exact zip,
verifies its SHA-256 and installs it.

Registration is a pull request to this repository that updates
store-index.json.  The steps below are the maintainer workflow.

## 1. Build the package zip

Build the package USB tree on the maintainer machine and zip the whole
tree (run_stuff.sh at the zip root, payload/ below):

    sh packages/<pkg>/scripts/build_payload.sh /tmp/<pkg>-tree
    # zip /tmp/<pkg>-tree as <pkg>-<version>.zip

Versioning: YYYY-MM-DD date versions are the convention (for example
2026-12-12).  A version string is never reused for different bytes;
rebuilds of the same day get a suffix (2026-12-12.2).

## 2. Publish the zip

Upload the zip to the store-v1 release of bRANC9/hkg_SCOURGE (create a
new store-vN release when the layout changes incompatible):

    https://github.com/bRANC9/hkg_SCOURGE/releases/download/store-v1/<pkg>-<version>.zip

Older zips stay published: downgrades and reinstalls of older versions
keep working from the App Store version list.

## 3. Add the release to the index

From a checkout of this repository, run the index tool from hkg_SCOURGE
(or the vendored copy in packages/launcher/scripts/):

    python3 make_store_index.py \
      --app packages/<pkg>/apps/<pkg>.app \
      --zip <pkg>-<version>.zip \
      --url https://github.com/bRANC9/hkg_SCOURGE/releases/download/store-v1/<pkg>-<version>.zip \
      --version <version> --date <YYYY-MM-DD> \
      --notes "<what changed for the user>" \
      --index store-index.json

The tool upserts the release (newest first), mirrors the newest release
into the top-level version/url/sha256/size fields older daemons read,
and stamps the real SHA-256 and size of the zip.  Write notes for the
car user: what changed, what to watch out for, migration hints.  Keep
them free of the literal key pattern "id" (the daemon parser is
deliberately simple).

## 4. Open a pull request

Open a PR to main in this repository containing only the updated
store-index.json (plus, when relevant, the package source changes in
packages/).  Review checklist:

- sha256/size in the index match the published zip (recompute to check)
- version is new, date is today, notes describe user-visible changes
- top-level fields mirror the newest release (the tool does this)
- the zip opens and contains run_stuff.sh at its root

After merge, GitHub Pages rebuilds within a minute and cars see the new
version on the next App Store Refresh.  No car-side action is needed.

## What the car does with it

- Refresh fetches store-index.json into the daemon cache.
- The App Store page lists packages; tapping one expands its releases
  with dates, notes and per-version Install/Update buttons.  The
  installed release is marked.
- Installing sends {id, version} to the daemon, which downloads that
  exact zip, refuses it on SHA-256 mismatch, extracts it and runs its
  run_stuff.sh.  Downgrades are allowed and follow the same path.
