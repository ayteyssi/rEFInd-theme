# rEFInd-nils (Ubuntu + Windows 11 edition)

A clean, minimal dark theme for rEFInd.

This is a modified version of [NilsPvR/rEFInd-nils](https://github.com/NilsPvR/rEFInd-nils) by Nils van Rijsinge. It was modified in December 2026 by [ayteyssi](https://github.com/ayteyssi) with the help of [Claude](https://claude.com/claude-code), **specifically for an Ubuntu + Windows 11 dual boot**.

![Rendered preview of the theme with Windows 11 and Ubuntu as boot options.](./rEFInd-nils.png)

*Rendered preview at 2880x1800, not a real screenshot.*

## Changes from the original
- The selected item has a dark rounded square behind it instead of an underline (OSes) or an outline (tools).
- New Windows 11 and Ubuntu logos, and larger icons.
- Only two tools are shown: BIOS/UEFI settings and shutdown. Their icons were redrawn.
- GRUB and Ubuntu's fallback boot loader are hidden, so only Windows 11 and Ubuntu remain.

## Screen resolution
The theme was made for a **2880x1800** screen. It works at other resolutions, as the menu is always centred, but icon sizes are in pixels, so they look bigger on a lower-resolution screen. For 1920x1080, try these values in `theme.conf`:

```
small_icon_size 92
big_icon_size 256
```

## Installation
1. Copy this folder to `EFI/refind/themes/rEFInd-nils` on your EFI partition. Keep that folder name, because `theme.conf` uses it in its paths.
2. Add this line at the end of `EFI/refind/refind.conf`:

```
include themes/rEFInd-nils/theme.conf
```

**Before using it on another PC:** `theme.conf` hides GRUB, so rEFInd must be able to start the Ubuntu kernel directly. If Ubuntu is missing from the menu, remove the `dont_scan_files` line at the end of `theme.conf`.

The tools line was written for rEFInd 0.14.2 as packaged by Ubuntu; see the comment in `theme.conf`.

## Credits
The original theme is by Nils van Rijsinge:
- https://github.com/NilsPvR/rEFInd-nils

OS icons, except the Windows 11 and Ubuntu logos, are from and licensed under GPL-3.0 license:
- https://github.com/2KAbhishek/refind2k

Tool, function and other icons, except the BIOS/UEFI and shutdown icons redrawn from them, are from:
- https://github.com/indgy/refind-bsd-black

The selection backgrounds were made for this version.

The Windows and Ubuntu logos are trademarks of Microsoft and Canonical. This project is not affiliated with either.

## License

This project contains components under multiple licenses:

- The original code and additions by Nils van Rijsinge are licensed under the MIT License (see [MIT-license.txt](./MIT-license.txt)).
- Some assets are from projects under the GNU General Public License v3.0 (see [Credits](#credits)).

Therefore, the combined work, including these modifications, is distributed under the terms of the GNU General Public License v3.0 (see [LICENSE](./LICENSE)).
