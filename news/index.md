# Changelog

## threeBrain 1.4.0

Control Panel:

- Control panel values given from R (`controllers = list(...)`) are no
  longer overwritten while the viewer applies them. `Subject` reset
  `Voxel Cmap` to `unset` and `Component Index` to 0,
  `Opacity (all volumes)` reset `Voxel Opacity`, and `Show all (...)`
  showed a bundle again that its own `Show: ...` value hid, when listed
  after it
- The control panel names of `threeBrain` 1.3.0 apply again:
  `"Text Visibility" = TRUE` shows the channel numbers
  (`Electrode Text`), and `Frustum Near`/`Frustum Far` set the `Frustum`
  range
- The last dropped streamline file is no longer kept in memory after its
  streamlines are cleared (a debugging leftover held on to it)
- A `controller details` link under the logo lists the controls of the
  control panel, grouped by folder. Under each name, a description says
  what the control does and, for a list of choices, what each choice
  means; hovering over the control in the control panel shows the same
  text. Controls with a keyboard shortcut show their keys as the
  characters typed, such as `O` or `~`, and ticking
  `Only controllers with keyboard shortcuts` lists only those. The list
  follows what the control panel shows, so the localization controls and
  keys appear only in localization mode. Clicking a name opens its
  folder in the control panel and highlights the control
- A search box under the logo finds the controls of the control panel by
  name or description: type the starts of the words, such as `sm` or
  `surmat` for `Surface Material`, then click a match, or press `Enter`
  for the shaded one, to open its folder and highlight the control
- `shift+>` and `shift+<` step to the next and previous electrode
  contact, as `.` and `,` do, and also move the crosshair onto that
  contact and center the side slices on it, as a right-click does. They
  used to cycle `Left Mesh Clipping` and `Right Mesh Clipping`, which
  remain in the control panel
- `Bookmark Settings` (in the `Export Settings` folder) saves control
  panel settings as a browser bookmark. It lists the settings changed
  since the viewer loaded: tick the ones to keep (a box on each folder
  ticks all of its settings), and the camera view if wanted, then drag
  the link to the bookmarks bar or copy it into a new bookmark. Clicking
  the bookmark on a `threeBrain` viewer, for any subject, applies them
  again. Values that viewer does not offer, such as a surface type the
  subject does not have, are skipped
- `Insulation Opacity` (in the `Electrode Settings` folder) sets the
  opacity of a prototype electrode’s insulation, the shaft between its
  contacts. The default, 0.78, is the opacity it had before. The lead
  past the last contact stays at most 0.4, as before, and is never more
  opaque than the insulation. Below 0.3 the main view also shows the
  shaft’s far side through the near one, mixed halfway to gray to tell
  the two apart; the side panels, which always show both sides, gray the
  far side as well
- Text boxes in the control panel (text, number, color and range values,
  and the search box) keep the keyboard focus when the mouse leaves the
  panel, so typing is no longer cut off. Keyboard shortcuts stay off
  while a box has the focus; a click anywhere else, a slice panel
  included, ends the typing. A typed value is applied on `Enter` or when
  the box loses the focus, no longer when the mouse leaves
- `Download Viewer` (in the `Export Settings` folder) saves the viewer
  from the browser, without `R`. `HTML` writes one page holding
  everything the viewer shows, the files dropped on it included, with
  its current control panel values and camera view; the page opens in a
  browser, or in a viewer it is dropped on. `NVD` writes what the viewer
  shows (volumes, surfaces, electrodes and streamlines) as a `NiiVue`
  document. `GLTF` (the `Download GLTF` button) writes the 3D scene as a
  `GLB` file, as before
- `Download`, next to `Copy` in the `Controller State` row (the
  `Copy Controller State` button), saves the control panel values and
  the camera view as a `JSON` file. Dropping the file on a viewer, or
  pasting its text in `Paste to Set State`, applies them. The
  `Download Viewer` row, this row and `Paste to Set State` are now the
  last rows of `Export Settings`
- The files these buttons download are named the `BIDS` way,
  `sub-<subject>_datetime-<YYYYMMDDTHHmmss>_<suffix>.<extension>`, for
  example `sub-yael_demo_001_datetime-20261213T101500_viewer.html`. The
  suffix is `viewer` for `HTML` and `NVD`, `scene` for `GLB` (the file
  used to be `rave-model3D.glb`) and `controllerstate` for the
  controller state. `BIDS` uses `-` to join a key to its value, so the
  subject code keeps only its letters, digits and underscores
- A camera view saved with the `Controller State` buttons or in a
  bookmark now keeps the main view’s pan: a panned view used to come
  back centered
- `z`/`Z` zoom out/in the slice panel under the pointer, and the 3D view
  anywhere else; they used to zoom the 3D view only
- `g` widens the crosshair gap (`Crosshair Gap`, in the
  `Volume Settings` folder) through 0, 1, 2, 4 and 8 mm, then hides the
  crosshair; `G` steps back. Past either end they start over

Rendering Engine:

- The viewer now renders with `WebGPU`, the successor to `WebGL`.
  Browsers or pages without `WebGPU` keep working: the viewer falls back
  to `WebGL2` by itself, and both draw the same picture. A `shiny` app
  served over plain `http` from anything but the local machine is such a
  page, since browsers only expose `WebGPU` in secure contexts
- All custom shaders (surfaces, `MRI` slices, volumes, electrodes,
  streamlines and fat lines) were rewritten as `three.js` node
  materials, because `WebGPU` cannot compile the previous `GLSL` code
- A viewer whose `GPU` device is lost (a driver reset, or a laptop
  waking up) now shows a message with a reload button instead of
  freezing
- In `shiny`, a viewer that gets re-inserted (for example by
  `renderUI()`) reuses its cached viewer. Every re-insert used to build
  a second viewer while the first one kept its graphics contexts, so a
  few re-inserts exhausted the browser’s supply of them
- Screenshots and video recordings no longer drop the side-panel titles
- Debug mode reports frame timings with the `three.js` `Inspector`
  panel, replacing `stats-gl`, which always reported zero `GPU` time

Standalone Viewers (`save_brain`):

- A saved viewer now carries its web worker inside the page, so opening
  the file from disk no longer logs worker errors in `Chrome`, `Safari`
  and `Firefox`. Volume gradient maps, which were silently skipped in
  saved viewers, are computed again, and surfaces and streamlines do
  their heavy set-up off the main thread as they do on a server
- Wherever a worker genuinely cannot start, the viewer now says so once
  and does the work on the main thread instead. It used to try again for
  every surface and every volume, and one code path waited forever for a
  worker that never existed
