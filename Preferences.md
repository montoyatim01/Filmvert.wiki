# Preferences
![preferences](images/Preferences.png)
Filmvert only has a few options for program customization.

## Undo Levels
Filmvert's undo/redo system works on a roll-based level. Changes across the whole roll are synced, so multi-image operations are easily undone (For instance undo-ing a paste). Beware that mashing the undo button could result in changes to images that are not currently in view in the roll.

The default limit is 200 operations.

## Auto-Save
Filmvert can auto-save images as you work. The frequency with which changes are saved to disk can be set. Auto-save will only save the xmp sidecar data. It will not save full-roll files. Those need to be manually saved either with **Save Roll**, **Save All**, or **Export Roll Metadata**

## Trackpad Mode
When enabled, horizontal or vertical scroll will move the image around the viewport. Otherwise when disabled, scrolling will zoom in/out of the image.

## Performance Mode
Performance mode is enabled by default. This results in a decrease of working image resolution for higher performance. More details can be found in the Technical Docs

## Max Simultaneous Exports
By default, Filmvert will attempt to run the same number of simultaneous exports as there are CPU cores on the system. This can be limited for machines that may be low on other system resources such as memory or video memory.

## Debayer Mode
The algorithm which camera-raw files are debayered with is selectable. For more information on the algorithms and for comparisons, [this libraw forum post](https://www.libraw.org/node/2306) can be used as a reference.

## OCIO Config
Filmvert ships with two built-in OCIO configurations: ACES 2.0, and ACES 1.3.
A Custom OCIO configuration can be imported for expanding the available colorspaces with which to import/export images.

## Hidden preferences
There are a couple of additional prefrence items that can be manually adjusted if needed/desired by making modifications to the preferences file.

The preferences file can be found at the following locations:
- macOS: ~/Library/Preferences/Filmvert/fv_pref.json
- Windows: C:\ProgramData\Filmvert\fv_pref.json
- Linux: /.local/Filmvert/fv_pref.json

The following additional options are available:
- proxyRes:
    - Valid values: 0.01 - 0.99
    - Default: 0.35
    - Description: Specifies the scale of the 'proxy' image buffer. This image buffer is the only image buffer kept when rolls are unloaded. This buffer is kept such that the UI will still display an image while a roll is re-loading. This buffer is also the source of the images for the Contact Sheets. Increasing this will utilize more video memory, and will result in a higher resolution contact sheet.
- renderTimeout:
    - Valid values: 1 - inf
    - Default: 90000
    - Description: This is the time in milliseconds that an export will wait for the GPU to render the image before giving up and continuing onto the next image. It is not recommended to change this setting.
- viewerSetting:
    - Valid values: 0 & 1
    - Default: 0
    - Description: Specifies the interpolation of the image viewer. 0 for Linear, 1 for Nearest. Linear will interpolate pixels as the image is zoomed in, Nearest will display individual pixels as they are. Good for viewing individual pixels.
- contactSheetBorder:
    - Valid values: 0.0 - 1.0
    - Default: 0.02
    - Description: Speficies the spacing/size of the borders surrounding each image in the contact sheet. A value of 0 will have the images sitting against each other.
