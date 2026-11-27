RustXMALab can smooth rigid-body transformations (and, on export, 3D points) with a low-pass filter, to remove the jitter that tracking leaves. This page says where the filter is set, how to judge it, and, first, how its cutoff differs from XMALab's.

## Important: the cutoff is not XMALab's cutoff

**For the same cutoff frequency, filtered results from RustXMALab are not the same as XMALab's.** This is on purpose. **Unfiltered data is not affected** by this difference.

Both programs use a 4th-order Butterworth low-pass filter, run once forwards and once backwards so that the smoothed data is not shifted in time. The difference is in what the number you type means:

- **XMALab** designs each of the two passes at the number you enter. Because the data goes through the filter twice, the result keeps only half of a signal at that frequency, and the usual cutoff point of a filter (where 71 % of the signal is kept, "-3 dB") ends up about 10 % lower than the number entered: 27.1 Hz when you enter 30 Hz at 250 frames per second. MATLAB's `butter` with `filtfilt` behaves the same way.
- **RustXMALab** designs each pass slightly higher, so that **the number you enter is the real -3 dB cutoff of the filter as applied**.

So for the same number RustXMALab smooths a little less than XMALab. On the pig example data (250 frames per second) the largest difference at any frame was 0.010 cm in filtered 3D points at 25 Hz, and 0.043 cm at 10 Hz; it depends on the cutoff, the motion and the noise.

### Getting XMALab's filter exactly

If you continue work done with XMALab, or a paper quotes an XMALab cutoff, enter the equivalent cutoff here:

    f_here = (fs / pi) * atan( 0.89568 * tan(pi * f_xmalab / fs) )

where `fs` is the recording speed in frames per second and `f_xmalab` the cutoff entered in XMALab. At 250 frames per second:

| Cutoff entered in XMALab (Hz) | 5 | 10 | 20 | 25 | 30 | 50 |
|---|---|---|---|---|---|---|
| Same filter in RustXMALab (Hz) | 4.48 | 8.97 | 17.99 | 22.54 | 27.12 | 45.91 |

The other way round, the filter RustXMALab gives for a cutoff `f` is XMALab's filter at `(fs / pi) * atan( tan(pi * f / fs) / 0.89568 )`: 30 Hz here is XMALab's 33.1 Hz at 250 frames per second.

The command-line program also has XMALab's filter itself: `xma export` with `--xmalab3-compat` ([Command-Line Program xma](Command-Line-Program-xma)). The window has no such switch.

**When you report a cutoff from RustXMALab**, say that it is the -3 dB cutoff of the zero-lag (two-pass) filter, and which program produced the data.

## Where the filter is set

1. In the **Marker tracking** workspace, click the cog beside the **Trial** list at the top. The trial's settings open.
2. Enter **Recording Speed (fps/Hz) :**, the frame rate of the recording.
3. Enter **Cutoff Frequency (Hz) :** under **Filter parameters**.
4. Press **OK**. The filtered transformations are computed again.

![The trial's settings](images/dialog-trial.png)

While either value is 0 there is no filtered data. The values are kept exactly as typed. The cutoff box is greyed out in a trial without calibration.

**A body with its own cutoff**: in the body's [Rigid Body Dialog](Rigid-Body-Dialog), tick **Override Trial Cutoff Frequency** and enter the cutoff for that body. Use it when one bone moves much faster than the others.

A stretch of 12 frames or fewer between gaps is too short to filter: its unfiltered values are used in the filtered data.

## Judging the filter

1. Look at the unfiltered data first. In **View › Plot**, choose **Rigid Body transformation**, the body and **Unfiltered**, and correct tracking errors before filtering; a filter spreads a wrong point over its neighbours.
2. Choose **Both** to see the filtered curve over the unfiltered one ([Plot Window](Plot-Window)). The filtered curve should follow the motion and lose only the jitter. If peaks are cut off or turns are rounded, the cutoff is too low.
3. Choose **Rigid Body Error** with **Both**. Over-filtering shows as a filtered error clearly above the unfiltered one, because the smoothed bone no longer follows its markers.

A common rule of thumb: keep the cutoff at least 5 times the fastest frequency in the motion, and start at about 10 times.

## Where filtered data is used

- **Use filtered transformations** in the **Display Options** panel draws the bodies and bone models with filtered transformations.
- **File › Export › RigidBodyTransformations** writes filtered transformations when "filtered" is chosen in its options.
- **File › Export › 3D Points** asks **Do you want to filter 3D Points?**; **Yes** asks for a cutoff, offering the trial's.
- The setting **Filter3D points instead of transformations** (**View › Settings**, **Tracking**) filters the markers' 3D positions and fits the bodies to them, instead of filtering the transformations. As its label says, it turns off the advanced features of the rigid-body computation.

See [Export](Export).
