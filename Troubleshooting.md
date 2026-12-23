This page lists problems you may meet with RustXMALab and what to do about each. If yours is not here, see [Reporting Faults](Reporting-Faults).

## A panel has disappeared or opened off screen

Choose **View › Reset layout** (the last item of the View menu). Every panel and the main window go back to where they were on the first run. This helps, for example, after a second monitor was unplugged while a panel was floating on it. If the window itself cannot be reached, start the program once with

    rustxmalab --reset-layout

Remember that most panels (Points, Plot, Detailed View, Display Options, Events) appear only in the **Marker tracking** workspace, and only when the project has a trial.

## The videos or images are not where the project says

A project stores the paths of its videos and image folders. When they are not there, for example because the project was moved to another computer, RustXMALab searches the project's folder and its subfolders for them, as XMALab does. If it still cannot find them, it asks you for the folder (for an image sequence) or the file (for a video). For an image sequence you can also choose **Use a video file instead...** to show that camera from one video file. Your answer is used for this session only; the project file is not changed.

The search can be switched off with **Disable searching and relinking for images when they are not found at startup** in [Settings](Settings), General page.

The simplest cure is to keep the videos in the project's folder or a folder inside it.

## A video does not open

Uncompressed and MJPEG AVI files, `.cine` files and image sequences are read by RustXMALab itself. Other videos, such as H.264 or HEVC in `.mp4`, `.mov` or `.avi`, need the programs `ffmpeg` and `ffprobe` from FFmpeg. Install FFmpeg with your system's package manager, or put the two programs in the same folder as `rustxmalab`. RustXMALab looks for them in the environment variables `XMALAB_FFMPEG` and `XMALAB_FFPROBE`, then next to `rustxmalab`, then on your PATH.

## The points are a frame off, or the image does not belong to the frame

Version 0.1.0 could show a neighbouring frame in some kinds of video. It happened after a jump: when you chose a frame, stepped back a long way, or opened a trial that starts above frame 1. The frames after the jump stayed off by the same amount until the next jump. Tracking used the same frames as the view, so the points looked right on the image but belong to a frame 1 to 3 away (near the start of some AVI files up to about 40). Two cameras could be off by different amounts, which also moves the 3D points.

To find out what a video is, run this in a terminal:

`ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,pix_fmt,has_b_frames,time_base,avg_frame_rate -show_entries format=format_name video.avi`

| `format_name` | Affected in 0.1.0 | Not affected |
|---|---|---|
| `avi`, `codec_name` `mjpeg` | | all |
| `avi`, `codec_name` `rawvideo` with `pix_fmt` `gray`, `pal8`, `bgr24` or `bgra` | | all |
| `avi`, everything else | `has_b_frames` 1 or more: all. `has_b_frames` 0: at 24, 29.97, 30, 60, 120, 240, 300 or 600 frames per second | `has_b_frames` 0 at 25, 50, 100, 125, 200, 250, 400, 500 or 1000 frames per second |
| `mpeg` (`.mpg`, `.vob`) | all | |
| `mov,mp4,...` | `time_base` is one frame (1/30 at 30 frames per second) | any finer `time_base`, which is usual |
| `matroska,webm` | above 1000 frames per second | 1000 and slower |
| `mpegts` | | all |
| `asf` (WMV) | | all |

`avg_frame_rate` is the frame rate. Other frame rates of AVI files were not tried: treat them as affected. The file's name does not decide: some programs call an MP4 file `.avi`. `.cine` files and image sequences were never affected.

If you tracked in an affected video, open the trial in a newer version and go through it: compare the points with the image at several frames, above all where you had jumped or started in the middle. Where they are off, track again. When you report it, tell us which program made the file.

**Some frames cannot be read.** A frame that is damaged in the file shows no image; the Console says so. In AVI and `.mpg` files with B-frames a few frames around it are missing as well, because it cannot be told which image belongs to which frame. The frames after them keep their numbers. One exception: in `.mpg`, `.ts` and `.mkv` files damage can remove a frame from the file's own list, and then the later frames count one or more less, and no message says so.

## The program stopped while I had unsaved work

