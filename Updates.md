# Updates

## Updating the app

From version 0.3.0 on, the app looks for a newer version a few seconds after it starts. This takes one request to
github.com. If a newer version exists, the app offers it.

- The update is only downloaded and installed when you click **Update and restart**.
- Only updates signed with EraseCord's key are installed.
- Versions before 0.3.0 do not update themselves. Install the newer version from the [releases page](https://github.com/Rn11/erasecord/releases).
  Version 0.2.0 users must reinstall once.

## Command line tool

The command line tool does not update itself. Download the newer `erasecord-cli-*` file from the
[releases page](https://github.com/Rn11/erasecord/releases).

## What is in a release

Each release contains:

- the installers for Windows, macOS and Linux,
- the `erasecord-cli-*` binaries,
- a signed `latest.json`, which the app uses to find updates.

The changes of each version are listed in [CHANGELOG.md](https://github.com/Rn11/erasecord/blob/main/CHANGELOG.md).

## How releases are published (for maintainers)

A version is raised in `Cargo.toml`, `app/package.json` and `app/src-tauri/tauri.conf.json`, and a section for it is
added to `CHANGELOG.md`. Merging into `main` starts the *Release* workflow. It tags the commit, builds everything and
publishes the release with that changelog section. The updates are signed with a key kept in the repository secrets.
Without these secrets, releases are built without update files. See [[Contributing]].
