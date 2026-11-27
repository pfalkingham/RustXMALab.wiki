This page says how to get RustXMALab, start it and open a project, and gives the six steps of a normal piece of work with a link to where each is explained.

## Getting the program

Ready-made programs are made by the project's automatic builds on GitHub: their downloads are attached to each build on the repository's Actions page (you need to be signed in to GitHub), and released versions go on the Releases page, [https://github.com/pfalkingham/RustXMALab/releases](https://github.com/pfalkingham/RustXMALab/releases). Each download holds two programs: **rustxmalab**, the window program described in this manual, and **xma**, a command-line program for the same projects (see [Command-Line Program xma](Command-Line-Program-xma)).

The project's automatic builds make three downloads:

| System | Download | Tried? |
|---|---|---|
| Linux, 64-bit PC (x86_64) | an AppImage (one file to run), a `.deb` for Ubuntu and Debian, or a `.tar.gz` archive with `rustxmalab`, `xma` and a menu entry | the archive yes, on the developer's machine |
| Windows, 64-bit PC | a setup program (`...-windows-setup.exe`), or a `.zip` with `rustxmalab.exe` and `xma.exe` | **not yet tried** |
| macOS, Apple Silicon (M1 and later), macOS 11 or later | a disk image (`.dmg`) with the RustXMALab app, or a `.tar.gz` with `rustxmalab` and `xma` | **not yet tried** |

Nothing has been run on Windows or macOS so far, so treat those two as untested. If you try one, please say how it went (see [Reporting Faults](Reporting-Faults)). You can also build the program yourself: see [Building from Source](Building-from-Source).

Nothing else needs to be installed for the program to run. Things to know:

- **Linux**: the AppImage is a single file: make it executable (in its Properties, or `chmod +x` in a terminal) and open it. It needs FUSE 2, which some recent systems do not install by default; on Ubuntu, `sudo apt install libfuse2` adds it. On Ubuntu and Debian the `.deb` installs RustXMALab with its menu entry: `sudo apt install ./rustxmalab-<version>-x86_64-linux.deb`. Every Linux download needs a C library (glibc) of version 2.35 or later, which Ubuntu 22.04 and newer have (check with `ldd --version`), and the usual desktop libraries for the window and the graphics card, which every Linux desktop has. On an older system, building the program yourself avoids the problem.
- **Windows**: run the setup program. It installs RustXMALab into `C:\Program Files\RustXMALab`, so Windows asks for administrator rights, and adds it to the Start menu. It is not yet signed, so Windows may show "Windows protected your PC": click **More info**, then **Run anyway**. The `.zip` holds the same programs for running without installing.
- **macOS**: open the `.dmg` and drag RustXMALab into Applications. The app is not yet signed by Apple, so macOS refuses it the first time: open **System Settings › Privacy & Security**, scroll down and click **Open Anyway** beside RustXMALab. It opens normally after that. The command-line program `xma` is inside the app, at `RustXMALab.app/Contents/MacOS/xma`.
- **Videos.** Uncompressed and MJPEG AVI files, Phantom `.cine` files and image sequences (TIFF, PNG, JPEG, BMP) are read by the program itself. Other videos (for example H.264 or HEVC in `.mp4`, `.mov` or `.avi`) are read through FFmpeg: install the `ffmpeg` and `ffprobe` programs with your system's package manager, or put them next to `rustxmalab`. FFmpeg is not part of the download.

### A menu entry on Linux

The Linux archive holds a menu entry, `rustxmalab.desktop`, and its picture, `rustxmalab.png`. To add RustXMALab to your desktop's application menu:

1. Copy `rustxmalab.desktop` to `~/.local/share/applications/`.
2. Copy `rustxmalab.png` to `~/.local/share/icons/hicolor/256x256/apps/`.
3. Make sure `rustxmalab` can be found: copy it to a folder on your PATH (for example `~/.local/bin`), or write its full path in the `Exec=` line of the desktop file.

RustXMALab has its own name, icon and settings, so it can be installed beside XMALab without the two getting mixed up.

## Starting it and opening a project

Start `rustxmalab` from its folder, from the menu entry, or from a terminal. At start, a **Welcome to RustXMALab** dialog appears; tick **Do not show this Dialog at startup** if you do not want to see it again (it comes back once after each new version).

![The Welcome dialog](images/dialog-welcome.png)

![The start window with no project open](images/start-window.png)
*The start window, shown while no project is open.*

With no project open, the window offers:

- **Recent Files**: the last ten projects you opened; click one to open it.
- **New dataset**: begin a new project from undistortion grid images and calibration images (see [Create a Dataset](Create-a-Dataset)).
- **New dataset with external calibration**: cameras calibrated in another program (see [Calibration from another Program](Calibration-from-another-Program)).
- **New trial without calibration**: track points in 2D only (see [New Trial without Calibration](New-Trial-without-Calibration)).
- **Open .xma file**: open a project made by RustXMALab or by XMALab 3.
- **Open .xma trial file with calibration from another xma-file**.

You can also use **File › Open dataset** (Ctrl+O on Windows and Linux, Command+O on macOS), or give the project when you start the program: `rustxmalab project.xma`.

If the project's videos or images are not where the project says, see [Troubleshooting](Troubleshooting).

## The six steps

A project goes through the same steps as in XMALab. The first two are done once for a set of camera positions; the others for each trial.

1. **Undistortion.** X-ray images are bent by the image intensifier. An image of a regular grid of holes is used to correct this. See [Undistortion of X-ray Images](Undistortion-of-X-ray-Images) (and, for light cameras, [Undistortion of Light Cameras](Undistortion-of-Light-Cameras)).
2. **Calibration.** Images of a calibration object (a cube with beads at known places) or a checkerboard tell the program where each camera stands and how it sees. See [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object).
3. **Marker tracking.** Each marker is found in each camera and followed from frame to frame; points seen by two or more cameras give 3D positions. Small round markers track best. See [Create a Trial](Create-a-Trial), then [Tracking Points](Tracking-Points) and the new [Multi-Camera Tracking](Multi-Camera-Tracking).
4. **Rigid bodies.** The markers of each bone are grouped, and the bone's position and orientation are computed in every frame. See [Rigid Bodies](Rigid-Bodies).
5. **Quality control.** Plots, reprojection errors, refinement of marker centres, filtering and precision figures show how good the result is. See [Plot Window](Plot-Window).
6. **Export.** Bone movements (rigid-body transformations) for Maya or Blender, 3D and 2D points, camera files (MayaCams 2.0) and undistorted images. See [Export](Export).

The window has one workspace for each of the first three steps; see [User Interface](User-Interface).
