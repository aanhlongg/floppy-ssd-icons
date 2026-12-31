# floppy-ssd-icons
Icons for external storage devices (or whatever you want to use them for), modelled after a floppy disk SSD enclosure.

**Contents:**
- [macOS](#macos)
- [Windows](#windows)
- [Disclaimer](#disclaimer)

| Default | Holeless |
|:---:|:---:|
| <img src="default/Floppy.png" width="256" alt="Floppy disk icon with a strap hole"> | <img src="holeless/Floppy_holeless.png" width="256" alt="Floppy disk icon without a strap hole"> |
| macOS: [`Floppy.icns`](default/Floppy.icns) | macOS: [`Floppy_holeless.icns`](holeless/Floppy_holeless.icns) |
| Windows: [`Floppy.ico`](windows/Floppy.ico) | Windows: [`Floppy_holeless.ico`](windows/Floppy_holeless.ico) |

The macOS and Windows icons are stored separately on the drive, so you can set up both on the same one. The drive needs a format both systems can read, such as ExFAT.

## macOS

1. In Finder, click your external drive once to select it.
2. Press <kbd>Cmd</kbd> + <kbd>I</kbd> to open the Get Info window.
3. Drag the `.icns` file onto the small icon in the top left of that window.

To go back to the default icon, click the small icon in Get Info and press <kbd>Cmd</kbd> + <kbd>X</kbd>.

### Still seeing the old icon?

Finder may be showing a cached version, in which case you can try ejecting the drive and plugging it back in. If that doesn't help, clear the icon cache using the command below, then restart your Mac:

```sh
sudo rm -rf /Library/Caches/com.apple.iconservices.store
```

## Windows

1. Copy [`autorun.inf`](windows/autorun.inf) and the `.ico` file you want from the [`windows`](windows) folder to the top level of your drive, not inside a folder.
2. If you chose the holeless icon, open `autorun.inf` on the drive in a text editor and change the `icon=` line to:
   ```ini
   icon=Floppy_holeless.ico
   ```
3. Eject the drive and plug it back in. The icon should show up under **This PC** in File Explorer.

You can press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>1</kbd>–<kbd>4</kbd> in **This PC** to switch between icon sizes, from extra large (<kbd>1</kbd>) to small (<kbd>4</kbd>).

### Hiding the files

Select both files on the drive (`autorun.inf` and the `.ico` file), right-click > **Properties**, tick **Hidden** and click **OK**. Or use Command Prompt, replacing `E:` with your drive's letter and `Floppy.ico` with the icon you chose:

```bat
attrib +h E:\autorun.inf
attrib +h E:\Floppy.ico
```

The icon still works while the files are hidden. On an ExFAT drive, they stay hidden in Finder too.

## Disclaimer

Unofficial icons, generated with Google Gemini and inspired by the Hagibis floppy disk SSD enclosure. Not affiliated with or endorsed by Hagibis. All trademarks and product designs belong to their respective owners.
