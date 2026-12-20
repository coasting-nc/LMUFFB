# Profiles: where they live, built-ins and sharing

> Updated December 2026 (FFB-HUB 0.8.302). This page replaces the earlier "New Preset System" announcement, whose folder layout and preset names applied to older versions.

## Where your profiles are

- FFB-HUB keeps your settings and profiles in the **settings-v2** folder next to FFBHUB.exe; your own profiles are in `settings-v2/user_presets`. The folder button next to the profile list opens it.
- When you update from an older version, your settings and profiles are converted once, and the originals are kept in `settings-v2/legacy-backup`.
- To update without losing anything, see [Updating to a new version](../../README.md#updating-to-a-new-version-without-losing-your-settings) in the README.

## Built-in profiles and your own

- **Built-in profiles** ship with the app and cannot be overwritten or deleted. New LMU installs start on **e-Sports (smooth)**; RaceRoom installs start on **Pure Steering (DD Default)**. The [README](../../README.md#choosing-a-profile-for-lmu-ffb-hub-0840-and-later) compares the LMU built-ins.
- To change a built-in, make your changes and save them as a new profile. Selecting the built-in again brings back its original values.
- Updates can improve the built-ins; your own profiles stay as you saved them.

## Sharing and importing

- **To share:** use **Export** in the profile bar, and send the `.toml` file.
- **To use someone else's:** use **Import** (from any folder), or copy the file into `settings-v2/user_presets`. Older `.ini` and `.toml` profiles are converted when imported.
- Profiles keep their balance on any wheel, and the app tells you which wheel a profile was made on. After importing a profile made on a much stronger or weaker wheel, adjust **Master Gain**.
