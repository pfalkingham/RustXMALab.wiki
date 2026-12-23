Multi-camera tracking is a way of tracking that is new in RustXMALab: it follows all markers in all cameras together, instead of each camera on its own. This page says what it does, how to use it, what its four options mean, and what to check afterwards.

## What it does

The ordinary tracking (see [Tracking Points](Tracking-Points)) follows a marker in each camera separately and compares the cameras only afterwards. A camera can then slide onto a neighbouring bead along the other camera's line of sight without the check noticing, and a marker that fails is dropped for the rest of the run.

Multi-camera tracking follows each marker in 3D. At every frame it looks at several candidate dots in each camera and accepts a point only where the cameras agree with each other and with where the marker was heading. A doubtful point is left empty rather than guessed. A marker that is lost is looked for again at later frames, and picked up when it is found.

Points you set by hand are never moved, and they count for the other markers. Another marker is not put on a dot where you set one, unless the two markers touch in that camera. For this your point must lie close to the middle of the dot, within 1.5 pixels; a point placed towards the end of a long marker, or without detection, may not keep its dot. A marker you set in two cameras can also help to find a lost marker beside it. The nearer your points are to the middle of the dots, the more they help.

It needs a calibrated project with **two or more cameras**, at least two of them shown (not hidden with the camera cog), and a trial with markers.

## How to use it

1. Place every marker in every camera at a frame where the markers stand clear of each other (see [Create or Import Points](Create-or-Import-Points)). For a marker that moves fast, set its point at two neighbouring frames, so the run knows its speed.
2. On the Marker tracking page of the Toolbox, tick **Enable multi-camera tracking**. The line "Follows each marker in all cameras together", the option boxes and two groups of buttons appear:
   - **multi-camera selected**: the markers selected in the Points window. The others are left as they are; of them only the points you set by hand count;
   - **multi-camera all**: every marker of the trial.

   Each group has the same four buttons as the other groups: one frame back, one frame on, run backward, run forward.
3. Press the run-forward button under **multi-camera all**. The button stays pressed while the run goes on; press it again, or **Escape**, to stop.
4. When it ends at the last frame, press the run-backward button from there. The backward pass goes over the same frames and adds what it finds to the forward result.
5. Read the Console line (below), then look the result over (see "What to check" below).

![The multi-camera part of the Toolbox page](images/toolbox-multi-camera.png)

*"Enable multi-camera tracking" ticked: its option boxes and the groups "multi-camera selected" and "multi-camera all".*

If the box cannot be ticked, its hover text ends with a sentence saying what is missing (for example, fewer than two calibrated cameras shown). The keys 1 and 2 always use the ordinary tracking; multi-camera tracking is started from its buttons only.

The whole run is one undo step (**Edit › Undo**). While it runs, the option boxes and the other tracking buttons are disabled and clicks in the views place nothing.

## The options

All six start ticked each time RustXMALab starts. They are not saved with the project or in your settings: if you untick one, it is ticked again at the next start.

**Separate touching dots.** Where a marker's dot touches another dark dot (a bead passing in front of or behind it) and detection sees one joined shape, the two are fitted as two round dots and the point goes on the marker's own dot, not on the middle of the joined shape. It is made for round beads, and for one continuous run: tracking one frame at a time gets nothing from it. Untick it for faster runs, or if points on markers that are not round are pulled off their centres. Dots closer than about 3 pixels are not told apart.

**Recognise a lost marker by its distances.** A marker that was lost is accepted again only where its distances to the other markers fit. Ticked: each distance is compared with what this run has measured for that pair so far (its average and how much it varied). Unticked: with the distances at one earlier frame, within 2 %, which refuses the right dot when the markers are on different bones or on skin.

**Place a lost marker by its distances.** A lost marker is normally looked for where its neighbours' movement puts it, and not at all when its neighbours do not move as one rigid body. Ticked: such a marker is also looked for where its average distances to four or more followed markers put it.

These two find many more lost markers again, and they also add wrong points (see the figures below). Untick both for fewer wrong points and more gaps.

**Remove old points on another marker's dot.** A multi-camera run leaves points already in the project alone where it finds nothing itself. Ticked: such an old point is removed where it lies on the dot the run gave to another marker (unless the two markers are touching there). Unticked: it is kept. Ticked clears out old points that had slid onto a neighbour; untick it if two markers really share one dot in a camera and good points are being removed.

