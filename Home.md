![The RustXMALab banner](images/banner.png)

RustXMALab is a program for tracking markers in X-ray video taken from two or more cameras and turning them into 3D points and bone movements (XROMM). It is based on the original XMALab written by Benjamin Knörlein, and was re-written from scratch in Rust by Peter Falkingham.

**Status: work in progress, not yet ready for real work.** Everything XMALab 3 does in daily use has been built, apart from a few exports. Each step has been checked against XMALab 3: tracking, editing, undistortion and cube calibration on one real reference dataset, checkerboard calibration and XMA Portal import only on made-up inputs, because no real data was available for them. None of it has yet been tried in daily use, and nothing has been run on Windows or macOS. Use the original XMALab for real work. [Coming from XMALab 3](Coming-from-XMALab-3) says what is missing and what has not been checked.

This manual follows the order of a normal piece of work, from a new dataset to the exported results.

## Getting started

- [Introduction](Introduction)
- [Getting Started](Getting-Started)
- [User Interface](User-Interface)
- [Coming from XMALab 3](Coming-from-XMALab-3)

## Creating a dataset

- [Create a Dataset](Create-a-Dataset)
- [Data from the XMA Portal](Data-from-the-XMA-Portal)
- [New Trial without Calibration](New-Trial-without-Calibration)
- [Calibration from another Program](Calibration-from-another-Program)

## Undistortion

- [Undistortion of X-ray Images](Undistortion-of-X-ray-Images)
- [Undistortion of Light Cameras](Undistortion-of-Light-Cameras)

## Calibration

- [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object)
- [Calibration with a Checkerboard](Calibration-with-a-Checkerboard)
- [Manual Calibration](Manual-Calibration)
- [Building a Calibration Object](Building-a-Calibration-Object)

## Marker tracking

- [Create a Trial](Create-a-Trial)
- [Create or Import Points](Create-or-Import-Points)
- [Tracking Points](Tracking-Points)
- [Multi-Camera Tracking](Multi-Camera-Tracking)
- [Correcting Tracking Errors](Correcting-Tracking-Errors)
- [Marker Status](Marker-Status)
- [Marker Settings](Marker-Settings)
- [Untrackable Markers and Interpolation](Untrackable-Markers-and-Interpolation)
- [Events](Events)
- [Keyboard Shortcuts](Keyboard-Shortcuts)

## Rigid bodies

- [Rigid Bodies](Rigid-Bodies)
- [Rigid Body Dialog](Rigid-Body-Dialog)
- [Mesh Models](Mesh-Models)
- [Optimizing Rigid Bodies](Optimizing-Rigid-Bodies)
- [Virtual Points](Virtual-Points)

## Quality control

- [Plot Window](Plot-Window)
- [Refinement of Marker Position](Refinement-of-Marker-Position)
- [Filtering](Filtering)
- [Precision Information](Precision-Information)
- [3D World View](3D-World-View)

## Export

- [Export](Export)
- [Export for Other Programs](Export-for-Other-Programs)
- [Export to Blender](Export-to-Blender)

## Reference

- [Settings](Settings)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Command-Line Program xma](Command-Line-Program-xma)
- [Troubleshooting](Troubleshooting)
- [Reporting Faults](Reporting-Faults)
- [Building from Source](Building-from-Source)
