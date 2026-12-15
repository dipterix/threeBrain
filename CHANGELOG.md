# NA

## Changes since last CRAN release

- `9dd6d478 (HEAD -> master, origin/master, origin/HEAD)`
  \[*`dipterix`*\]: Bumped the engine’s version and compile
- `08999329` \[*`dipterix`*\]: Added shortcuts: \* `z`/`Z` zoom out/in
  the slice panel under the pointer too \* `g`/`G` changes the crosshair
  gap
- `89207252` \[*`dipterix`*\]: Updated export settings layout
- `0f2295ad` \[*`dipterix`*\]: With no volume selected in `Voxel Type`,
  the footer of the slice panels shows the MRI intensity at the
  crosshair instead of nothing; Fixed anatomical slice viewer flickering
  issue due to numerically instable sampling at 1px resolution
- `300acd2c` \[*`dipterix`*\]: Updated how text controllers handle
  blurs; shortcuts don’t apply when text controllers are active
- `ba82b5fb` \[*`dipterix`*\]: Keyboard shortcut cheatsheet is now
  controller details; added search function; re-cimpiled hub
- `acb1bbbf` \[*`dipterix`*\]: `Insulation Opacity` (in the
  `Electrode Settings` folder) sets the opacity of a prototype
  electrode’s insulation, the shaft between its contacts.
- `a4c1c131` \[*`dipterix`*\]: Enhance output formatting in
  goodpractice-check workflow with improved visual elements and emoji
  usage for better readability
- `07413d3a` \[*`dipterix`*\]: A slice panel that is not square, such as
  a quarter of the 2x2 grid, shows the whole 256 mm field across its
  shorter side in true proportions; zooming in fills the rest of the
  panel
- `f3c6186a` \[*`dipterix`*\]: `Bookmark Settings` (in the
  `Export Settings` folder) saves control panel settings as a browser
  bookmark. It lists the settings changed since the viewer loaded: tick
  the ones to keep (a box on each folder ticks all of its settings), and
  the camera view if wanted, then drag the link to the bookmarks bar or
  copy it into a new bookmark. Clicking the bookmark on a `threeBrain`
  viewer, for any subject, applies them again. Values that viewer does
  not offer, such as a surface type the subject does not have, are
  skipped
- `42066425` \[*`dipterix`*\]: Update shortcuts documentation to include
  new key bindings and improve organization
- `de3220f0` \[*`dipterix`*\]: Bump version to 1.3.0.80 in DESCRIPTION
  file
- `cc71e4f3` \[*`dipterix`*\]: Refactor code structure for improved
  readability and maintainability
- `32f77b64` \[*`dipterix`*\]: Enhance control panel shortcuts and
  update documentation for view layouts
- `9f4f4d4b` \[*`dipterix`*\]: Refactor streamline handling to support
  multiple folders and improve colormap integration
- `834ebf09` \[*`dipterix`*\]: Enhance UI and improve interaction
  responsiveness
- `46173391` \[*`dipterix`*\]: Enhance save_brain function to include
  controllers and main_camera parameters
- `15249ad0` \[*`dipterix`*\]: Add new sEEG prototype for
  BF08R-SP05X-000 with 8 contacts and updated specifications
- `ac6611e0` \[*`dipterix`*\]: Add new sEEG prototype for
  BF09R-SP61X-0BB with 9 contacts and updated specifications
- `d93d0646` \[*`dipterix`*\]: A dropped streamline file (`trk`, `tck`,
  `tt`) no longer also shows up under `Configure ROI Surfaces`
- `ad8a4793` \[*`dipterix`*\]: Add radius controls for electrode
  animation with variable mapping and parsing
- `5456312b` \[*`dipterix`*\]: Enhance drop_file functionality to
  support larger files and add detailed descriptions for file types and
  usage in MCP server documentation
- `7cf3fc78` \[*`dipterix`*\]: Add VolumePass class for ray-marched
  volume rendering with depth support: removes MSAA for `datacube2`,
  which is sampled per sub-pixel on safari 27
- `ba524c71` \[*`dipterix`*\]: Enhance electrode activity graph and line
  graph view to support multi-contact readings
- `e47b6b18` \[*`dipterix`*\]: Dropping an electrode value table that
  has a `Time` column for a variable that is already loaded (for example
  the values again after the coordinates, or edited values after a
  `_colormap.csv` file) now updates the electrodes. It used to fail
  silently and keep the previous values; Fixed a flickering issue
- `4b11a911` \[*`dipterix`*\]: Enhance WebSocketDriver to manage
  connection lifecycle with page visibility events