While a project has unsaved changes, RustXMALab saves a recovery copy every 5 minutes next to the project, as `<name>.recovery.xma` (`pig.xma` gives `pig.recovery.xma`). A project that was never saved uses `untitled.recovery.xma` in the settings folder (see [Settings](Settings)).

The next time you open the project, RustXMALab lists its recovery copies, with their times, and asks which to open:

- **Open recovered version** opens the copy under the project's own name, with its changes marked as unsaved until you save. If you then choose **Don't Save**, the copy is deleted.
- **Open saved version** opens the project as last saved and keeps the copies as `<name>.recovery.old.xma`, `<name>.recovery.old-2.xma` and so on, until you delete them.

The copies of projects never saved are offered when you start the program without a project.

The recovery copy is an ordinary project file, so you can also open it directly; **Save** then asks for another name. It is removed when you save, when you close the project without unsaved changes, and when you choose **Don't Save**, except after a save that had to leave files out. The interval is set by **Autosave a recovery copy of a changed dataset every** in [Settings](Settings), General page; 0 switches it off.

A save that fails (a full disk, a folder you may not write to) leaves the previous project file as it was and says so.

## The program crashed

If RustXMALab stops because of an error in the program, it writes what happened to a file named `crash.log` in its settings folder:

| System | Folder |
|---|---|
| Linux | `~/.config/RustXMALab/` |
| macOS | `~/Library/Application Support/RustXMALab/` |
| Windows | `%APPDATA%\RustXMALab\` |

Each crash is added to the end of the file. Please send the newest entry with your fault report ([Reporting Faults](Reporting-Faults)). An error while drawing a single panel or a camera view does not end the program: the panel shows the error instead of its content.

## The Console

Messages from the program (errors, warnings, what an export wrote, and the summary at the end of a multi-camera tracking run) go to the **Console** panel. It is hidden at first. Choose **View › Output** to show it, in any workspace and with or without a project open; choose it again, or close the panel, to hide it. It opens as a window of its own, which you can dock at the bottom like any other panel. Messages written while it was hidden are there when you show it. (XMALab 3 has this entry hidden; RustXMALab shows it.)

## Multi-camera tracking is slow

**Separate touching dots**, ticked at start under **Enable multi-camera tracking**, makes a run several times slower: on one test recording of 449 frames a run took about 31 seconds against about 7 without it. Untick it when your markers rarely touch other dark dots, or when you want a quick first pass. The two options **Recognise a lost marker by its distances** and **Place a lost marker by its distances** also cost some time. See [Multi-Camera Tracking](Multi-Camera-Tracking) for what each option gives.

Hiding a camera you do not need (the cog after **View** in the bar at the top) makes stepping and playing faster, but multi-camera tracking needs at least two calibrated cameras shown.

## Links do not open

The links in **Help**, **About** and **Welcome** open in your web browser or mail program. On Linux this uses `xdg-open`, which every desktop has; on a minimal system without it, nothing opens. Only web and mail addresses are opened, and a link that cannot be opened is reported on the Console. You can always type the addresses yourself:

- this manual: [https://github.com/pfalkingham/RustXMALab/wiki](https://github.com/pfalkingham/RustXMALab/wiki)
- fault reports: [https://github.com/pfalkingham/RustXMALab/issues](https://github.com/pfalkingham/RustXMALab/issues)

## The window is dark (or light) and I want the other

Choose **View › Theme**, then **Light**, **Dark** or **Follow System**. Follow System, the setting at first, follows your computer's light or dark setting. The choice is remembered. You can also start the program with `rustxmalab --theme light` (or `dark`, or `system`).

## The program does not start on Linux

The Linux download needs a C library (glibc) at least as new as that of the computer it was built on; check yours with `ldd --version`. The window also needs the usual desktop libraries for Wayland or X11 and a graphics driver (Vulkan, or else OpenGL ES 3). On a desktop computer these are always there; on a server or a minimal installation they may have to be installed. Starting `rustxmalab` from a terminal shows the error message. If your system is older, [building the program yourself](Building-from-Source) on it avoids the problem.

## What to send with a fault report

See [Reporting Faults](Reporting-Faults): what you did, what you expected, what happened, your system, the program's version, and `crash.log` if there is one.
