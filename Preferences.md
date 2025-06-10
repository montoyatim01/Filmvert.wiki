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

## Debayer Mode
The algorithm which camera-raw files are debayered with is selectable. For more information on the algorithms and for comparisons, [this libraw forum post](https://www.libraw.org/node/2306) can be used as a reference.

## Custom OCIO Config
Custom OCIO configurations can be imported for expanding the available colorspaces with which to import/export images.