- `fd435ed1` \[*`dipterix`*\]: Add skill.md to notify-rave-agents
  workflow paths
- `e41ac9e2` \[*`dipterix`*\]: Add remote passkey option to
  threejs_brain and implement viewer hub functions
- `c5a906e1` \[*`dipterix`*\]: Add .superpowers to .gitignore and
  .Rbuildignore
- `2a4435e4` \[*`dipterix`*\]: Added `MCP` server to the hub, and
  examples for `WebSocket`
- `e0fd33f2` \[*`dipterix`*\]: Added `WebSocket` driver
- `2b6d8526` \[*`dipterix`*\]: Bump version to 1.3.0.68 in DESCRIPTION
  file
- `9825f3d6` \[*`dipterix`*\]: Electrode colors follow data sent right
  after the viewer loads (upgraded three to `r186`)
- `de794cbc` \[*`dipterix`*\]: Allow oversized NIfTI files
- `e7c7e8c3` \[*`dipterix`*\]: Enhance generate_subcortical_surface
  function with additional parameters for smoothing and thresholding
- `de783067` \[*`dipterix`*\]: Enhance capture request handling to
  include canvas data in views for screenshot functionality
- `893f670b` \[*`dipterix`*\]: Implement capture request handling in
  ViewerCanvas for image export
- `b91ca1fe` \[*`dipterix`*\]: Allowed crosshairs to snap to the nearest
  electrode via keyboard shortcut “backquote”
- `af63cdab` \[*`dipterix`*\]: Improved shiny proxy with bug fixes
- `e0942e1b` \[*`dipterix`*\]: Added view-layout options; fixed slicer’s
  texture offset; improved atlas label accuracy
- `23920244` \[*`dipterix`*\]: Fixed controller width for buttons; Fixed
  electrode color switch issues due to `r185` upgrade, that has caused
  one-frame lag preventing electrode colors to be displayed promptly
- `ac39d41c` \[*`dipterix`*\]: Surface and volume display text shows
  values before the data names
- `d0da81b5` \[*`dipterix`*\]: Changed `lil-gui` to `tweakpane` for
  better controller experience; fixed color space issues for
  `ISOsurface`
- `0a0c03fa` \[*`dipterix`*\]: Big leap: using WebGPU instead of WebGL
  now!
- `c0902d80` \[*`dipterix`*\]: Removed stray `WebGPU` imports
- `f1a161f5` \[*`dipterix`*\]: Added surface color range and map for
  pre-loaded surface values
- `23d0b77b` \[*`dipterix`*\]: Fixed some streamline reader counting
  wrong number of lines; updated ruler mode to align with focus mode on
  picking (`raycasting`) object
- `26230be1` \[*`dipterix`*\]: Worker results that transfer their
  buffers back are no longer posted a second time.
- `b1fd7355` \[*`dipterix`*\]: Upgraded `three.js` engine to `r185`;
  Replaced the deprecated `three.js` `Clock` with a single shared
  `Timer`, advanced once per frame, so all animation deltas within a
  frame come from one time base; Rebased the vendored fat-line material
  onto `r185` and gave it a private shader key so it no longer competes
  with the upstream one; Rewrote the main-camera trackball on top of the
  `three.js` `ArcballControls` class; Pointer coordinates are taken fro
  `getBoundingClientRect()` instead of the deprecated
  `window.pageXOffset`, so rotation and panning stay aligned after the
  surrounding page scrolls; Measuring the viewer while it has no layout
  (a hidden `shiny` tab, `display: none`) no longer produces a `NaN`
  camera and a permanently blank canvas; Resetting the main camera now
  discards any zoom or pan still being damped; The `wheel` listener is
  registered as non-passive, removing the Chrome console warning the
  viewer used to emit on every load
- `13958252` \[*`dipterix`*\]: Added surface threshold controllers to
  threshold mesh colors
- `766ad96c` \[*`dipterix`*\]: Streamlines can be stored in sub-folders
  and controller names for streamlines also show circuit names
- `80ea55e0` \[*`dipterix`*\]: Added annotation types to show the loaded
  annotations; added streamline types to template function
- `4e67cbc8` \[*`dipterix`*\]: Lint fix
- `de47d4a3` \[*`dipterix`*\]: Added more search paths for `add_atlas`,
  `add_annotation`, and `available_annotations`
- `3428fd91` \[*`dipterix`*\]: Added `$available_*` to list builtin
  available objects
- `5d061368` \[*`dipterix`*\]: Added class for streamline support into
  brain object
