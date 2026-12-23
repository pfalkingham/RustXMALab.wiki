This page is for people who already use XMALab 3. It says what happens to your projects, where RustXMALab gives different numbers on purpose, where the window behaves differently, what is new, what is missing and what has not been checked. It is a summary: the full list, with the evidence for each item, is in the repository's [docs/for-xmalab-users.md](https://github.com/pfalkingham/RustXMALab/blob/master/docs/for-xmalab-users.md).

## Your projects

- RustXMALab **opens XMALab 3 projects** (`.xma`) of every file version XMALab 3 opens, and recomputes them to the same numbers.
- **XMALab 3 opens projects saved by RustXMALab**, without warnings.
- A saved project also carries **the settings that change results** (triangulation method, filter options, thresholds). XMALab 3 keeps these per computer and ignores them in the file. See [Settings](Settings).
- A value that is not a number (NaN, infinite) is never written to a project; XMALab writes it and then cannot read its own file.
- Videos are referenced by path as before. When they are not where the project says, the program searches the project's folder and then asks.

## Where results differ, on purpose

On unfiltered data from an existing, tracked project, the numbers are XMALab's. The differences below are corrections of faults or deliberate improvements, and each matters only in the situation it names.

**The filter cutoff.** XMALab's Butterworth filter runs forwards and then backwards, and each pass is designed at the cutoff you enter, so the filter as applied really cuts off about 10% lower than the number entered (27.1 Hz for an entered 30 Hz at 250 frames per second). In RustXMALab **the cutoff you enter is the real (-3 dB) cutoff of the two-pass filter**. For the same number it smooths a little less, and every filtered 3D point, filtered rigid-body transformation, plot and export differs slightly. To repeat a cutoff from work done in XMALab, enter the equivalent value below (body transformations then still differ slightly, see the next paragraph), or use `xma` with `--xmalab3-compat`. At 250 frames per second:

| Cutoff entered in XMALab (Hz) | 5 | 10 | 20 | 25 | 30 | 50 |
|---|---|---|---|---|---|---|
| Same filter in RustXMALab (Hz) | 4.48 | 8.97 | 17.99 | 22.54 | 27.12 | 45.91 |

The formula is on the [Filtering](Filtering) page. When you report a cutoff from RustXMALab, say that it is the -3 dB cutoff of the zero-lag (two-pass) filter.

**Filtering a bone that turns right round.** XMALab smooths a body's rotation as three numbers that jump when the body has turned a full 360 degrees from its reference position, so its filtered transformations can be up to 180 degrees wrong there. RustXMALab smooths the rotation as a quaternion, which has no such jump, and the position at the body's centre. For every other body the filtered transformations differ slightly from XMALab's, more for a fast movement at a low cutoff. Unfiltered transformations are the same.

**Images deeper than 8 bits.** XMALab cuts every image down to 8 bits (256 grey levels) before looking for markers. RustXMALab detects, tracks and refines markers at the image's own depth (10, 12, 14 or 16 bits); thresholds are still given on the 0 to 255 scale. On made-up images this finds faint markers and copes with noise better. The corner detection method is worse at full depth on an unevenly lit background. Ordinary 8-bit images give the same results as in XMALab. This has not yet been tried on a real deep dataset.

**The rest, in short:**

| What | Difference |
|---|---|
| Marker-to-marker standard deviation (precision report, Project Overview) | 0.3% to 0.6% higher: XMALab's pooled figure was computed wrongly |
| Track selected, track all | A step changes only the points it tracked; XMALab also moved earlier points, including other markers' |
| Projects with a lens distortion model or virtual points | Rigid-body poses and errors can differ a lot: several XMALab results there were wrong |
| Undistortion grids turned about 30 degrees, or missing a bead beside the centre | The grid's orientation is found correctly; XMALab can be 5 to 15 degrees off |
| "remove outlier at border" | Outliers you toggled by hand stay off |
| Calibration | "Fix principal at image center" uses the true centre; a failed calibration is reported as failed; the same input always gives the same calibration; trials are recomputed after the calibration changes |
| Checkerboard calibration | Several faults fixed; with two or more cameras, a warning when the cameras number the board differently (click the same physical corner in every camera) |
| MayaCam 2.0 import | All eight lens coefficients are read |
| Undistort sequence, Undistorted Trial images | The right frames from H.264 and similar videos; an AVI is written; deep images written at their depth |
| Denoise Images | Strength used as entered, every frame denoised from the originals, the last frames written |
| All Trials for External | Each camera's folder holds that camera's own unfiltered images |
| XMA Portal import | Metadata replaced, not doubled; Mac archives handled |
| Rigid bodies with very many single-camera markers | The program warns instead of hanging |
| Recordings cut short by a crash | Open with every frame that was written |

