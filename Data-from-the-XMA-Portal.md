The XMA Portal is a web database for XROMM studies. It can export a study's calibration data as an `.xma` archive and each trial as an `.xmatrial` file. RustXMALab reads both and keeps the Portal's description of the data (the metadata). This page explains what RustXMALab does with these files. It does not cover the Portal's own website.

> **Not yet tried on a real Portal download.** RustXMALab's Portal import has been checked only with archives built to match what XMALab reads, because no real Portal file was available. A real file may differ. Try it on a copy of your download first, and [report](Reporting-Faults) anything that goes wrong.

## The calibration data (`.xma`)

A Portal `.xma` is a zip archive. It is not a finished project: it holds the calibration images, the undistortion grids and the cube's two files, together with a metadata file.

1. Choose **File › Open dataset** (or **Open .xma file** on the start window) and pick the Portal `.xma`. A `.zip` from the Portal works too.
2. RustXMALab unpacks the archive (the Progress panel shows "Load dataset" and the file name) and opens the **New dataset** dialog, already filled in:
   - one camera box for each Portal camera, with that camera's calibration images and grid;
   - the archive's frame specification (`.csv`) and reference points (`.ref`) files, when the archive holds exactly one of each;
   - a camera with no grid set as a **Light Camera**;
   - **Checkerboard** chosen when the archive has no cube files. You must then fill in the board's size yourself.
3. Check the boxes and click **Ok**. The cameras are named "Camera" followed by their Portal camera number, and the dataset keeps the Portal metadata.
4. Undistort and calibrate as usual ([Undistortion of X-ray Images](Undistortion-of-X-ray-Images), [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object)).
5. Save the dataset. It has no file yet, so **Save dataset** asks where to save it. This means your Portal download is never overwritten.

A zip made on a Mac contains an extra `__MACOSX` folder; RustXMALab skips it. An archive with any entry that would be unpacked outside its own folder is refused.

## A trial (`.xmatrial`)

A trial file holds each camera's recording, usually as a zipped sequence of JPG images, and the trial's frame rate. Image sequences are faster to work with than `.avi` or `.cine` videos.

1. Open the **New trial** dialog (see [Create a Trial](Create-a-Trial)) and click **Load XMA Portal file**.
2. A question explains where the data will be unpacked. Answer **Yes** to go on.
3. Choose the `.xmatrial` (or `.zip`) file.
4. Choose whether to delete the `.xmatrial` file after the import. It is deleted only if the import succeeds.
5. The trial is unpacked in the background ("Load trial" in the Progress panel). The dialog then comes back with the trial's name and each camera's images filled in. Click **Ok**. The trial takes its frame rate from the Portal file.

**Where the files go**: into the folder set under **View › Settings**, **General**, **Use custom workspace to save data imported from XMA Portal** (**Workspace path**), as `<workspace>/<study name>/<trial name>`. With no custom workspace, they go next to the dataset's file, or next to the Portal file if the dataset has not been saved yet. If an import fails or you stop it, everything it had written is removed.

If the Portal trial has more cameras than the dataset, the extra cameras are not used and the Console says so. A trial file can also start a dataset without calibration (see [New Trial without Calibration](New-Trial-without-Calibration)).

## Metadata

**View › Project Metadata** shows the metadata kept with the calibration and with each trial: study and trial names, lab, date, and per file the instrument and X-ray settings (kV, mA, and so on).

To add metadata to a dataset that was not imported from the Portal:

1. Click **Add metadata from XMAPortal file** in the Project Metadata window and confirm.
2. Choose **Calibration** or a trial.
3. Choose the Portal file: an `.xma` for the calibration, an `.xmatrial` for a trial.

If that item already has metadata, you are asked before it is replaced. Adding metadata is one undo step. XMALab 3 appends the new metadata to the old; RustXMALab replaces it.

![The Project Metadata window](images/window-project-metadata.png)
