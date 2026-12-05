# Scoop bucket for Lightswitch

This bucket has the [Scoop](https://scoop.sh) manifest for
[Lightswitch](https://github.com/DataToolsForAll/lightswitch), a free, open-source (GPL-3.0-or-later)
Windows tray program from [Data Tools for All](https://datatoolsforall.com). It puts an HDR switch, a
brightness slider for every display, a Night light switch and your PC's RGB lighting in one tray flyout.
It needs 64-bit Windows 10 (version 1803 or newer) or Windows 11. It is a beta.

## Install

```powershell
scoop bucket add datatoolsforall https://github.com/DataToolsForAll/scoop-bucket
scoop install lightswitch
```

Then start Lightswitch from the Start menu (it appears in the notification area). The command-line tool
is on your PATH as `lsw`, for example `lsw hdr toggle`.

## What you get

Scoop installs the portable zip from the project's
[Releases page](https://github.com/DataToolsForAll/lightswitch/releases), checked against the SHA-256
in the manifest. It is the same program as the installer's, with these differences:

- No sensor helper (`lsw-sensors.exe`) and no scheduled task. The menu item **Memory temperatures and
  CPU fan** is not available. Use the installer from the Releases page if you want it.
- Settings are in the registry (`HKEY_CURRENT_USER\Software\Lightswitch`) and the log is in
  `%LOCALAPPDATA%\Lightswitch`, not in Scoop's folders. Scoop's `persist` does not apply.

## Update and remove

Quit Lightswitch from its tray menu first. Scoop stops with a "still running" message otherwise.

```powershell
scoop update lightswitch
scoop uninstall lightswitch
```

If you ticked **Start when signing in**, untick it before you uninstall. `scoop uninstall` (with or
without `-p`) leaves your settings and log. To remove them, delete the registry key and the folder named
above.

## The build is not code-signed

Lightswitch has no code-signing certificate yet. The project's
[Unsigned builds](https://github.com/DataToolsForAll/lightswitch/blob/main/docs/UNSIGNED-BUILDS.md) page
says what that means and how to check a download.

## Problems

- Something wrong with the program: [Lightswitch issues](https://github.com/DataToolsForAll/lightswitch/issues).
- Something wrong with this manifest (a failed install, a hash error, a wrong version): open an issue
  here, or write to support@datatoolsforall.com.

The manifests in this bucket are released under the Unlicense (see `LICENSE`). Lightswitch itself is
GPL-3.0-or-later.
