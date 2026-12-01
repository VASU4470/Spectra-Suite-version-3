<p align="center">
  <img src="spectrasuite_logo.svg" alt="SpectraSuite logo" width="110">
</p>

<h1 align="center">SpectraSuite</h1>

<p align="center">
  Free, offline desktop app for plotting and analysing spectroscopy data<br>
  FT-IR · XRD · UV-Vis · Raman · XPS · LIBS · 2D/3D plots · image-to-data
</p>

<p align="center">
  <a href="https://github.com/VASU4470/Spectra-Suite-version-3/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/VASU4470/Spectra-Suite-version-3?sort=semver"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-blue"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS-lightgrey">
  <img alt="Offline" src="https://img.shields.io/badge/works-offline-brightgreen">
</p>

![SpectraSuite FT-IR workspace](docs/images/ftir-workspace.png)

*FT-IR workspace showing a synthetic example spectrum. Your data never leaves your computer.*

## Download

Get the installer for your system from the
[latest release](https://github.com/VASU4470/Spectra-Suite-version-3/releases/latest).
Python, Git and pip are **not** needed.

| Your computer | Download this file | First install |
| --- | --- | --- |
| Windows 10/11 (64-bit) | `SpectraSuite-<version>-windows-x64-unsigned-setup.exe` | Run the setup |
| Mac with Apple Silicon (M1 or later) | `SpectraSuite-<version>-macos-arm64-unsigned.dmg` | Open the image, drag SpectraSuite to Applications |
| Mac with Intel processor | `SpectraSuite-<version>-macos-x86_64-unsigned.dmg` | Open the image, drag SpectraSuite to Applications |

The `.pkg` files on the release page are update packages for Macs that already
have SpectraSuite; you do not need them for a first install. Checksums
(`SHA256SUMS-*.txt`) are attached so you can verify a download.

### Installing unsigned builds

The installers are not yet signed with a publisher certificate, so your
operating system will show a warning the first time. This is expected.

- **Windows:** if SmartScreen says "Windows protected your PC", click
  **More info → Run anyway**.
- **macOS:** if macOS says the app cannot be opened, **right-click** (or
  Control-click) SpectraSuite in Applications, choose **Open**, then confirm.
  If that option is missing, open **System Settings → Privacy & Security**
  and choose **Open Anyway** for SpectraSuite.

Do not turn off your system security settings. If you prefer, you can
[run from source](#run-from-source) instead.

## What it does

- **Spectroscopy workspaces** (FT-IR, XRD, UV-Vis, Raman) with peak detection,
  smoothing, baselines, derivatives, overlays and stacked plots
- **Preview workspaces** for XPS, LIBS and fluid-dynamics data
- **General 2D and 3D plotters** with editable tables and calculated columns
- **Image to data**: digitize points from a published graph image
- **Publication export**: PDF, SVG, PNG, JPEG and TIFF at journal sizes,
  batch export and PDF reports
- **Offline and private**: no account, no data upload; update checks can be
  switched off ([details](#updates-and-privacy))

<p align="center">
  <img src="docs/images/home.png" alt="SpectraSuite home screen" width="48%">
  <img src="docs/images/xrd-workspace.png" alt="SpectraSuite XRD workspace" width="48%">
</p>

## Citing SpectraSuite

If SpectraSuite helps your work, please cite it. GitHub's **Cite this
repository** button (right-hand sidebar) provides the reference from
[CITATION.cff](CITATION.cff).

## Feature details

Some sections below were written for earlier versions and describe the
features in more depth; the release notes in [CHANGELOG.md](CHANGELOG.md)
list what changed in each version.

## Export center and workspace previews

**Save figure** is available in the spectroscopy File menu and Export inspector,
and through **Export graph** in the general and fluid plotters. Choose PDF/SVG
for vector output or PNG/JPEG/TIFF for raster output. Set width/height in mm,
DPI, transparency, and optional tight cropping. A live preview updates before
saving. Publication-size presets include 85 mm single-column, 120 mm intermediate,
180 mm double-column, and A4 dimensions; custom presets can be named and saved.
These are convenient starting sizes: check the target journal's requirements.
Cropping off preserves the specified canvas size; cropping on changes the final
dimensions. The live figure size and axes layout are restored after export.
Failed rendering preserves existing files.

**Batch / PDF report…** in the Save figure dialog, or spectroscopy's **Export
data / results bundle**, opens a dataset selection list. Export any checked
spectra, selected 2D series, 3D layers, or fluid fields as individual figures,
CSV data, and/or a multi-page PDF report. Each new export folder also contains
stored results, processing/settings JSON, and a file manifest. The whole bundle
is published only after every requested output succeeds.

**Preview complete PDF report** provides a page selector for the actual report.
A4 report pages contain vector figures fitted to the page, followed by all
stored results and processing settings, with automatic pagination. Reports do
not run new analyses. They include saved peak positions, areas, XRD size
summaries and Gaussian fit parameters; CSV export also retains fitted curves.
Advanced UV-Vis and Raman analysis dialogs retain their separate CSV exports.
Per-dataset figures retain stored analysis markers;
freehand workspace drawings are included when saving the current figure.
**Save workspace session** saves editable spectroscopy data and settings as JSON.

- **XPS preview:** import text/CSV/Excel binding-energy spectra in eV; decreasing
  binding-energy axis; manual/automatic upward peak selection; overlays, areas,
  generic baseline tools, annotations, figure export and session reopening.
  Smoothing starts off. No VAMAS parser, charge referencing, Shirley/Tougaard
  background, constrained chemical-state fitting or atomic quantification yet.
- **LIBS preview:** wavelength in nm versus intensity; raw signal by default;
  peak selection (three-decimal wavelength labels), manual baseline, reference
  subtraction, overlays/stacking, areas, export and session reopening. It does
  not infer elements, concentrations, electron density or plasma temperature.
  A future line-reference workflow should retain wavelength medium (air/vacuum),
  tolerance, ion stage and data provenance; NIST ASD is a reference candidate:
  https://physics.nist.gov/PhysRefData/ASD/lines_form.html
- **Fluid preview:** opens in the same shell. Supports a single ASCII Tecplot
  POINT zone with X/Y as the first two columns and K=1. Cartesian coordinates
  reconstruct either point ordering; ordered curvilinear data uses I-fast
  ordering. Shifted-grid subtraction requires rectilinear grids. Binary,
  BLOCK-packed, multi-zone and volume files are not supported. Import a 2D
  slice for volume results. Plot rendering is tested with synthetic fields;
  real instrument/solver examples are still needed.
- **Raman:** intensity ratios require two distinct detected bands within a
  configurable tolerance (default 10 cm⁻¹). The reported local FWHM area is
  explicitly not the full integrated band area. Duplicate shift coordinates
  are rejected rather than measured ambiguously.

Frozen builds now export PDF, SVG, PNG, JPEG and TIFF during `--smoke-test`,
including after installation, to catch missing dynamically loaded renderers.
The same check generates a report, renders its PDF preview, opens the image
digitizer, and imports a small synthetic LIBS ZIP.

### Drag and drop, and image-to-data

All enabled plotting workspaces accept supported local files dropped onto their
canvas, table, or import page. A dropped folder is searched recursively for
supported files. Existing file pickers remain available.

| Workspace | Data drop support | Digitized image use |
| --- | --- | --- |
| FT-IR, XRD, UV-Vis, Raman, XPS | Text/CSV/Excel spectra | Add an approximate reference spectrum |
| LIBS | Text/CSV/Excel spectra, folders and ZIP archives | Add an approximate reference spectrum |
| General 2D | Numeric tables | New curve or comparison on the current X grid |
| General 3D | Supported numeric/XYZ tables | XY reference curve on a user-specified constant Z plane |
| Fluid Dynamics preview | Supported ASCII Tecplot fields | Comparison against an X/Y line profile |

Multi-X/Multi-Y also uses the shared importer internally, but its Home tile
remains marked Coming soon.

**Image to data…** is one shared digitizer accessible from Home, the File menu,
and plotter toolbars. Paste a clipboard image with Ctrl/Cmd+V, drop an image,
or open PNG/JPEG/TIFF/BMP/WebP. Normal text/table paste remains available.

1. Click three calibration points: the axis origin corner `(X0, Y0)`, a point
   along X at `(X1, Y0)`, and a point along Y at `(X0, Y1)`.
2. Enter their numeric axis values, labels and units; enable logarithmic axes
   where appropriate. Reversed and rotated axes are supported.
3. Click curve points manually or sample a curve's color and trace its largest
   connected segment. Review the red markers and adjust with undo/manual points.
4. Use the data in the current workspace or export CSV plus calibration JSON.

Digitized values are approximate. Their metadata records image source/hash,
calibration, tracing method and pixel points. Imported image spectra start with
smoothing, baseline correction and automatic edge cleaning disabled. Existing
spectra waiting in import review remain available when adding an image curve.
For 2D comparisons, the user explicitly chooses interpolation onto the current
X grid; no values are extrapolated, and original digitized points are retained.
Check that units match before comparing.

This feature handles flat XY graphs. It does not infer axis values, identify
elements, reconstruct 3D surfaces, or recover a numerical field from a contour
image. Dashed, overlapping, low-resolution or same-color curves may need manual
points; perspective photographs need correction before digitizing.

### LIBS ZIP and folder import

Open **LIBS → Choose files** and select a ZIP, or use **+ Folder** to scan its
subfolders. Supported ZIP members are TXT, CSV, TSV, DAT, XY and ASC text files.
ZIP imports stay on the selection page, including archives with one spectrum.
Each entry shows its filename, actual wavelength range and number of points.

Click an entry to preview its raw signal; check the spectra you want to plot.
Filter by filename or folder, use **Select visible** to check the filtered list,
or **Clear selection** to uncheck everything. Filtering preserves checked files,
including files hidden by the filter; the status shows the total selection.
One selected spectrum opens individually. For several spectra, choose Overlay,
Vertical stack or Grid subplots. **Add files** also supports ZIPs and previews.

The supplied headerless format with three numeric columns and a middle column
of constant `1` is read as wavelength (column 1) and intensity (column 3),
specifically in LIBS. Two-column spectra and named shared-X tables retain their
usual interpretation. No model training is required. The reader does not infer
element identities or assign an air spectrum as a background automatically.

Archives are read without extraction. Unsupported and hidden entries are
ignored; malformed spectra are reported while valid spectra remain available.
Limits are 5,000 archive entries, 16 MiB per text file, and 256 MiB of supported
uncompressed archive content. Saved sessions retain the source ZIP/member path
and the selected numeric data, so they reopen without the original ZIP.

## Single-window workflow

The development interface uses one persistent project window. Home, file
import, plots, editable tables, and analysis documents no longer open as a
sequence of separate application windows. A single detected spectrum opens
immediately. When a file contains several sheets or Y columns, selection stays
inside an Import tab before the chosen series opens.

Import uses a compact left column for drag/drop and the selected-file list,
with plot preparation and dataset selection on the right. A fixed footer keeps
the **Open analysis** action visible even on shorter laptop screens.

Open analyses remain available as document tabs. Closing an analysis returns
to another open document or to Home instead of closing the application. The
spectroscopy workspace uses a left project/data navigator, a full-height centre
Plot/Data Table area, and one collapsible right sidebar containing Inspector,
Results, and History tabs.

## Spectroscopy workspaces

FT-IR, XRD, UV-Vis, and Raman share a consistent plotting workspace with:

- Individual, overlay, vertical-stack, and grid layouts
- Multi-file and multi-column CSV/Excel dataset discovery
- Noise-adaptive automatic peak detection and manual peak selection
- Smoothing, normalization, derivatives, reference subtraction, and baselines
- Editable legends, line styles, axes, annotations, and plot order
- PNG, JPEG, TIFF, SVG, and PDF graph export
- Processed-data and analysis-report export
- Saved JSON sessions
- Standard File, Edit, History, View, Analysis, Account, and Help menus
- Compact analysis-mode icons with hover descriptions

Version 3.1 added an editable spectroscopy spreadsheet; the development
interface now presents it as a full-height **Data Table** tab beside **Plot**.
Columns are visibly assigned as `[X]`, `[Y]`, or `[Ignore]`. Users can edit
cells, copy/paste from a spreadsheet, insert or delete rows and columns, rename
columns, change column roles, and rebuild the plot from the edited table.
Shared-X/multiple-Y data can be plotted as an overlay, stack, or grid.

### Calculated columns

The calculated-column tool uses a restricted formula language and never runs
arbitrary Python. Columns are referenced as `C1`, `C2`, and so on. Examples:

```text
C2 + C3
C2 - C3
C2 * 5
normalize(C2)
baseline(C2)
smooth(C2, 11)
```

Supported functions include `abs`, `sqrt`, `log`, `log10`, `exp`, `clip`,
`normalize`, `zscore`, `smooth`, and `baseline`. UV-Vis formulas also include
`transmittance(C2)`, `absorbance(C2)`, and `km(C2)`. `km` expects reflectance as
a fraction; use `km(C2 / 100)` when the source column is percent reflectance.

## UV-Vis calculations

The main UV-Vis workspace provides explicit, reversible display transforms:

- Absorbance → percent transmittance: `%T = 100 × 10⁻ᴬ`
- Percent transmittance → absorbance: `A = −log₁₀(%T / 100)`

Kubelka-Munk is presented separately because it is a diffuse-reflectance
transformation, not an absorbance/transmittance conversion:

- Reflectance fraction or percent → `F(R) = (1 − R)² / (2R)`

Every transform starts from the imported raw values, so returning to
**Original / as imported** restores the original signal.

The advanced UV-Vis dialog supports wavelength/energy conversion, four Tauc
transition models, explicit fit ranges, band-gap intercepts and uncertainty,
Urbach-energy fitting, optional pre-edge baseline correction, and Kubelka-Munk
analysis for reflectance. Fit ranges and R² values are shown because these
models depend on the material and measurement assumptions and require
researcher review.

## General plotting

The General 2D Plotter imports or creates editable tables, maps one X/category
column to multiple Y columns, and produces line, scatter, grouped bar, area,
step, pie, histogram, and box plots. The General 3D Plotter supports scattered
XYZ data, structured surfaces, wireframes, contours, vector fields, multiple
layers, and ASCII Tecplot POINT (`.plt`) grids. Both workspaces also support the
restricted calculated-column formulas described above.

## Updates and privacy

SpectraSuite checks the public GitHub Releases API at most once per 24 hours and
shows a non-blocking banner inside the project window when a newer version is
available. The check is asynchronous, fails quietly without internet, and can
be disabled from **Help → Automatically check for updates** or the unified
**Account → Privacy & update preferences** dialog. It does not send an
installation identifier or scientific data. A temporary offline failure is
retried quietly while the application remains open. See [PRIVACY.md](PRIVACY.md).

The **Account** menu reports **Community edition · Offline-ready** and offers
an optional **Get update emails** link. That command opens the public
SpectraSuite Brevo subscription form in the system browser; the application
does not receive or store the submitted address. No account or license key is
required and no installation identifier is collected. The menu also provides
a privacy/preferences dialog and a stable interface location for optional
sign-in or signed offline licenses if a commercial edition is introduced later.

## Installers and releases

Windows setup and Apple Silicon/Intel Mac disk images are built by the
**Installer candidates** workflow and published by the main-branch publication
workflow only after every Windows and Mac test and installer job passes for the
same commit. Installers bundle Python and all dependencies, include checksums,
and are startup-tested after installation. Windows and Mac builds are not
publisher-signed or notarized yet. See [release preparation](packaging/RELEASE.md)
for download formats and remaining release gates. Download from
[GitHub Releases](https://github.com/VASU4470/Spectra-Suite-version-3/releases/latest).

## Run from source

Use Python 3.11 or 3.12 in a virtual environment:

```bash
python -m pip install -r requirements.txt
python launcher.py
```

Update an existing Git clone with:

```bash
git fetch origin
git switch main
git pull --ff-only
python -m pip install -r requirements.txt
python launcher.py
```

In VS Code, select the virtual-environment interpreter and press F5. Choose
**SpectraSuite — desktop application** to launch `launcher.py`, regardless of
which source file is open. Confirm the version in the window title and **Image to data…** on Home. Close any earlier running app before testing.

The GitHub Actions workflow compiles and lints the project, runs numerical and
off-screen PySide6 tests, validates image/PDF export, builds the PyInstaller
application, and starts the packaged result on Windows and macOS.

## License

SpectraSuite is distributed under the [MIT License](LICENSE). Installers are
not yet signed with a publisher certificate; see
[Installing unsigned builds](#installing-unsigned-builds).