**Follow the whole body's movement.** When most of the markers in a camera jump by the same amount from one frame to the next (the animal starts to move, or changes speed), every marker's search in that camera follows that jump, so they are not all lost together. Untick it to have each marker looked for on its own.

**Follow markers through joined shapes.** Where a marker's shadow runs into another marker's and the two do not look like two round dots (two pins crossing into a V, for example), detection finds only the middle of the joined shape, which is neither marker. Ticked: the marker's position there is taken from where its own picture fits best, and kept only if another camera agrees. Such points are less exact than ordinary ones. Where the other camera cannot tell the two markers apart either (their epipolar lines nearly coincide), the run cannot: look through that stretch yourself. Untick it to leave such frames empty.

## What the Console says

At the end of a run the **Console** panel gets a line such as the one below. The Console is hidden at first: **View › Output** shows it.

> Multi-camera tracking forward, frames 1 to 449: 1637 points written, 46 left empty.

"Left empty" counts the cells (one marker in one camera at one frame) that the run could not fill. When the run kept or removed points that were already there, the line goes on: "...14 earlier points kept where the run found none, 3 removed because they disagree with the run's own points." With **Separate touching dots** it also says how many points were placed by fitting two touching dots apart. Then one line per marker that was lost and not found again: "Multi-camera tracking: marker 5 (name) was lost after frame 120 and not found again."


## What to expect, and what to check

- **Gaps.** Where a marker is hidden in one camera, or crosses another marker, the run leaves that camera empty rather than guess. Fill the gaps by hand, by tracking from a point you set, or by [interpolation](Untrackable-Markers-and-Interpolation).
- **Wrong points are rare, and come in one place**: where a marker is found again beside another marker's dot. Within a few frames it can slide onto that neighbour's dot. After a run, look at each marker where it reappears after a gap, and check the reprojection error in the Plot as after any tracking (see [Correcting Tracking Errors](Correcting-Tracking-Errors)).
- **Points inside a crossing** of two beads may be placed but not centred. Look those frames over.
- **Points already in the project.** A run keeps earlier points it cannot confirm, unless they contradict its own (the two cameras disagree by more than 3 pixels, or the run gave that dot to another marker). A kept point is not a checked point: it is whatever was there before. A wrong older point also stays when it lies on a dot where you have set another marker by hand: delete it yourself.
- **Your own points are not changed.** A start point need not be at the bead's centre; the run works from the detected centre and the points it writes are centred, while your point stays where you put it.
- **Step through doubtful stretches in one run.** Tracking one frame at a time, or stopping and starting again, starts from whatever the frame holds, including a wrong older point. Where earlier tracking of a marker is wrong, delete those points first or track through in one run.
- Start from a frame where the markers stand clear. A marker touching something dark at the start frame can be followed a few pixels off its centre while the two stay joined.

## How well it works, and how long it takes

Measured by the developer on three X-ray recordings whose points had been finished by hand (a rat, a guineafowl and a pig; two cameras each), with all four options ticked. "Found" is the share of the hand-finished points the run found; "off" counts points more than 5 pixels from the hand-finished point.

| | Rat | Guineafowl | Pig |
|---|---|---|---|
| Multi-camera tracking | 81.3 % found, 347 off | 82.6 %, none off | 99.8 %, none off |
| XMALab 3's merge-aware tracking | 33 %, 2,518 off | 76 %, 303 off | 97 %, none off |

On the rat, tracking forward and then backward from frame 1 found 86.6 % of the hand-finished points with 62 off. Where two markers cross in one camera of the pig recording (40 points), a forward run put 38 within 2 pixels of the right place and a backward run 31, with none wrong.

These are three recordings of one trial each; your data may behave differently.

The options make a run slower: about five times on the rat (a 449-frame run about 31 seconds instead of 6), about one and a half times on the other two. Unticking the first three boxes gives the method as it was before they existed (on the rat 68.3 % found, 159 off).

## Merge-aware tracking is not in RustXMALab

XMALab 3's **Enable merge-aware tracking** (its groups "merge-aware selected" and "merge-aware all") was removed from RustXMALab; **Enable multi-camera tracking**, in the same place on the page, replaces it. It does better on all three recordings above, including the pig's crossing that merge-aware tracking was made for. The one thing merge-aware tracking did that this does not: it put a point in nearly every cell, wrong ones among them, where multi-camera tracking leaves a doubtful cell empty. If you need merge-aware tracking, track in XMALab 3; the project opens in RustXMALab afterwards.

The command-line program has the same method as `xma track --kind multi` (see [Command-Line Program xma](Command-Line-Program-xma)).
