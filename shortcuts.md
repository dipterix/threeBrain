# 3D Brain Viewer Shortcuts

`⇧` is Shift: `z/⇧Z` means `z` zooms out and `⇧Z` zooms in. The groups follow the control panel folders.

## Default

|Name           |Description                                                                                                              |Internal Flag                    |
|:--------------|:------------------------------------------------------------------------------------------------------------------------|:--------------------------------|
|"KeyZ"         |`z/⇧Z` - zoom out / in the slice panel under the pointer, or else the 3D view                                            |KEY_ZOOM                         |
|"KeyR"         |`r/⇧R` - hold `r` and click to place ruler points; press `r` twice quickly to undo the last point; `⇧R` resets the ruler |KEY_USE_RULER                    |
|"KeyF"         |`f` - hold and click to focus an object of the type chosen in "Focus Object Type"                                        |KEY_RAYCASTER_ALL                |
|"KeyF"         |`⇧F` - cycle the focus object type                                                                                       |KEY_CYCLE_FOCUS_TYPE             |

## Volume Settings

|Name           |Description                                                                                                              |Internal Flag                    |
|:--------------|:------------------------------------------------------------------------------------------------------------------------|:--------------------------------|
|"KeyL"         |`l` - switch between the 3D view and the 2x2 slice layout                                                                |KEY_CYCLE_VIEW_LAYOUT            |
|"KeyP"         |`p` - show / hide the slice panels                                                                                       |KEY_SIDE_PANEL                   |
|"KeyM"         |`m` - cycle the slice mode                                                                                               |KEY_CYCLE_SLICE_MODE             |
|"KeyG"         |`g/G` - next / previous crosshair gap: 0, 1, 2, 4, 8 mm, then hidden                                                     |KEY_CYCLE_CROSSHAIR_GAP          |
|"KeyC"         |`⇧C` - show / hide the coronal slice in the 3D view                                                                      |KEY_OVERLAY_CORONAL              |
|"KeyA"         |`⇧A` - show / hide the axial slice in the 3D view                                                                        |KEY_OVERLAY_AXIAL                |
|"KeyS"         |`⇧S` - show / hide the sagittal slice in the 3D view                                                                     |KEY_OVERLAY_SAGITTAL             |
|"KeyE"         |`e/⇧E` - move the coronal slice anterior / posterior                                                                     |KEY_MOVE_CORONAL                 |
|"KeyQ"         |`q/⇧Q` - move the axial slice superior / inferior                                                                        |KEY_MOVE_AXIAL                   |
|"KeyW"         |`w/⇧W` - move the sagittal slice right / left                                                                            |KEY_MOVE_SAGITTAL                |
|"KeyA"         |`a` - cycle the voxel (volume) data, such as atlases                                                                     |KEY_CYCLE_VOXEL_TYPE             |
|"KeyL"         |`⇧L` - cycle the voxel display mode                                                                                      |KEY_CYCLE_ATLAS_MODE             |

## Surface Settings

|Name           |Description                                                                                                              |Internal Flag                    |
|:--------------|:------------------------------------------------------------------------------------------------------------------------|:--------------------------------|
|"KeyM"         |`⇧M` - cycle the surface material (lighting model)                                                                       |KEY_CYCLE_MATERIAL               |
|"KeyP"         |`⇧P` - cycle the surface type                                                                                            |KEY_CYCLE_SURFACE                |
|"KeyC"         |`c` - cycle the clipping plane                                                                                           |KEY_CYCLE_CLIPPING_PLANE         |
|"BracketLeft"  |`[` - cycle the left hemisphere display (normal, mesh clipping, wireframe, hidden)                                       |KEY_CYCLE_LEFT                   |
|"BracketRight" |`]` - cycle the right hemisphere display                                                                                 |KEY_CYCLE_RIGHT                  |
|"BracketLeft"  |`⇧[` - lower the left hemisphere opacity by 0.3; after 0.1 it goes back to 1                                             |KEY_CYCLE_LEFT_OPACITY           |
|"BracketRight" |`⇧]` - lower the right hemisphere opacity by 0.3; after 0.1 it goes back to 1                                            |KEY_CYCLE_RIGHT_OPACITY          |
|"KeyK"         |`k` - cycle the surface color data                                                                                       |KEY_CYCLE_SURFACE_COLOR          |

