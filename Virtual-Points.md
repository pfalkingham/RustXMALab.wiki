A virtual point is a point of a rigid body that is not a marker. It helps a bone that has fewer than three markers, or whose markers lie nearly in a line, so that its orientation cannot be computed from the markers alone. Everything on this page works in RustXMALab.

## The idea

Put a virtual point where the poorly marked bone meets a well-marked one, typically at the joint's centre of rotation. The well-marked bone (the "driver") carries the point through the trial; the poorly marked bone uses it as if it were one more marker. You need the point's coordinates in CT space, in the poorly marked bone's frame and, if the bones were scanned separately, in the driver's frame too. They come from the program in which you placed the markers on the CT scan (the XROMM Maya tools, for example).

A virtual point can also come from a file of its positions at every frame, instead of from a driver body.

## Add a virtual point

1. Make sure the driver body has its reference set and is tracked ([Rigid Bodies](Rigid-Bodies)).
2. Open the [Rigid Body Dialog](Rigid-Body-Dialog) of the poorly marked body.
3. Under **Virtual Points**, click **Add virtual point**.
4. Type a name for the point (the default is "Virtual" and a number).
5. Choose the CT coordinate file of the point in this body's frame. The program reads the second line as `x,y,z`.
6. The program asks whether to animate the point with a rigid body.
   - **Yes**: choose the driver from the list (**Choose Rigid Body**). Then say whether you have different CT coordinates for the point in the driver's frame (for example from a scan of disarticulated bones, or two scans). **Yes** asks for that second file; **No** uses the first file for both.
   - **No**: choose a file of the point's tracked positions: a header line, then one line per frame with `x,y,z`, or `NaN,NaN,NaN` (or `NA`, or empty cells) for a frame where it is missing. The file can have no other columns, such as a frame number.
7. The point's name appears in the box. The body's transformations, and filtered transformations, are computed again at once.

Cancel at any step adds nothing. **Delete all virtual points** removes every virtual point of the body, without asking; **Edit › Undo** brings them back.

## Rules

- Never let two bodies drive each other, directly or round a chain (A drives B, B drives A). RustXMALab refuses such a point with a message naming the bodies; in XMALab 3 such a chain makes the program crash.
- A virtual point is only as good as its driver: check the driver's rigid-body error first.

## Check it

In **View › Plot**, the **Marker to Marker distance** plot lists virtual points as a second choice (`VP1-RB2` and so on), so you can watch a marker's distance to the virtual point through the trial ([Plot Window](Plot-Window)). Then check the poorly marked body's **Rigid Body Error**.

Results with virtual points can differ from XMALab 3's, on purpose: several of XMALab's computations with them were wrong (see [Coming from XMALab 3](Coming-from-XMALab-3)).
