# Add a streamline (fiber tract) bundle to a brain object

Registers a streamline file so it renders in the 3D viewer. The tract
data is not read in R; only the file path is recorded, and the viewer
loads and parses the file itself. Bundles are organized into circuit
groups so that several bundles contributing to the same brain circuit
can be toggled together.

Bundles are read from the brain's streamline folders,
`brain$streamline_root`, in priority order: the folders given to
`threeBrain(streamline_root = ...)` or set with
`brain$streamline_root <- paths`, then the `'streamline'` sub-folder of
the brain's directory (`'fs/streamline'`), which always comes last;
folders missing on disk are skipped. The files directly in every folder
and in their `'default'` sub-folders form the `'default'` circuit; any
other circuit comes whole from the first folder that has it, and a
bundle found in several folders, like an entry of several
`'colormap.csv'` tables, comes from the first.

## Usage

``` r
add_streamline(brain, name, color = NA)
```

## Arguments

- brain:

  a `'threeBrain'` brain object generated from
  [`threeBrain`](https://dipterix.org/threeBrain/reference/threeBrain.md)
  or
  [`merge_brain`](https://dipterix.org/threeBrain/reference/merge_brain.md)

- name:

  one or more streamline keys, of the form `'circuit/bundle'`. The
  circuit is the top-level sub-folder of the streamline folder and the
  bundle is the file name without extension, prefixed by any further
  sub-folders it sits in; both are matched case-insensitively, and the
  spelling on disk is the one kept. A key may also glob the bundle with
  `'*'` to select a whole circuit at once. See ‘Key syntax’ below

- color:

  line color, recycled over the bundles that `name` expands to; when
  `NA` (default) each bundle is colored from the `'colormap.csv'` tables
  of the streamline folders, falling back to a color derived from the
  bundle name. See ‘Colors’

## Value

`add_streamline` returns the `brain` object, invisibly. The underlying
`brain$add_streamline` returns, invisibly, a named list of the bundles
it added, keyed by `'circuit/bundle'`. That same key names the bundle's
visibility controller in the viewer, as `'Show: circuit/bundle'`

## Details

Files are searched with the following extension priority: `tck`, `trk`,
`trk.gz`, `tt`, `tt.gz`. `VTK` formats (`vtk`, `vtp`) are not supported
by the viewer. Naming such a file directly raises an error; when
expanding a wild card they are skipped, so one stray file cannot abort a
whole circuit. Streamline coordinates are assumed to be in scanner `RAS`
space, matching the convention used when tract files are dropped onto
the viewer.

The viewer simplifies the streamlines before drawing them, keeping the
drawn line within `'Line Simplify Factor'` millimeters of the original.
Tract files are often sampled much finer than the screen can show, and
every segment costs time in each of the four views, so this is what
keeps a large set of bundles interactive. The default is 0.05, and 0
draws every point; set it from R with
`brain$plot(controllers = list("Line Simplify Factor" = 0))`. Streamline
lengths and the `'Line Selector'` distances are measured on all of the
points either way.

## Key syntax

A key names exactly one circuit, and the circuit is always the **first**
component: everything after it is the bundle, so `'motor/left/AF'` is
the bundle `'left/AF'` of circuit `'motor'`, not a circuit called
`'motor/left'`. Sub-folders are therefore a way to load part of a
circuit, not a way to create more of them, and all of `'motor'` shares
one folder in the viewer's control panel.

- `'motor/AF_left'`:

  one bundle, `'AF_left'`, in circuit `'motor'`

- `'motor/*'`:

  every bundle in circuit `'motor'`, including those in its sub-folders

- `'motor/'`:

  shorthand for `'motor/*'`

- `'motor/left/AF'`:

  one bundle stored as `'motor/left/AF.tck'` in the streamline folder,
  known as `'left/AF'` within circuit `'motor'`

- `'motor/left/*'`:

  only the `'left'` sub-folder of circuit `'motor'`, rather than the
  whole circuit

- `'motor/CST_*'`:

  bundles in `'motor'` whose name starts with `'CST_'`

- `'motor'`:

  no circuit prefix, hence `'default/motor'`: the file `'motor'` in the
  `'default'` circuit

- `'default/'`:

  the `'default'` circuit, which covers the `'default'` sub-folders plus
  the files sitting directly in the streamline folders – but not the
  other circuits' folders

`'*'` matches `'/'` as well, which is why `'motor/*'` reaches into
sub-folders. It is only allowed in the last component, though: a wild
card in a folder name, such as `'*/AF_left'` or `'motor/*/AF_left'`,
raises an error so that a misspelled circuit or sub-folder fails loudly
instead of quietly matching another one.

## Colors

A bundle takes the first color available from three sources:

1.  the `color` argument, when not `NA`;

2.  the optional tables `'colormap.csv'` in the streamline folders (the
    first folder wins an entry found in several), which use the same
    format as the drag-and-drop color table, with a `'Filename'` and a
    `'Color'` column. A `'Filename'` entry may be `'circuit/bundle'`,
    `'bundle'`, the bundle's bare file name (for a bundle stored in a
    sub-folder), or `'circuit/'` (the trailing slash marks a
    circuit-wide entry, which is how a whole circuit is painted one
    color); more specific entries win, and all comparisons ignore case
    and surrounding white spaces;

3.  otherwise a color derived from the bundle name itself, stable across
    sessions.

The derived color ignores case, punctuation and the file extension, and
folds left/right markers together, so `'CST_left.tck'`, `'CST-Right'`
and `'cst right.trk'` all render in the same color. A name whose last
six characters are hexadecimal digits spells out its own color, so a
bundle called `'CST_ff8800'` renders as `'#FF8800'`.

Every bundle declared this way is downloaded and parsed by the browser
when the viewer starts, so avoid declaring more bundles than needed.

## Examples

``` r

# Requires a FreeSurfer directory containing `streamline/motor/AF_left.trk`
if (FALSE) { # \dontrun{

brain <- threeBrain(path = "/path/to/fs", subject_code = "subject")

# circuit is "motor", bundle name is "AF_left"
add_streamline(brain, "motor/AF_left", color = "#ff8800")

# the whole `motor` circuit, alternating two colors
add_streamline(brain, "motor/*", color = c("#ff8800", "#00ccff"))

# only the `left` sub-folder of the same circuit
add_streamline(brain, "motor/left/*")

# several keys at once; colors are recycled over the resulting bundles
add_streamline(brain, c("language/", "motor/CST_*"))

# draw every point of every streamline, instead of simplifying them
brain$plot(controllers = list("Line Simplify Factor" = 0))

# bundle keys double as controller names
brain$plot(controllers = list("Show: motor/left/AF" = FALSE))

brain$streamline_types
brain$plot()

} # }
```