## Electrode Settings

|Name           |Description                                                                                                              |Internal Flag                    |
|:--------------|:------------------------------------------------------------------------------------------------------------------------|:--------------------------------|
|"Period"       |`./⇧>` - next contact; `⇧>` also centers the crosshair on it                                                             |KEY_CYCLE_ELECTRODES_NEXT        |
|"Comma"        |`,/⇧<` - previous contact; `⇧<` also centers the crosshair on it                                                         |KEY_CYCLE_ELECTRODES_PREV        |
|"KeyV"         |`v` - cycle the electrode visibility                                                                                     |KEY_CYCLE_ELEC_VISIBILITY        |
|"KeyV"         |`⇧V` - cycle the electrode text                                                                                          |KEY_TOGGLE_ELEC_LABEL_VISIBILITY |
|"KeyO"         |`o` - cycle the contact outlines                                                                                         |KEY_CYCLE_ELEC_OUTLINE           |
|"KeyO"         |`⇧O` - cycle the electrode shape                                                                                         |KEY_CYCLE_ELEC_SHAPE             |
|"Backquote"    |`` `/⇧` `` - move the crosshair to the nearest contact and focus it; `` ⇧` `` moves the crosshair back                   |KEY_SNAP_NEAREST_CLICKABLE       |

## Data Visualization

|Name           |Description                                                                                                              |Internal Flag                    |
|:--------------|:------------------------------------------------------------------------------------------------------------------------|:--------------------------------|
|"KeyT"         |`t` - use the displayed data as the threshold data, keeping the threshold range                                          |KEY_SYNC_THRESHOLD               |
|"KeyS"         |`s` - play / pause                                                                                                       |KEY_TOGGLE_ANIMATION             |
|"KeyD"         |`d/⇧D` - next / previous data to display                                                                                 |KEY_CYCLE_ANIMATION              |

## Electrode Localization

Only in localization mode. There `` ` `` adds a contact instead of snapping the crosshair, and `` ⇧` `` does nothing.

|Name           |Description                                                                                                              |Internal Flag                    |
|:--------------|:------------------------------------------------------------------------------------------------------------------------|:--------------------------------|
|"Digit1"       |`1/⇧1` - move the current contact right / left by 0.1 mm                                                                 |KEY_ADJUST_ELECTRODE_LOCATION_R  |
|"Digit2"       |`2/⇧2` - move the current contact anterior / posterior by 0.1 mm                                                         |KEY_ADJUST_ELECTRODE_LOCATION_A  |
|"Digit3"       |`3/⇧3` - move the current contact superior / inferior by 0.1 mm                                                          |KEY_ADJUST_ELECTRODE_LOCATION_S  |
|"Digit4"       |`4/⇧4` - rotate the electrode shaft by 1° one way / the other                                                            |KEY_ADJUST_ELECTRODE_QUATERNION  |
|"Backquote"    |`` ` `` - add a contact at the crosshair, with no adjustment                                                             |KEY_REGISTER_FROM_CROSSHAIR      |


* The shortcut keys work while the pointer is over the viewer (the 3D view, the slice panels or the control panel), but not while a text field or drop-down in the control panel has keyboard focus
* The `keyboard shortcut` link under the logo in the control panel lists the keys bound in the current viewer; click a name there to find its control in the panel
* Hold a modifier key while dragging the brain to fix the rotation axis: `Shift` only tilts (vertical drag), `Ctrl` or `⌘` only turns (horizontal drag), and `Alt` spins the brain in the screen plane
* If you are using *macOS*, `Alt` is `Option [⌥]` and `Ctrl` is `Control [⌃]`