If you need XMALab 3's numbers exactly, for example to continue a study analysed with it, the command-line program `xma` has `--xmalab3-compat` (see [Command-Line Program xma](Command-Line-Program-xma)). The window has no such switch.

## Where the interface differs

The layout, workspaces, panels, menus and shortcuts are XMALab 3's. The differences:

- **Undo and redo for everything** (**Edit › Undo**, **Edit › Redo**).
- **Saving**: a `*` in the title while there are unsaved changes; "Save changes?" only then; a save never destroys the old file if it fails; **recovery copies** while you work. A new dataset is unsaved until you save it.
- **Long jobs do not freeze the window**, show progress, and tracking, refinement and exports can be stopped.
- **New dataset** and **New trial** keep your open dataset until the new one exists.
- **Errors XMALab passed over are shown**, and several dialogs no longer change anything when only opened or cancelled.
- **The look is the toolkit's own**, with light and dark themes (**View › Theme**). Colours that carry meaning are kept. Colour choosers are a colour picker.
- **View › Reset layout** brings every panel back to the first-run arrangement.
- **A hidden camera is not loaded**, so stepping and playback are faster.
- **A box you are typing in keeps the arrow keys** (in XMALab they step frames even there). Press Enter, or click or drag anywhere else in the window, when you are done.
- **The program is called RustXMALab**, with its own icon, program file `rustxmalab` and settings folder, so it can be installed beside XMALab. About, Welcome and Help link to this program's repository and manual, and links open in your browser.

See [User Interface](User-Interface) for more on each.

## New: tracking with all cameras together

XMALab follows a marker in each camera separately and checks the cameras against each other only afterwards. RustXMALab adds **multi-camera tracking**, which follows each marker in 3D using all cameras at once, leaves a doubtful point empty rather than guess, and looks again for a marker it has lost. On the test recordings it finds many more of the hand-finished points than XMALab's tracking, with fewer wrong ones; it can also add wrong points where a lost marker is found again beside another marker, so look the result over. Tick **Enable multi-camera tracking** on the Marker tracking page of the Toolbox. See [Multi-Camera Tracking](Multi-Camera-Tracking).

## Gone: merge-aware tracking

XMALab 3's **Enable merge-aware tracking** is not in RustXMALab: multi-camera tracking, in the same place, replaces it. Merge-aware tracking put a point in nearly every frame through an overlap of two markers, wrong ones included, where multi-camera tracking leaves a doubtful frame empty. If you need it, track in XMALab 3; the project opens in RustXMALab afterwards.

## Not there yet

- Exports: **XROMM VR**, DLT, MayaCam version 1 and **XRayProject Matlab Format** (the last is in **File › Export** but not available in RustXMALab yet; XROMM VR is hidden from the menu, as in XMALab 3). Every other export is there.
- Builds for Windows and macOS are made but have not been tried.

## Not yet checked

Everything was checked on one computer (Linux) against XMALab 3.0.0-beta.5. Tracking, editing, undistortion and cube calibration were checked on one real dataset (a pig). **Checkerboard calibration and XMA Portal import were checked only with made-up inputs**, because no real checkerboard images or Portal downloads were available: try both on a copy of your data first. Also not yet covered by real data: more than two cameras, several calibration images per camera, calibration videos, images deeper than 8 bits, colour video, and marker overlaps other than the one in the pig trial.
