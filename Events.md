Events mark frames of a trial: a foot strike, the start of a chew, a stretch you want to look at again. They are drawn in the Plot and can be exported as one 0-or-1 value per frame. This page shows how to make and use them.

## The Events window

Open it with **View › Events** (in the Marker tracking workspace).

![The Events window](images/panel-events.png)

Each event has a row with a check box (its name; ticked means the event is drawn in the Plot) and a colour swatch. Below the list are four buttons: **Add event**, **Delete event**, **Mark frames** and **Unmark frames**.

## Making and marking an event

1. Press **Add event**. Under "Set event name", type a name (or keep the one offered, such as "Event1") and press **OK**. A name already used is refused.
2. Make sure its check box is ticked, so it is drawn.
3. In the Plot (**View › Plot**), select the frames: hold **Ctrl** (Command on macOS) and drag, or hold **Shift** while you change the frame.
4. Press **Mark frames** (or the key **O**). The frames are marked in every event whose box is ticked. With no range selected, only the current frame is marked.
5. To clear frames, select them and press **Unmark frames**.

The marked frames appear as a coloured row under the plot's curves. Click an event's swatch to change its colour (a colour picker opens; **OK** applies, **Cancel** changes nothing).

Untick the events you are not working on: marking acts on every event that is drawn.

**Delete event** asks which event to delete and deletes it without a further question; **Edit › Undo** brings it back. Every change in the Events window is one undo step, and events are saved with the project.

In XMALab 3, **Ctrl+O** unmarks frames when the plot has the focus. In RustXMALab Ctrl+O opens a dataset; use the **Unmark frames** button.

## Exporting events

**File › Export › Events** asks for a folder and writes one file per event, named after the event (`<name>.csv`), with one line per frame of the trial: 1 where the frame is marked, 0 where it is not. See [Export](Export).
