Two settings are available to configure the tray-icon for monochrome desktop trays (Issue #66):
   1. ***monochrome-tray*** switches to a monochrome theme defaulting to a light on dark icon.
   2. ***mono-light-tray*** is a second switch that changes the icon to  dark on light (*monochrome-tray* is the master switch, so both have to be enabled).

Sample captures of the tray icon options:

![277579465-2e4b33e1-12bf-403d-9c38-507b7590c02c](https://github.com/digitaltrails/vdu_controls/assets/5510901/047fd7dc-a049-4296-9baf-1ffddcf69332) ***<= monochrome-tray*** (KDE Breeze Dark Theme)

![277579149-063abe4d-bd0a-4f7b-a94b-fd60bef11f24](https://github.com/digitaltrails/vdu_controls/assets/5510901/a140f2e6-2cf8-4c85-af61-be162f5cbbd6) ***<= monochrome-tray + mono-light-tray*** (KDE Breeze Twilight Theme)

![277582193-2a2b7683-382c-4715-b804-e039caa95d9a](https://github.com/digitaltrails/vdu_controls/assets/5510901/51c7724a-b54a-4054-b343-d58f1a340c30) ***<= default tray icon*** (KDE Breeze Theme)


The tray theming is controlled manually to accommodate different combinations of dark/light tray/desktop theming.  For example,   the KDE Plasma *Breeze Dark* theme is dark-desktop/dark-tray, where as the KDE Plasma *Breeze Twilight* is light-desktop/dark-tray (automatically detecting a tray's theme in portable manner proved intractable).

When Preset-icons are overlaid onto the tray, they are altered to match.  In the sample captures above, the cloud-icon is altered to match the tray-icon. (This applies SVG icons only, and only if they are drawn in black/0x000000 or the *breeze* dark-tone/0x232629.)

To accommodate unusual tray themes, it's now possible to override the normal tray-icon by placing an appropriate SVG file in  `$HOME/.config/vdu_controls/tray_icon.svg`.