- [`save_brain()`](https://dipterix.org/threeBrain/reference/save_brain.md)
  gains `controllers` and `main_camera`, so a saved viewer can open with
  the control panel values and the camera a running viewer shows. In
  `shiny`, pass `proxy$get_controllers()` and `proxy$main_camera` from
  [`brain_proxy()`](https://dipterix.org/threeBrain/reference/brain_proxy.md);
  in a script, give the values, for example
  `controllers = list("View Layout" = "flat-layout")`. Without them the
  viewer is saved as before

Remote Control:

- Other programs can now drive a viewer: `R` scripts, `Python`, and AI
  agents through the hub’s `MCP` mode.
  [`viewer_hub_start()`](https://dipterix.org/threeBrain/reference/viewer_hub.md)
  starts a small hub on this computer, or reuses the one already
  running, and later viewers show its passkey in the control panel’s
  “Passkey” field; “Connect” joins the hub. A viewer never connects on
  its own, not even a page that connected before. Once connected,
  “Auto-connect” (on by default) brings it back when its hub restarts
  with the same passkey
- Through the hub, programs send the commands
  [`brain_proxy()`](https://dipterix.org/threeBrain/reference/brain_proxy.md)
  sends in `shiny`, read the viewer’s state, receive clicks and other
  events, and take screenshots that look like what the user sees. Agents
  find a running hub and join it, or start one and give the user its
  passkey; they can also stop a hub and remove a viewer. Viewers tell
  the hub whether they are shown, so a viewer that its app keeps running
  hidden (for example after its pane was closed) is listed as hidden
- Programs and AI agents can add files to a viewer as if the user had
  dropped them on its drag-and-drop zone: volumes, surfaces,
  streamlines, electrode tables, color maps and viewer states. Agents
  use the `MCP` tool `drop_file` with a file on this computer (up to
  about 200 MB) or the text of a table; other programs send the command
  `drop_file`. The answer names the objects and control panel entries
  that the file added
- The hub (`Node.js` 18 or newer) listens on `127.0.0.1` only. Without a
  key, any program or web page on this computer can connect;
  `viewer_hub_start(generate_key = TRUE)` adds one.
  [`save_brain()`](https://dipterix.org/threeBrain/reference/save_brain.md)
  keeps the hub’s port in a saved viewer, not its key
- The repository’s `examples/` folder has `R` and `Python` clients and a
  skill for AI agents

Volume Rendering Improvements:

- Added precomputed gradient textures for faster normal calculation
  during volume rendering
- Implemented 3D `Sobel` filter for computing gradients on both
  continuous (MRI) and discrete (atlas parcellation) volume data
- Added `MatCap` (Material Capture) texture-based lighting for improved
  visual quality of volumetric surfaces
- Introduced gradient-based opacity modulation for continuous data
  visualization
- Added adaptive fast-pass empty space skipping with ray-angle-aware
  step sizing for improved rendering performance
- Added slice material instead of `RawMaterial` to wrap up changes to
  the `uniforms`
- Rewrote slice sampling method (super-sampling rather than completely
  linear interpolation) to improve the user experience when inspecting
  MRI slices
- Added outline mode for discrete overlays
- Added slice threshold, a user controller to strip the skulls
- Volume slice masks work even when orientation and dimensions are
  different
- Improved lazy rendering so the canvas does not forces the `GPU` to
  render unless there is a need to
- `NIfTI` volumes too large for the viewer now load instead of crashing
  it. A volume with more than `2^27` voxels per frame, or more than 2048
  voxels along an axis, is read decimated: the longest axis is halved
  until the volume fits, and only those voxels are read (nearest voxel,
  no averaging). When the non-zero voxels then fill a small enough box
  (at most `2^24` voxels), that box is read again at a finer resolution.
  Voxels keep their exact positions, a console warning says how the
  volume was read, and the limits are adjustable (`MAX_VOLUME_VOXELS`,
  `MAX_VOLUME_CORE_VOXELS` and `MAX_VOLUME_AXIS` in the viewer
  constants). Compressed files are inflated piece by piece, so a
  `1024^3` volume, or a `.nii.gz` larger than the browser’s memory for a
  single array, loads without being held whole

Worker Thread Infrastructure:

- Added `invokeWorker()` method to `ViewerApp` for unified worker thread
  dispatch with fallback support
- Added `ArrayBuffer` transferable support for zero-copy data transfer
  between main thread and workers
- Registered `computeVolumeGradients` as a worker-callable function for
  offloading heavy gradient computation
- Better fallback method for workers who don’t get new job spawned
- Worker spawn is throttled
- Worker results that transfer their buffers back are no longer posted a
  second time. The repeat post tried to clone the already-detached
  buffers and logged an unhandled `DataCloneError`
  (`TypeError: Type error` in Safari) for every surface
- Errors thrown inside a worker are now reported back to the viewer, so
  the request falls back to the main thread instead of waiting forever

Shader Optimizations:

- Converted `colorChannels` and `dithering` uniforms to compile-time
  shader defines for better GPU performance
- Added `USE_GRADIENT_MAP` and `SINGLE_CHANNEL` shader variants for
  optimized code paths
- Implemented two-sided lighting with proper view-space normal
  correction
- Added a per-camera lighting node (`ViewLighting`) so the four views
  (main plus three side canvases), which intentionally light with
  different lights, no longer evict and rebuild each other’s compiled
  shader and pipeline on every switch, several times a frame

Engine Updates:

- Upgraded `three.js` engine to `r186`
- Replaced the deprecated `three.js` `Clock` with a single shared
  `Timer`, advanced once per frame, so all animation deltas within a
  frame come from one time base
- Rebased the vendored fat-line material onto `r185` and gave it a
  private shader key so it no longer competes with the upstream one
- Removed `jsm` folder; optimized electrode shader to calculate inverse
  `modelViewProjection` in JavaScript rather than vertex-shader
- Updated `jsPDF` version

Main Camera Controls:

- Rewrote the main-camera trackball on top of the `three.js` `Controls`
  base class and Pointer Events, replacing the separate mouse and touch
  handler pairs it had carried since `r80`. Drags now use pointer
  capture, so releasing the button outside the viewer (or outside the
  browser window) no longer leaves the camera spinning, and pen input
  works like a mouse
- Wheel zoom now normalizes `event.deltaMode`. Firefox reports wheel
  deltas in lines rather than pixels, which made one wheel notch zoom
  roughly 30x less there than in Chrome; both now zoom at the same rate
- Wheel zoom, drag zoom, and pinch zoom are anchored on the cursor, so
  the point under the pointer stays put as you zoom. Set
  `canvas.trackball.cursorZoom = false` for the previous zoom-to-center
  behavior
- Pointer coordinates are taken from `getBoundingClientRect()` instead
  of the deprecated `window.pageXOffset`, so rotation and panning stay
  aligned after the surrounding page scrolls
- Measuring the viewer while it has no layout (a hidden `shiny` tab,
  `display: none`) no longer produces a `NaN` camera and a permanently
  blank canvas
- Removed the trackball’s undocumented `A`/`S`/`D` key bindings, which
  used the deprecated `keyCode` API and collided with the viewer’s own
  `a`, `s`, and `d` shortcuts
- Resetting the main camera now discards any zoom or pan still being
  damped out, so the reset lands exactly on the initial camera instead
  of being nudged off it by the tail of the last interaction
- The `wheel` listener is registered as non-passive, removing the Chrome
  console warning the viewer used to emit on every load
- Rotating, panning or zooming the main view no longer redraws the side
  panels, whose picture does not depend on the main camera. They are
  still redrawn whenever anything else changes, and always while
  animating, while the slice cameras follow the main camera, and while
  recording

Control Panel:

- The control panel’s widgets now run on `Tweakpane` instead of
  `lil-gui`. The `addController()`/`onChange()`/folder API is unchanged,
  so existing `controllers = list(...)` calls keep working for every
  controller not renamed below
- Added a range controller: one control with two handles for settings
  that are really a min/max pair. `Frustum Near`/`Frustum Far` became a
  single `Frustum` controller, and `Line MinLen`/`Line MaxLen` became a
  single `Line Length` controller
- **Breaking**: `Frustum Near`/`Frustum Far` and
  `Line MinLen`/`Line MaxLen` are replaced by the `Frustum` and
  `Line Length` range controllers above. Update any
  `controllers = list("Frustum Near" = ..., "Frustum Far" = ...)` to
  `controllers = list("Frustum" = list(min = ..., max = ...))`, and
  `controllers = list("Line MinLen" = ..., "Line MaxLen" = ...)` to
  `controllers = list("Line Length" = list(min = ..., max = ...))`
- The electrode animation panel gained a `Display Data (Graph)` line
  plot: it traces the focused electrode’s value over the recording’s
  time axis with a play-head cursor, and stays hidden unless a
  continuous variable with more than one time point is shown on the
  focused electrode
- Electrode contacts can be sized by data. `Radius Value` picks a
  continuous variable, `Radius Range` sets the values mapped onto two
  radii (the variable’s range by default), and `Radius Ratio` sets those
  radii in millimeters, for example `0.1,2`, or as multiples of each
  contact’s own radius with a leading `x`, for example `x0.5,2`. The
  middle of the range draws the middle radius (`1` for `0,2`), and on
  each side of it the radius changes on a log scale: its log is linear
  in the value. No contact is drawn smaller than 0.1 mm, or 0.01 mm if
  its own radius is under 0.5 mm, or 0.0001 mm under 0.05 mm. Blank
  keeps the original radius. Sizes follow the animation time; contacts
  without a value keep their radius. Sphere electrodes and the contacts
  of prototype electrodes are resized, prototype shafts are not
- `Voxel Label` and `Line Simplify Factor` now recompute only once a
  drag or edit finishes, rather than on every intermediate value while
  dragging
- Changing `Background Color` also refreshes the activity graph above
  once the color stops changing, keeping its colors in sync with the
  panel theme
- `Copy Controller State` and `Paste to Set State` still save and
  restore panel values under the new panel engine
- Buttons in the control panel span the full row instead of being capped
  to the width of a value field

View Layouts:

- Added a `View Layout` controller (under `Volume Settings`, after
  `Show Panels`) for slice-centered layouts similar to `ITK-SNAP`:
  `3dview` (the default, unchanged), `flat-layout` (the three slices in
  a row), `axial-focused`, `coronal-focused`, `sagittal-focused` (one
  slice featured large) and `2x2 (ITKSnap style)` (a 2x2 grid of four
  equal quarters that follow the viewer’s size). Set it from R with
  `controllers = list("View Layout" = "2x2 (ITKSnap style)")`
- The featured layouts arrange themselves by the viewer’s shape: at 5:2
  or wider the featured slice sits next to the other two, down to 4:3 it
  sits below them, and in a viewer narrower than 4:3, which leaves no
  room for the 3D view, the 2x2 grid is used instead
- A slice panel that is not square, such as a quarter of the 2x2 grid,
  shows the whole 256 mm field across its shorter side in true
  proportions; zooming in fills the rest of the panel
- In `sliceview-*` layouts the slice panels are locked in place, the 3D
  view is framed in the foreground color, and the canvas text (legend,
  timestamp, title) scales with the 3D view so it does not crowd a small
  panel
- Keyboard: `l` cycles the view layouts; `Voxel Display` moved to
  `Shift+L`

Streamline Visualization:

- [`threeBrain()`](https://dipterix.org/threeBrain/reference/threeBrain.md)
  gains `streamline_root`, folders holding streamline circuits, in
  priority order; the `streamline` folder of the brain’s directory
  (`fs/streamline`) is always read last, and folders missing on disk are
  skipped. The brain keeps them as `brain$streamline_root`, which
  [`add_streamline()`](https://dipterix.org/threeBrain/reference/add_streamline.md),
  `available_streamlines` and the `colormap.csv` lookup read. The files
  directly in every folder (and in their `default` sub-folders) form the
  `default` circuit; any other circuit comes whole from the first folder
  that has it, and a bundle or a `colormap.csv` entry found in several
  folders comes from the first
- Streamlines are simplified before they are drawn, with the new
  `Line Simplify Factor` controller: a bundle’s points are dropped while
  the drawn line stays within that many millimeters of the original, and
  0 draws every point. Tract files are often resampled far finer than
  the screen can show (the `CIT168` `alic` bundles carry a point every
  0.08 mm), and every segment is transformed again in each of the four
  views. At the default 0.05 mm, those bundles draw 14 times fewer
  segments, use a third of the graphics memory, and take between a fifth
  and a tenth of the frame time they used to. Streamline lengths and the
  `Line Selector` distances are still measured on all of the points
- Fixed a length filter that kept every streamline of a bundle asking
  for one segment more than the bundle has, which `WebGPU` rejects,
  dropping the whole frame. It was reachable with `Line MinLen` on any
  bundle of fewer than 200 streamlines
- Added support for `tt` streamline format
- Fixed `trk` format; supported `tck` format (drag and drop)
- A dropped streamline file (`trk`, `tck`, `tt`) no longer also shows up
  under `Configure ROI Surfaces`. Its `Visibility` controller there did
  nothing, stayed after `Clear Uploaded Streamlines`, and had the same
  name as the working one under `Configure Streamlines`, so the remote
  `controllers` command could not hide the tract
- Use `KDTree` to query the streamlines that intersect the target volume
- Streamlines have better memory management with random shuffle
- In highlight mode faded streamline widths can be adjusted
- `add_streamline` resolves sub-folders of a circuit, so part of a
  circuit can be loaded on its own (`alic/stn/*` instead of `alic/*`);
  the circuit is still the top-level folder, and a bundle in a
  sub-folder keeps that sub-path in its name
- **Breaking**: streamline visibility controllers are named by the full
  `circuit/bundle` key, the same key `add_streamline` takes, so two
  circuits holding a bundle of the same name are no longer ambiguous.
  Update any `controllers = list("Show: <bundle>" = ...)` to
  `controllers = list("Show: <circuit>/<bundle>" = ...)`, including for
  the `default` circuit

Surface Thresholding:

- Added `Surface Threshold Data`, `Surface Threshold Range`, and
  `Surface Threshold Method` controllers, so a surface can be colored by
  one vertex data while being thresholded on another, the way electrodes
  already could. Vertices failing the threshold fall back to the
  underlay (`curv`/`sulc`) color
- The threshold data offers the same choices as `Surface Color Data`,
  including drag-and-dropped `[custom measurement]` and
  `[custom annotation]`. Continuous measurements use the same seven
  operators as the electrode threshold; annotations threshold on a
  `|`-separated list of label names
- The mask gates whichever overlay is active, so it applies to
  `sync from voxels` and `sync from electrodes` as well as `vertices`
- FreeSurfer `annot` files now keep their per-vertex color table keys
  and label names, which is what makes annotation thresholding possible
- Masked-out fragments now skip the volume and electrode sampling in the
  surface shader instead of computing a color that is thrown away. With
  `sync from electrodes` and 200 active contacts, thresholding away 87%
  of the surface renders about 3x faster; the un-thresholded path is
  unchanged

Surface Colors:

- Added `Surface Color Map`, `Surface Color Min`, and
  `Surface Color Max` controllers, so continuous surface data added with
  `add_annotation` (for example `surf/sulc` or `surf/curv`) can be
  re-colored from the viewer, not only drag-and-dropped measurements.
  They show when `Surface Color` is `vertices` and the
  `Surface Color Data` is continuous, and can be set from R,
  e.g. `controllers = list("Surface Color Map" = "viridis")`
- The color range defaults to `+-max|v|` of the selected data and resets
  whenever `Surface Color Data` changes. Both hemispheres now share this
  range (they used to be scaled separately), and values outside it are
  clamped to the end colors; use the `Surface Threshold` controllers to
  hide values instead
- Drag-and-dropped surface measurements are colored by the same
  controllers: their `Color Map (Continuous)` selector sets
  `Surface Color Map`, and the surface `Clipping Min`, `Clipping Max`,
  and `Dynamic Color` controllers are removed
- Switching from one continuous surface data to another no longer
  carries the previous data’s clipping range over, which could hide most
  of the new data

Shiny Proxy:

- [`brain_proxy()`](https://dipterix.org/threeBrain/reference/brain_proxy.md)
  has a new field `controller_specs` and method
  `get_controller_specs()`: the type, choices, range, folder, and
  visibility of every controller, so an application can check values
  before calling `set_controllers()`. The viewer re-sends them when its
  control panel changes
- The viewer now reports controller values to `shiny` half a second
  after any change, including changes whose handlers did not report (for
  example `Background Color` or `Voxel Display`) and crosshair moves
  made by clicking a slice, so `$controllers` and `$plane_position` no
  longer go stale
- Fields `background`, `surface_type`, `display_variable`, and
  `side_display` now follow the controllers; they used to return their
  defaults because the viewer never sent them
- Field `plane_position` is reactive, as documented
- Fixed `set_display_data()`, which failed in the viewer, and
  `set_focused_electrode()`, which the viewer ignored
- A page can ask the viewer for pictures of its views by dispatching one
  `viewerApp.captureOnce` event on the viewer’s wrapper
  (`.threejs-brain-canvas`) with an object as `detail`: the viewer draws
  a frame and, right after drawing it, adds `{ canvas, dataURI }` (a
  `PNG` data URL) to `detail.views` for the main view and each shown
  side view, and sets `detail.dataURI` to the main view. The viewer
  draws only when something changes, and a copy of a `WebGPU` canvas
  taken outside the frame that drew it can be blank (`Chromium`) or out
  of date. `shidashi` sends the event before it captures the viewer for
  an agent
- `set_zoom_level()` and `set_matrix_world()` now redraw the viewer at
  once; the change used to show only after the next mouse move

Minor Changes:

- Automatically download template subject when `merge_brain` is called
  but the subject is missing
- Electrode transparency is improved when visualized as geometry
- Electrode `Additional Data` text containing an `<a href=...>` link now
  renders as a clickable link in a message bar at the bottom of the
  canvas instead of raw markup; links open in a new tab
- Using physical/standard materials for electrode prototype geometries
- Allowed electrode prototype transforms to be rigid when mapping to
  template
- Removed `raveio` from comments and using scanner RAS for slices
- Added `fsaverage_inCIT168` template
- Added `radiographic` view
- Added global ruler next to compass
- Added `read_colormap` to support reading from `RAVE` (`JSON`) or
  `ITK-SNAP` format
- Mask is now applied to slice overlays
- `volume_to_surf` with the default implicit smoothing reduces surfaces
  with more than `max_vertices` vertices (500,000 by default) with
  [`ravetools::vcg_decimate`](https://dipterix.org/ravetools/reference/vcg_decimate.html)
  before smoothing; a whole-brain atlas at sub-millimeter resolution
  gives millions of vertices and used to crash `R` while smoothing. The
  same `lambda` and `degree` smooth a decimated mesh more, so raise
  `max_vertices` to smooth at full resolution. With a `ravetools`
  version that has no `vcg_decimate` (0.3.2 and earlier, whose implicit
  smoother crashes on large surfaces), surfaces with more than 20,000
  vertices are returned without smoothing, with a warning
- `volume_to_surf` gains `smooth_method = "explicit"` to smooth with
  [`ravetools::mris_smooth`](https://dipterix.org/ravetools/reference/mris_smooth.html)
  (`smooth_iterations` rounds of neighbor averaging) instead of the
  implicit solver, falling back to the `"laplace"` type of
  [`ravetools::vcg_smooth_explicit`](https://dipterix.org/ravetools/reference/vcg_smooth.html)
  when `mris_smooth` is not available, and `smooth_method = "none"` to
  skip smoothing; neither is decimated
- Use `MeshBasicMaterial` when rendering sphere electrodes for better
  performance
- Updated `BlueRed` color palette to match with the `ravebuiltins` color
- Removed obsolete `freesurfer_brain` and embrace the new universal
  interface `threeBrain`
- Added `render` method for template brain for remembering the states in
  shiny applications
- `merge_brain` also gains new argument `electrode_priority` to control
  the priority when setting electrode shape
- Added pseudo random generator
- Native annotation from template supports `FreeSurfer` `curv` file too
- Surface mapping is more robust even if the hemisphere is unset: using
  `MNI152` R-axis to infer the hemisphere instead
- Added `YBA` atlas color-map
- Improved readability for screenshots and recordings
- Screenshot and recording filenames now use full-year with local
  timestamp
- Preserved canvas context to allow obtaining `dataURL`
- The on-canvas readout for surfaces and volumes shows the value before
  the data name (`0.52 (sulc)` rather than `sulc = 0.52`), so a long
  data name, such as a dropped file’s, can run off the panel without
  hiding the value
- With no volume selected in `Voxel Type`, the footer of the slice
  panels shows the MRI intensity at the crosshair instead of nothing:
  the value stored in the image file, then the 0-1 value the slice is
  drawn from, such as `110 (0.4314)`. The footer also follows
  `Voxel Type` changes right away rather than at the next crosshair move

Electrode Localization:

- Added “interpolate without refine” option for electrode localization,
  if the users prefer
- Added support for multiple electrodes
- Added per-contact active/inactive tracking for `InstancedMesh`
  contacts: inactive contacts suppress outlines; `hide inactives`
  visibility mode discards inactive contact fragments via
  `HIDE_INACTIVE_CONTACTS` shader define
- Added `guessHemisphere()` to infer electrode hemisphere from
  `FreeSurfer` anatomical label
- Localization accuracy: every position calculation was checked against
  coordinates computed independently from the image headers, and these
  were fixed (voxel centers are at integer indices, as in `NIfTI` and
  `FreeSurfer`):
  - Atlas labels (`FSLabel_*`) were read from a voxel half a voxel below
    the contact, so a contact near a region boundary could get the
    neighboring region’s label. **Labels saved by earlier versions may
    be wrong**; for example, 6 of the 48 saved `aparc+aseg` labels of
    the `RAVE` demo subject `yael_demo_001` change
  - Interpolating or extrapolating contacts along a shaft (with
    auto-refine off) returned voxel corners, about 0.9 mm from the voxel
    centers, and could read past the edge of the volume
  - Clicking a `CT` with non-cubic voxels placed contacts slightly off
    the depth of the clicked voxel (up to 0.03 mm on a 0.39 x 0.39 x 1
    mm `CT`)
  - Clicking a side panel placed the cross-hair 1 pixel left of and 2
    pixels above the pointer (1 to 2 mm at the default zoom)
  - A `CT` passed to `brain$localize()` or
    [`localization_module()`](https://dipterix.org/threeBrain/reference/localization_module.md)
    as a loaded image (rather than a file path) failed to show up, and
    once shown sat half a `CT` voxel off in every direction (0.87 mm
    with 1 mm voxels), as did every contact placed or refined on it.
    `RAVE`’s electrode localization module passes a file path and was
    not affected by this one

New Experimental Electrode Prototypes:

- Added `PMT-2102-16-099` specifications
- Added `BF09R-SP51X-0BB` specifications
- Added `BF07R-SP21X-0B0`, `BF08R-SP21X-0C2`, `BF09R-SP21X-0BB`, and
  `BF12R-SP21X-0C3` (`AdTech`) specifications
- Added `RD16R-SP03/05X` (`AdTech`) specifications
- Added `AdTech RD` series specifications (`RD06R`, `RD08R`, `RD10R`,
  `RD12R`, `RD14R` variants in multiple spacing sizes)
- Added `DIXI-D08-15PIX` and `DIXI-D08-18PIXEL` specifications
- Added `DIXI-MM08` electrode specifications
- Added `Behnke-Fried` electrode specifications
- Added `NeuroOne/Zimmer` electrode specifications
- Added `Medtronic 3387` and `Medtronic 3389` `DBS` lead specifications
- Added `NeuroPixel NP1001`, `NP2004`, and `NP2014` shank specifications
- Added `Spencer-MXene-7x18` `ECoG` array specifications

Drag and Drop Improvements:

- Drag and drop is handled by file-system API or `WebKit` before
  fallback to naive approaches to support dropping in folders
- Drag drop supports folders now
- The default colors for dropped objects are determined by their file
  names to avoid random colors
- Drag-and-dropped files now generate consistent default colors and
  ignores the left-right keywords
- Fixed drag and drop multiple files issue
- Fixed drag and drop color key length issue
- Added try-catch to handle file processing errors to avoid stopping
  processing files
- Dropping an electrode value table that has a `Time` column for a
  variable that is already loaded (for example the values again after
  the coordinates, or edited values after a `_colormap.csv` file) now
  updates the electrodes. It used to fail silently and keep the previous
  values
- Dropping a saved viewer (a page from `Download Viewer`) opens it in
  place of what the viewer shows: the viewer clears its data and starts
  again from the page. Files dropped with it are not added, and a page
  that cannot be opened leaves the viewer as it is

Bug Fixes:

- Suppressed rendering flags when the trackball is inactive, fixing the
  rendering policy
- Unsigned 32-bit `NIfTI` volumes load; they used to fail with a missing
  type error
- `NIfTI-2` headers are read correctly. Dimensions and data offsets with
  a byte of 128 or more were misread (an axis of 384 voxels read as
  128), so such volumes failed to load or showed shifted voxels
- Fixed the `datacube2` (atlas) ISO surface: an unnormalized color-key
  byte made every non-zero label take the `>= 1` branch, so the whole
  surface rendered as a single flat color (the last entry in the color
  map). Colors now decode from display space correctly, with a matched
  emissive term so the surface’s brightness lines up with the
  ray-marched volume it stands in for, and `GLTF` export bakes in the
  same corrected colors
- Fixed continuous color maps (surface data and the volume ray-marching
  ramp) coming out too dark from converting `sRGB` to linear color twice
- `MRI` slices and slice overlays are drawn with each voxel exactly
  where its coordinates say it is. They used to be shifted by up to half
  a voxel, which showed at high zoom as the cross-hair not landing on
  the voxel it reads
- Surfaces colored with `sync from voxels` read the voxel whose center
  is nearest instead of a neighboring one
- The side panels no longer show a strip of the viewer’s background
  color past the edge of the volume
- Side panels show an electrode contact wherever the `Frustum` around
  the slice cuts it, on either side of the slice. They used to cut
  contacts off unevenly: with the default `Frustum`, a contact of 2 mm
  radius centered 1 mm above the axial slice was hidden, while one
  centered 1.5 mm below it still showed
- Electrode colors update as soon as a controller changes them; since
  the `three.js` `r185` upgrade they showed one frame late, so a change
  could appear not to take effect until the next interaction
- Electrode colors follow data sent right after the viewer loads, such
  as `brain_proxy$set_electrode_data()` from a `shiny` module.
  Electrodes whose value did not change between two such updates could
  keep the color of the viewer’s first frame (seen as stale cluster
  colors in `RAVE`’s clustering modules), and the side panels could keep
  an electrode’s previous color after any data change
- Electrode tables with `MNI152` but no `MNI305` columns now get
  `MNI305` converted from `MNI152`; unless `coord_sys` was `MNI152`, the
  values used to be copied unchanged. Rows whose `MNI152` coordinates
  are all zero keep their `MNI305` coordinates missing
- [`localization_module()`](https://dipterix.org/threeBrain/reference/localization_module.md)
  and `localize()` given a `CT` already read into `R` now convert
  volumes whose `NIfTI` transform is coded as `MNI152` from `MNI152` to
  `MNI305` before placing them; they used to be treated as `MNI305`
- `volume_to_surf` warns and returns a mesh with a single vertex and no
  face when no voxel lies within the thresholds, and still saves it to
  `save_to`; it used to stop with `a dimension is zero`, which aborted
  loops over atlas labels
- `volume_to_surf` treats `NA`, `NaN`, and infinite voxels as invalid
  and leaves them out of the surface; infinite voxels above
  `threshold_lb` used to be part of the surface when `threshold_ub` was
  `NA`
- Sphere electrodes (electrodes without a prototype, or with
  `priority = "sphere"`) have a round outline. It used to be a polygon
  with a notch on one side: the sphere had few faces, and its normals
  were recomputed with a split along a seam of the mesh. The inner edge
  of every electrode outline is now computed per pixel, so it stays
  smooth when zoomed in
- At zoom 1 the slice panels keep the anatomy still and only the
  crosshair moves. Dragging the crosshair past the edge of the 256 mm
  field, which a panel that is not square shows along its longer side,
  used to slide the image with the pointer. Turning `Radiographic View`
  on or off, or moving the crosshair without re-centering the panels (a
  right-click in focus mode, or typed `Crosshair ScanRAS`,
  `Crosshair tkrRAS` or `Affine MNI152` coordinates), left the images
  off-center, and the next drag in one panel made the other two jump
  back
- Moving the crosshair no longer makes the slice panels flicker. A panel
  that draws one pixel per millimeter (zoom 1 in a panel of 256 px or
  less, on a screen with a pixel ratio of 1) puts every pixel center on
  a boundary between two voxels, and the whole slice used to jump by one
  voxel on most moves; with software rendering, larger panels also
  flickered along voxel edges
- A volume frees its gradient texture (4 bytes per voxel, 64 MB for a
  `256^3` volume) and its volume-rendering color palette when it is
  removed, for example when the viewer reloads its data or
  `Clear Uploaded Volumes` is clicked. They used to stay in memory, so
  the memory use of a viewer that shows volumes grew with every reload

## threeBrain 1.3.0

- Ray-caster with ruler now works on surfaces derived from volumes
- Fixed volume value range issue: instead of using `cal_min` and
  `cal_max`, always calculate the data minimum and maximum instead.
- Updated `jspdf` version
- Ruler supports multiple segments and displays segment lengths and
  angles for adjacent segments
- Minor edits on ruler
- Make sure the ruler does not automatically disappear unless pressing
  “R” key
- Added ruler helper
- Fixed template brain argument issue when template `atlas` and
  `annotation` types are not specified explicitly
- Supported dynamic color-map (value range) for continuous surfaces and
  volumes; supported showing additional volume components (such as time
  component in `fMRI`)
- Added prototype geometries for `AdTech-SD16R-AP0?X`
- Fixed color palette offset issue; Supported dropping color map for
  electrode contacts
- Handles infinite electrode numbers
- Fixed bugs drag & drop electrode data type: the electrodes with
  missing data will be reset, and the color palettes for existing data
  will be kept
- Fixed `GLB` format issue
- Minor change on the error message
- Multi-brain template passes extra arguments to template object
  constructor
- Function `threeBrain` does not automatically download templates if
  annotation is not found
- Disable downloading files in `WASM` by default to avoid triggering
  `CORS` condition that will terminate the program
- rewrote drag & drop code so its framework can be easily extended;
  surface color handlers now handle measurements and annotations
  different, with separate storage
- Added `FileDataHandler` classes to handle drag & drop files; supported
  drop-in electrode coordinate files
- `GIfTI` reader now respect the transforms if there exists a transform
  with target space to be the `scanner_anat`
- Allows continuous data cube to change color map
- `add_annotation` automatically compiles annotations from template if
  missing
- Fixing the side panels so the background color is always black
- Canvas and screenshot is transparent when background is `#ffffff`
- Fixed `shader` ignoring always-depth flag when outline is off; updated
  `jsPDF` to the 2.5.2 build
- Transition animation allows video recording
- Fixed screenshot button and improved video quality
- Fixed sub-cortical `ROI` matrices
- Added surface coordinate for cross-hair
- Fixed get controller state function; added stage transition, allowing
  users to create animations from key states
- Using “color” instead of separated `color` and `underlayColor`
  attributes for surface underlay
- Supported visualizing surface annotations; surface colors are synced
  to the electrode colors if the names are consistent; re-wrote the
  surface `shader` to support under- and over-lay colors
- Updated `SurfaceShader` to use morph normal and transformed positions
- Load other common surfaces by default
- Switching subject surface types will trigger morph if the number of
  vertex nodes are the same
- Allow animation presets to be shown even when data is not available;
  added keyboard shortcut to sync data threshold with display; added
  hidden features that are experimental; `crosshair` position is changed
  to scanner`RAS` and `Affine MNI152`; added `tooltip` title support for
  controllers; added global clock for app; updated `ViewerCanvas`
  constructor arguments; supported `useMorphTarget` for surface objects
- Fixed electrode `useMatrix` when contacts are represented as spheres
- Fixed template mapping, supported non-linear mapping for electrode
  geometries

## threeBrain 1.2.0

CRAN release: 2024-11-07

- Fixed shiny callback when electrode contacts are double-clicked
- Fixed contact-switching and highlight box
- Added `PMT` electrodes
- Fixed non-integer search radius issue
- Adjust electrode position can be done under volume-mode to improve
  user experience
- Electrodes with prototype geometries will use the prototype to infer
  the locations rather than spacial calculation
- Added keyboard shortcut for registering from cross-hair
- Added `get_atlas_values` for continuous atlases such as binary or
  probabilistic `ROI`
- The radius refers to maximum `RAS` distance instead of `voxel`
  indexing distance, hence more accurate when the atlas volume has
  imbalanced slice count
- Renamed `active-voxel` to `column-row-slice` but still keep the naming
  for backward compatibility
- `Voxel` filter is linear now when displayed at side slices only and
  when the slice mode is not `active-voxel`
- Fixed drifting issue when visualizing via active `voxel` mode
- Added direction arrow helper to `DBS` (or electrodes with non-zero
  model up vectors)
- Support `WebAssembly`
- Avoid using `pandoc` to save the whole page self-contained
- Fixed the depth issue in electrode material shader
- Set maximum render length cut-off for electrode prototypes
- Added model tangent (usually the direction) to electrode shader so
  outlines are correctly visualized
- Fixed electrode prototype rendering issue (color) on Windows
- Fixed the color map for discrete values
- Setting electrode prototype render order to be `-500` so it does not
  hide behind the transparent surfaces
- Plotting electrodes on slices now takes numerical `adjust_brightness`
  interpreted as quantile
- Changed default color palette for discrete values, removed colors that
  are too dark or gray
- Change `CT` threshold back to positive (3000) when switching from
  `DBS` leads back to `sEEG` leads.
- Support drag and drop annotation files
- Changed electrode material to display front-side only instead of
  double side to avoid overlapping contacts visually when spacing is
  small
- Added `Abbott` segmented electrodes `6170-6173`, with segmented
  electrodes clockwise viewing from `proximal` end
- Fixed a bug that may change electrode coordinate hand
- All the `DBS` electrode prototype maker uses natural `cos` for `x` and
  `sin` for `y`. However, this will cause electrodes to rely on
  rendering on back side (material)
- Added missing prototype
- Fixed `BSC` and `Medtronic` electrode orientation (now is
  counter-clockwise when viewing from `proximal` end)
- Added more spacing for `DBS` segmented contacts
- added prototypes for `Medtronic` segmented electrodes
- Added `BSC-DB` electrodes for `2202` `2201`
- Added internal test code for depth mapping
- Surface mapping has been implemented for depth electrodes, with
  dynamic offset threshold
- `surface_offset` has been added to electrode field
- `cvs_avg35_inMNI152` has the correct `talXFM` (scanner to `MNI305`)
  now
- Added `load_mesh` to surface object so users can load surface mesh for
  computation in `R`
- Added internal `calculate_distances` to compute the distances from a
  point to its projection to a list of mesh
- `DistanceShifted` in electrode table is taken into account and will be
  passed to electrode instances
- Inflated surfaces have offset by default
- Fixed a singular matrix bug when the electrode prototype `up` vector
  is zero or is parallel with the model direction
- Allowed the surface mapped electrodes to be snapped to the surface if
  the surface world matrix is not identity
- Force the inflated brain to have offset positions
- Added `DBS` electrode prototype `BSC-DB-2202`
- Prototype `set_transform_from_points` now tries to set rotation from
  transform `Euler` angle when the prototype guided marker is 1-ranked
  (electrode strip, `DBS` electrodes)
- Allowed electrode prototype to display markers; added viewer options
  for localization
- Changed electrode direction helper to be displayed inside of
  cross-hair group
- Allowed side panel to be displayed with atlas column-row-slice
- Added controller to display symmetric continuous color map for volumes
- Fixed the `GLTF` not showing inner-most contact issue
- Removed `devel` version of `ravetools` from check
- Update `Github` action check script
- Added `rhub` check
- Plotting slices have correct margins with partial plot
- Allow users to drag and drop value tables
- Allow users to hide cross-hairs
- Allow `shiny` app to change current color map via proxy
- Allows drag-drop electrode color files
- Added `set_electrode_data` to brain proxy class, allowing `shiny`
  applications to change the electrode data, set color palettes, and set
  value ranges in the same call
- Allow masks to be added to `T1`
- Added `D99v2` for monkey brain
- Export `GLTF` for `datacube2`
- Fixed `fix_electrode_color` bug
- Supported `ISO` surface generation from volume
- Added white-matter segmentation as default atlas if user has this file
- Exporting `GLTF` is wrapped with try-catch
- `fix_electrode_color` is exclusive by default
- fixed color fixing issue for naive sphere electrodes
- Changed logo message
- Using better `RAVE` logo and fixed style issues
- Changed shortcut `p` to toggling the visibility and `shift+p` to
  switching surface types
- Added logo to control panel to advertise the project
- Added export `GLTF` binary format
- Separate `3D` and `2D` canvas;
- Converts `*h.pial.gii` to `FreeSurfer` format when the files are
  missing
- Allow electrode depth test to be disabled (always-depth) on contact
  and/or outlines
- Fixing the vertex shader output not read by fragment shader issue
- Drop-in feature support color-map for volume and surfaces
- Added contact order to display when electrode is clicked
- Added `DIXI` (`AM`, `BM`, `CM`) electrode specifications

## threeBrain 1.1.0

### Major Changes

- `threejs` engine is upgraded to `v160`; added support for `NIfTI` and
  `GIfTI` images
- Allowed data to be embedded with viewer as `dataURI`. This results in
  a truly standalone viewer: no extra engine required, only web-browser
  is needed.
- Added electrode geometry prototype, allowing users to see the
  electrode rather than using spheres, useful for electrodes with super
  micro contacts or electrodes with segmented contact like `DBS`
- Added support for showing (cortical or sub-cortical) `ROI` surfaces
- Implemented drag-and-drop feature to drop arbitrary volume (`nii,mgz`)
  or surface (`fs,gii`) files to the viewer. The surface coordinate
  system is inferred from file name following `BIDS` convention. The
  surface color can be set via a color-map (`csv`) or in the file name
- Implemented slice (in side viewer) overlay
- Users can control side camera `frustums` (near and far) separately
- Implemented worker system so the viewer can run truly parallel code in
  the background
- Added `snap-to-electrode` and `line-of-sight` mode in addition to
  canonical anatomical slices.
  - Under `line-of-sight` mode, the underlay image will be sliced
    dynamically with a plane orthogonal to the line of sight; two other
    (orthogonal) planes parallel to the line of sight
  - Under `snap-to-electrode`, the volume slices will be snapped to
    electrode direction (only available when electrode prototype is used
    and electrode direction defined). The other two planes will
    dynamically slice the `MRI`
- Users can localize an electrode probe by clicking on the target
  location, then entry location
- Added an option to add `QR` code to the viewer, allowing people to
  link to the publication
- Loading progress is more informative now
- Implemented `plot_slices` to allow plotting `MRI` slices for each
  contact in canonical order
- Users can set default colors to electrodes via
  `brain$electrodes$fix_electrode_color`
- Users can override underlay images by placing `rave_slices.nii[.gz]`
  under the `mri/` in `FreeSurfer` folder
- File/Data loaders use `JavaScript` workers now (can be disabled with
  `enable_cache=TRUE`)
- Added mesh clipping to see depth electrodes without compromising color
- Implemented volume clipping
- Added new mode for `ACPC` alignment
- Added `target` flag so objects can be rendered differently on main
  canvas versus side canvas

### Minor changes

- Electrode prototype names follow `type-company-version.json` format
- Added compass object to side cameras when slice mode is not canonical
- Remove `UV` mapping on sphere electrodes
- Added model up direction to electrodes to assist calculating Euler
  axis and angles
- Volume, atlas threshold is asynchronous now
- Changed default values of some controller
- Added `broadcast()` to more controllers;
- Atlas key number is displayed so users no longer need to search for
  look-up table
- Added debug flag with keyboard shortcuts
- Viewer finally compiles with `quarto/rmarkdown`
- Implemented functions to create `sEEG` electrodes
- Slices does not write to depth buffer when rendered in side canvas, so
  electrode contacts are not blocked
- Allowed anchor to be fixed when localizing with electrode prototype
- Using `instancedMesh` to render actual electrode spheres when
  prototype is used and users choose to see the actual contact locations
- Implemented `mapToTemplate` for electrode prototypes
- `Pial` surface does not write to depth buffer when it’s super
  transparent
- Added drivers to set object transform matrix
- Adjust the implementation of background color and `arcball` radius
- Removed composer effects, using `shaders` to render electrode outline
- Trackball uses longer side of the canvas instead of shorter side as
  radius
- Added electrode visibility mode: use `threshold-only` to show contacts
  that pass threshold even no display value is given
- Overlay brightness can be adjusted via controller
- Adjusted title position
- Updated `CITATION`
- New color map is used for electrodes to be consistent with `RAVE`
  color
- Allow adding additional geometries in `brain$plot`
- Improved spacing for interpolation and extrapolation (electrode
  localization); removed old interpolation logic; added `distanceRatio`
  to prevent large shift (auto adjust)
- Electrodes are opaque on main but transparent on side canvas
- Using `pial` surface center as trackball center
- Dithering the `datacube2` to make rendering more natural on main
  canvas
- By default set `MRI` slices visible when surfaces are missing
- Drag & drop file names is sanitized to avoid displaying issues
- Electrode contacts (`instancedMesh`) are now click-able
- `dispose` is cleaner now, it also fires events
- Added `makeClickable` and `removeClickable` to replace previous
  `add_clickable` function
- Renamed `register_object` to `registerToMap`
- Better ways to sanitize `datacube`
- Improved `datacube` overlay texture, including using `clamp-to-border`
  instead `clamp-to-edge`
- Ray-casting electrode prototypes with `instancedMesh` now works under
  `contact-only` mode
- Show electrode prototype with contacts by default
- Added color modes for uploaded images
- removed `normalize` method (replaced by `getNormalizedImage`) from
  `NiftiImage` and `MGHImage`
- Using script to generate change log automatically from Git commits
- Scrolling on side canvas is faster now
- Allowed prototype contact colors to be fixed
- Prototype control points displays channel information (provided
  control points are channels) Added color (`randomColor`,
  `testColorString`) and file-name utility functions
- Soft removed `addColorCoat` and using `ElectrodeMaterial`, this
  results in massive code improvement in electrode instance
- Allow to set default electrode colors if a contact is not rendered
  with values nor fixed color
- Scrolling on side canvas is faster now
- Color look-up table can be set with arbitrary single color (in
  `HexString`, indicating that all values should be rendered with such
  color; Drag & Drop volumes can change to single colors
- Remembers the state when switching volumes (`datacube2`)

### Bug fixes

- Fixed `NamedLut` color error when a value range is zero
- Prototype electrode click information displays the channel number
- Fixed `RShinyDriver` issue when object does not have construction
  parameters (using `getThreeBrainInstance` instead)
- Avoid rendering volume data to sub-cortical `ROI`
- Fixed UV issues in electrode geometry prototypes
- Fixed a bug when slice instance is missing but controller tries to set
  overlay
- `JavaScript` map is hidden when compiled so browsers will not complain
  about missing maps
- Significantly reduced the chances of viewer crash under R shiny
  applications
- Fixed a `shader` crash issue on `Windows`
- `WebGL2` is the hard requirement now; users will be notified if this
  requirement is not met
- Mouse position in the canvas is calculated every mouse down instead of
  every resizing to fix the control issues when page is scrolled in
  shiny app
- Fixed `controller.load` to handle invalid set controller request
- Fixed `textsprite` depth issues
- Fixed light under new engine
- Fixed visualization of volume cubes when using `NIfTI` files
- Fixed volume transforms when `sform` and `qform` are inconsistent in
  `NIfTI`
- Fixed a bug in interpolation with spacing
- fixed incorrect `ROI` label
- `as_subcortical_label` generates correct white-matter labels
- Fixed `freesurfer_lut`
- Fixed `auto-adjust` feature (electrode localization)
- Fixed `UV` mapping issue in sphere electrode geometry
- Fixed `shader` issue when transparency is set to negative (treated as
  1)
- Using `NIfTI` headers to get calculated color intensities before
  applying heuristic approach

## threeBrain 1.0.2

- Removed a `shader` loop that accidentally used dynamic variable for
  looping, which may crash on `Windows` in certain situations
- Updated `README.md`
- Composer effects are removed
- Added default color to electrodes (JavaScript) to fix the localization
  electrode color not set correctly issues
- Added `z-index` base to the side canvas layer (`div`)
- Removed additional unused parameters from material call
- Used new material type to make brain more realistic
- New background color is implemented
- `Trackball` uses width instead of height of the viewer as the
  `Arcball` radius; mouse positions is calculated whenever mouse-down
  event is triggered (allowing more accurate track-ball calculation in
  `Shiny` applications)
- Made `col2hexstr` internal function
- Added a new electrode visibility mode, allowing to show contacts with
  no values but passing the threshold
- Added `brain$electrodes$fix_electrode_color` to fix the electrode
  colors under given data names (to display `DBS` electrodes, for
  example)
- Made `controller.load` more robust against errors
- Fixed the depth issue in `TextSprite`
- Some default controller values have changed to make more sense
- Outline render effect is removed; electrode outlines are implemented
  directly in the `shader`
- Updated `three.js` to `v160` with light model improved
- Added `rave_slices.nii` to allowed `MRI` prefix in `FreeSurfer` folder
  with highest priority, such that this image will be treated as default
  volume to load in side canvas (default is still
  `brain.finalsurfs.mgz`)
- Allow `MRI` to change brightness dynamically in viewer
- Ensure that `voxels` index from zeros
- Added `brain$get_atlas_labels` to guess the atlas labels from given
  masks or atlas files
- Allowed to spatially transform electrodes to desired coordinate system
- Updated citation
- The standalone viewer does not require static server anymore:
  everything is self-contained (require `pandoc`, which comes with
  `RStudio`)
- Changed mechanism on animation color map generator (so the color is
  more accurate for discrete variables)
- Added `png` to dependence
- Added support for `AC-PC` alignment, available in `RAVE` - `YAEL`
  module
- Allow `brain` to plot with additional customized geometries
- Added `plot_slides` to plot `MRI` centered at each electrode contact
  for slide-to-slide visualization
- Added Line-of-Sight view mode for side canvas; can be enabled using
  shortcut `m` (previous shortcut to change the material type is changed
  to `shift+M`)
- Fixed `CT` in `JavaScript` when the `sform` and `qform` are different
  (have different code)
- Allowed to specify the spacing for interpolation and extrapolation for
  unequally spaced electrodes
- Added electrode outlines
- `YAEL` paper is finally out
- Fixed incorrect sub-cortical labels
- Deprecated old format (no cache is needed anymore)
- Made electrodes opaque on main but transparent in side canvas
- Let controllers check if the variable is valid before set to avoid
  invalid viewer state during initialization
- Added `get_ijk2ras` to get `Norig` and `Torig` matrix

## threeBrain 1.0.1

CRAN release: 2023-07-03

- Updated controller library to have reasonable input focus
- Allow `MRI` slices to be `NIfTI` format
- Set slices to be visible by default when the surface is not available
- Fixed transform for `datacube2`
- Fixed `qform` when reading `NIfTI` files
- Fixed `auto-refine` functions in electrode localization
- Removed clipboard auto-copy and auto-paste functions since they
  conflict with other viewers; instead users can use controllers to copy
  and paste state

## threeBrain 1.0.0 - Egypt

CRAN release: 2023-06-03

This version is a major update.

- Created
  [`threeBrain::threeBrain`](https://dipterix.org/threeBrain/reference/threeBrain.md)
  as the formal way to create brain objects
- Updated `JavaScript` engine to `v150`
- Allow getting `HTML` tags from saved widget so the widget can be used
  from `Jupyter` notebook
- Added `$render` method to remember viewer states
- Allowing set title via proxy driver
- Added citation information
- Fixed hemisphere issue in localization when electrodes are closer to
  opposite hemispheres
- Added electrode registration from anatomical slice cross-hair

## threeBrain 0.2.9

CRAN release: 2023-03-14

This version plans for a major update. Here are some highlights:

- Electrode localization can be done from original `CT` instead of
  re-sampled ones
- Completely isolate `JavaScript` engine from `R` code. The `JavaScript`
  code is available as `npm` package and is used via sub-module
- Implemented file readers directly from `JavaScript`, this allows
  reading files directly in viewer, and no cache is needed
- No home-brew version of `threejs` is required: standard `npm`
  distribution is used
- New controller `GUI` is implemented
- The viewer can be driven via `JavaScript` directly via event
  dispatchers
- Anatomical segmentation map is visible from the side panels; the
  `voxel` values are displayed when setting `crosshair`

### Detailed Changes

- Added step size in `datacube2` material uniforms
- Upgraded `threejs` to `r148`, and use `npm` distribution “three”
- Massive code re-factory (variable names, trackball controls, legacy
  classes…)
- Removed `data-GUI` and use `lil-GUI`
- Fixed compass (finally…)
- Added title to the viewer
- Reworked the whole message signal system, added
  `ThrottledEventDispatcher.js`
- Added `MouseKeyboard` class to track mouse and keyboard events,
  greatly reduced canvas burden
- Added `animParameter` object to canvas to keep track of the animation
  parameters
- reworked shiny drivers
- fixed one-voxel shift issues
- Added format support for `nii`, `mgh/mgz`, `FreeSurfer` surface,
  `FreeSurfer` node value binary formats
- Added function `threeBrain` to allow 3D viewer to run without cache
  (with fs only)
- Fixed memory leak issues in `JavaScript` code
- Geometry groups can now change its storage path
- JS is completely independent now (available on `npm` now)
- Peel event dispatcher from the canvas class so the events can be
  managed separately
- Hide time-stamps when there is no data/animation available
- Added experimental support to show labels on regular electrodes;
  currently no depth-test is turned on
- Added `GUI` support to change electrode label visibility and size
- Electrode label size adjusts along with electrode radius
- `handle_resize` now put off resizing function when detecting widget
  size is too small

### Bug fixes

- Fixing `xfm` not parsed correctly when the line starts with blank
  spaces
- Stopped rendering canvas when canvas is too small (less than 10
  pixels)

## threeBrain 0.2.7

CRAN release: 2022-10-15

### Changes

- Rewired events, allowing to drive the viewer via `JavaScript` events
- Allowed to set animation playback status
- Remove modal by default if `raveio` or `ravedash` is loaded
- Edited launch script to always use `Python3`

### Bug fixes

- Fixed installation issues (template brain) on `Windows`, avoid
  backslashes

## threeBrain 0.2.6

CRAN release: 2022-08-25

### Changes

- Allowed users to pan the camera when localizing electrodes
- Added line segment geometry type that can either display static line
  segments (such as `DTI`), or connect two electrodes dynamically
- Printing brain now uses more accurate terms
- Allowed `CT` to be either path or the actual data when calling
  localizing function

### Bug fixes

- Fixed `NifTi` orientation issues and use `sform`
- Fixed localization issue when `NifTi` transform matrix has determinant
  not equally to 1
- Fixed volume shader, resolved shift issues when panning the camera

## threeBrain 0.2.5

CRAN release: 2022-05-30

### Changes

- Surface `sync from voxels` now clamp the surface nodes
- Added `Voxel Display` controller to toggle volume display modes
- Changed shortcut `l` from `Voxel Type` to `Voxel Display`
- Volume `fragmentShader` uses non-linear function to calculate fragment
  colors combined with face normal; this will create smoother results
- `DataCube2` geometry uses `ConvexHull` instead of box/sphere to
  improve the performance
- `DataCube2` are no longer hidden when `sync from voxels` is on: users
  can use shortcuts `l` and `k` to easily control the visibility.
- `download_template_subject` can download other templates such as
  `fsaverage`, `cvs_avg35`, `bert`.

### Bug fixes

- Fixed a volume rendering issue where ray-marching directions are not
  calculated correctly
- Fixed color not set correctly when changing `Voxel Labels` while
  surface colors are `sync from voxels`

## threeBrain 0.2.4

CRAN release: 2021-12-03

This version mainly works on the electrode localization. Most changes
occur in the `JavaScript` engine.

### Changes

- Allows electrodes to be reset
- Displays electrode labels along with the electrodes
- Allows resizing electrode size on the fly
- Allows resizing the electrode labels
- Localization module has been integrated into `RAVE`
- Added line mesh to mark the distance of the electrode deviating from
  its original position. The line color changes with the distance value.

#### Improvements

- Improved localization precision
- Auto-adjusting electrodes now respects the topology
- Electrodes in the localization mode now have `LocElectrode` class
- Volume rendering and ray-casters now respects the transform matrices

## threeBrain 0.2.3

CRAN release: 2021-10-13

### Changes

- Electrode localization now has a `shiny` application

#### Improvements

- Added 3 vignettes

## threeBrain 0.2.2

### Changes

- Supported video content to display auditory visual stimuli along the
  response
- Default to closing the `default` and `volume` side folders

#### Improvements

- Fixed electrode localization interpolation issue
- Proper dispose the localized electrodes
- Fixed screenshot and video recording functions
- Renamed recording button to `Chrome`-specific

## threeBrain 0.2.1

CRAN release: 2021-08-03

### Changes

- Finally, electrode localization is added!
- Added `TextTexture` in the internal code to display text `Sprite`
  easily
- Can download electrodes as `csv`

## threeBrain 0.2.0

CRAN release: 2021-07-27

### Changes

- More efficient volume rendering with transparency
- Added shader functions to surface instances, allowing color rendering
  from volume, electrodes, or vertices (major change)
- Added color-map generator for surface and volume data
- Added method to generate data cube (volume) from `MNI305` coordinates
- Optimized loading procedure
- Removed `crayon`, `base64enc`, `htmltools`, `pryr` from dependence

#### Improvements

- Bumped `threejs` version to `v131dev`
- Fixed surface transparency losing fragments issue
- Added loaders to shiny applications to avoid performance issues on old
  computers
- Fixed electrodes not selected on mouse click-down (on `Firefox`)

## threeBrain 0.1.9

CRAN release: 2021-01-10

### Changes

- Added backend engine for volume rendering to show atlas files
- Standalone viewers now use native system tools for `Mac` and `Linux`
  (On `Windows`, it still needs `R` to be installed)

#### Improvements

- Allows super slow play speed to show animations in millisecond level
- Bumped `threejs` to a newer version and fixed compatibility issues
- Animation time range is more reasonable

## threeBrain 0.1.8

CRAN release: 2020-06-23

### Changes

- Screenshot now downloads `pdf` format

#### Improvements

- Fixed `freesurferformats` face index starting from 1 instead of 0

## threeBrain 0.1.7

CRAN release: 2020-05-12

### Changes

- Now displays `MNI305` coordinates instead of `tkRAS` coordinates
- Removed `reticulate` and related functions to support native R
  functions

#### Improvements

- Fixed `MNI305` calculation issues
- Internally calculates anterior commissure

## threeBrain 0.1.6

### Changes

- Implemented `view_ct_t1` to view `CT` aligned to `T1` images
- Updated document on how to generate `FreeSurfer` brain
- Removed dependency to `nibabel` and use native R packages
- Re-designed legends, added options to show, hide display information
- Added screenshot to download as image

#### Improvements

- Added hints for keyboard shortcuts

## threeBrain 0.1.5

CRAN release: 2020-01-20

### Changes

- Import `FreeSurfer` and `SUMA` files `sulc`
- Control element update
- Added `brain_proxy` to control in shiny element
- Separated display and threshold data
- `FreeMesh` material can be switched between `MeshPhongMaterial` and
  `MeshLambertMaterial`

#### Improvements

- UI will blur focus when clicking on canvas
- Allow customizing widgets `background`, `cex` (font magnification),
  `timestamp` (display time)
- Allow `controllers` (list) to override control UI
- Added preset `syncviewers` (`threejs_brain(control_presets = ...)`) to
  synchronize multiple viewers in shiny environment

## threeBrain 0.1.4

CRAN release: 2019-10-18

### Changes

- Implemented a new mesh type - volume rendering using ray marching
- Added alternative methods to read `.nii` files, `nibabel` is now
  optional
- Customized color palettes and value range for better visualizations
  with outliers
- Only requires `T1.mgz` or `brainmask` of `brain.finalsurf` is not
  found. This allows users only run `FreeSurfer` to the first stage,
  which only takes around 8 to 10 minutes instead of 6 hours.
- Fully compatible with `htmlwidgets` in `shiny` mode. When calling
  `threejsBrainOutput` under
  [`shiny::renderUI`](https://rdrr.io/pkg/shiny/man/renderUI.html), the
  `DOM` element might get reset by `shiny`, causing a new 3D viewer
  created. This might consume more resource, causing memory leaks and
  even conflict context renderings. Also event listeners couldn’t reset
  correctly. A cache is created and now is reusing the canvas.

#### Improvements

- More flexible directory requirement
- Added dispose function to canvas so that memory gets cleared correctly
- Renderer optimization and memory optimization

#### Bug Fixes

- Fixed keyboard listeners locking the keys
- Fixed huge memory leaks due to `threejs` not garbage collecting
  geometries and textures

## threeBrain 0.1.3

CRAN release: 2019-09-10

### Changes

- File structure change: now directly read in from `FreeSurfer` folder
- Added readers for `.mgz`, `.m3z` files
- Added coordinate system to align volume with surface data
- Implemented side-viewers, added three side cameras at XYZ axis
- Can now read, export electrodes as csv file
- Re-write brain generating function
- Can display/switch multiple value types
- Added transparency to surfaces
- Implemented experimental electrode localization
- Automatically determine color type (continuous or discrete) and value
  range

#### Improvements

- Shortcuts available at
  [here](https://github.com/dipterix/threeBrain/blob/master/shortcuts.md)
- Optimized electrode value settings

## threeBrain 0.1.2

CRAN release: 2019-06-28

### Changes

- Re-draw canvas on a 2D context to make customized overlay directly on
  canvas.
- Implemented continuous and discrete legends to replace D3.
- Added support to set main camera position and initial zoom level.
- Added 3D scatter plot and examples.
- Use hybrid render mode when animation not required to save battery
  usage.
- Improved color palette calculation.
- Support customized title.

#### Improvements

- Support customized datapath when saving widgets.
- Added instructions on how to embed widgets into websites without R.

## threeBrain 0.1.1

- Implemented three types of geometries: plane, sphere and free. A free
  geometry takes arbitrary geometry vertices and faces to form a 3D mesh
  object.
- Added animation to sphere object.
- Replaced old JavaScript with npx driven modules.
- Implemented D3 side-widget

## threeBrain 0.1.0

- Initial private beta release!