- `d8157e9f` \[*`dipterix`*\]: Fixed the previous fix
- `f6727032` \[*`dipterix`*\]: Fixed data options not updating when
  setting viewer data via proxy with `updateDisplay=false`
- `cb087245` \[*`dipterix`*\]: `proxy$set_electrode_data` converts color
  to `Hex` codes instead of passing the color names
- `140d4609` \[*`dipterix`*\]: Added a active-only mode for outlines so
  the electrode outlines are shown only when there is data
- `93dba4d0` \[*`dipterix`*\]: Fixed a bug in shiny driver that
  `override` does not propagate to the engine, causing updating
  electrode colormap failed.
- `410928bf` \[*`dipterix`*\]: Drag and drop colormap column names are
  trimmed
- `814a857d` \[*`dipterix`*\]: Fixed the previous commit, which created
  saving issues when `save_as` is not `NULL`
- `8e7154c9` \[*`dipterix`*\]: Pial envelope uses
  [`ravetools::mris_smooth`](https://dipterix.org/ravetools/reference/mris_smooth.html)
  now
- `bd925aac` \[*`dipterix`*\]: `brain$render()` now respects `par("bg")`
- `4e4072af` \[*`dipterix`*\]: Allowing electrode text decoration is be
  toggled off
- `9bd1f0d9` \[*`dipterix`*\]: Added `threeBrain_colormap` to class
  colormap; added `CHARM` look-up table; Fixed a bug that discrete color
  with highest key number never shows up.
- `0bd0e124` \[*`dipterix`*\]: Added AdTech RD16R-SP47/8/9X prototypes
- `8c0415e1` \[*`dipterix`*\]: Added documentations for exported `R6`
  classes
- `58b3bacc` \[*`dipterix`*\]: Added text decorator to allow adding text
  sprite at given locations; Added optional text fields for electrodes
- `4021fb93` \[*`dipterix`*\]: R code style fix (via `lintr`)
- `f7c86f60` \[*`dipterix`*\]: Added per-contact active/inactive
  tracking for `InstancedMesh` electrode contacts: inactive contacts (no
  display value or failed threshold) suppress outlines; `hide inactives`
  visibility mode discards inactive contact fragments via
  `HIDE_INACTIVE_CONTACTS` shader define; replaced alpha-based inactive
  fading with `discard`; `instanceActive` per-instance buffer attribute
  drives all inactive logic; added `setHideInactives()` and
  `useInactiveAlpha()` material methods; added `guessHemisphere()` to
  infer electrode hemisphere from FreeSurfer anatomical label
- `584f2c68` \[*`dipterix`*\]: Added NeuroPixel shanks
- `5300ae5b` \[*`dipterix`*\]: Added Medtronic 3387 and 3389
- `9f650ac4` \[*`dipterix`*\]: Added DIXI 15PIX and 18PIXEL
- `9aca9098` \[*`dipterix`*\]: Added more BF??R-SP21X electrodes
- `b7eee16e` \[*`dipterix`*\]: Changed the screenshot/recording name
  date to be full-year with local timestamp
- `2d964e82` \[*`dipterix`*\]: Updated `jsPDF` version
- `05794e2e` \[*`dipterix`*\]: Improves the readability for screenshots
  and recordings (<https://github.com/orgs/rave-ieeg/discussions/145>)
- `c3d3ae9a` \[*`dipterix`*\]: Preserve canvas context to allow
  obtaining `dataURL`
- `32861939` \[*`dipterix`*\]: Improved lazy rendering so the canvas
  does not forces the `GPU` to render unless there is a need to
- `809a302a` \[*`dipterix`*\]: Add gradient texture pre-computation for
  faster normal calculation; Implement 3D Sobel filter for both
  continuous and discrete volumes; Add MatCap texture-based lighting for
  improved visual quality; Support gradient-based opacity modulation for
  continuous data; Add fast-pass empty space skipping with adaptive step
  sizing; Add `invokeWorker` method to ViewerApp for unified worker
  dispatch; Support ArrayBuffer transferables for zero-copy data
  transfer; Register `computeVolumeGradients` as worker-callable
  function; Convert colorChannels and dithering to compile-time defines;
  Add USE_GRADIENT_MAP and SINGLE_CHANNEL shader variants; Implement
  two-sided lighting with view-space normal correction
- `5f60030b` \[*`dipterix`*\]: Added read_colormap to support reading
  from RAVE (json) or itksnap format
- `ac95dca1` \[*`dipterix`*\]: Added PMT 2102-16-099 specs
- `41450e6f` \[*`dipterix`*\]: Added BF09R-SP51X-0BB specs
- `65b856e5` \[*`dipterix`*\]: Upgraded engine to `r182`; Removed `jsm`
  folder; Optimized electrode shader to calculate inversed
  `modelViewProjection` in `JavaScript` rather than vertex-shader
- `5580a157` \[*`dipterix`*\]: Added RD16R-SP03/05X (AdTech) sEEG
  prototypes
- `1f73a138` \[*`dipterix`*\]: Added prototypes for DIXI-MM08 electrodes
- `b64effe3` \[*`dipterix`*\]: Added YBA atlas colormap; added
  Behnke-Fried electrode prototypes
- `606428c2` \[*`dipterix`*\]: Added NeuroOne/Zimmer EVO electrode
  specifications
- `a03a67a0` \[*`dipterix`*\]: Mask is applied to slice overlays
- `9d1bbcb1` \[*`dipterix`*\]: Automatically download template subject
  if missing
- `a910ac51` \[*`dipterix`*\]: Use MeshBasicMaterial when rendering the
  sphere electrodes
- `9f1b04ee` \[*`dipterix`*\]: Moved JFM to senior position
- `6a288bf2` \[*`dipterix`*\]: Electrode transparency improvement; Added
  slice threshold to strip masks; volue slice masks work even the
  orientation is different
- `5f1f4312` \[*`dipterix`*\]: Bump version to trigger update
- `926d78be (origin/ravecore, ravecore)` \[*`dipterix`*\]: Added slice
  material to wrap shaders and refactored sampling method
  (super-sampling in shader rather than completely linear interp); added
  outline mode for discrete overlays; temporarily removed masks
- `02701b1c` \[*`dipterix`*\]: Using phisical materials for electrode
  prototypes
- `552cee75` \[*`dipterix`*\]: Allowed electrode prototypes to be rigid
  when mapping to template
- `04a68fed` \[*`dipterix`*\]: removed raveio from comments and using
  scanner RAS for slices
- `74c72618` \[*`dipterix`*\]: Added fsaverage in CIT168
- `39e1d289` \[*`dipterix`*\]: Fixed trk format; supported tck format
- `13e1d35f` \[*`dipterix`*\]: Suppressed rendering flags when the
  trackball is inactive, fixing the rendering policy
- `fbca73d5` \[*`dipterix`*\]: Fixed drag and drop color key length
  issue
- `2d525370` \[*`dipterix`*\]: Added radiographic view
- `43ee4c15` \[*`dipterix`*\]: Use `KDTree` to query the stream-lines
  that intersect the target volume
- `4f28d734` \[*`dipterix`*\]: Updated `BlueRed` color palette to match
  with the `ravebuiltins` color
- `24b00b58` \[*`dipterix`*\]: Removed obsolete `freesurfer_brain` and
  embrace the new universal interface `threeBrain`; added `render`
  method for template brain; `mereg_brain` also gains new argument
  `electrode_priority` to control the priority when setting electrode
  shape
- `f35f6d98` \[*`dipterix`*\]: Drag and drop is handled by file-system
  `API` or `Webkit` before fallback to naive approaches; Added support
  for `tt` format; streamline colors are fixed; using new shaders for
  streamline; better fallback for workers who don’t get new job spawned;
  Worker spawn is throttled; Added pseudo random generator; Streamlines
  have better memory management, with random shuffle; In highlight mode
  faded streamline widths can be adjusted; Added global ruler next to
  compass
- `e0355547` \[*`dipterix`*\]: Added try-catch to handle file processing
  errors to avoid stopping processing files
- `e5c88b9b` \[*`dipterix`*\]: Drag & drop file now generates consistent
  default colors and ignores the left-right keywords
- `80a90588` \[*`dipterix`*\]: Fixed drag and drop multiple files issue
- `7bf5c2ce` \[*`dipterix`*\]: Drag drop supports folders now
- `4a7aa43c` \[*`dipterix`*\]: Fixed
  <https://github.com/rave-ieeg/rave-pipelines/issues/49>; Added support
  for streamline
- `cc9ba41f` \[*`dipterix`*\]: Added support for `MXene` electrodes
- `510f3f8c` \[*`dipterix`*\]: Added Adtech-RD series
- `da5ff210` \[*`dipterix`*\]: Added interpolate without refine
- `2799e04f` \[*`dipterix`*\]: native annotation from template supports
  FreeSurfer `curv` file too
- `6048bf01` \[*`dipterix`*\]: Surface mapping is more robust even if
  the hemisphere is unset: using `MNI152` R-axis to infer the hemisphere
  instead
- `80c16686` \[*`dipterix`*\]: Added release tag
