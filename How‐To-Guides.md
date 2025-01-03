_Work in progress HOWTOs for Deluge, including both official and community features. See: [Style guide](#style-guide)_

---

- [Add/remove columns anywhere in a clip](#addremove-columns-anywhere-in-a-clip)
- [Arm resampling to start/stop with playback](#arm-resampling-to-startstop-with-playback)
- [Assign CC to a gold knob in a MIDI clip](#assign-cc-to-a-gold-knob-in-a-midi-clip)
- [Change clip length](#change-clip-length)
- [Change clip play direction](#change-clip-play-direction)
- [Change sample repeat mode for all kit rows](#change-sample-repeat-mode-for-all-kit-rows)
- [Clear a clip](#clear-a-clip)
- [Create a kit](#create-a-kit)
- [Delete a kit row](#delete-a-kit-row)
- [Delete all unused kit rows](#delete-all-unused-kit-rows)
- [Edit a parameter](#edit-a-parameter)
- [Follow playhead](#follow-playhead)
- [Learn a parameter to a gold knob](#learn-a-parameter-to-a-gold-knob)
- [Load a folder of samples as a kit](#load-a-folder-of-samples-as-a-kit)
- [Load or save a MIDI instrument](#load-or-save-a-midi-instrument)
- [Move a kit row](#move-a-kit-row)
- [Rotate a clip](#rotate-a-clip)
- [Send MIDI from a drum kit](#send-midi-from-a-drum-kit)
- [Set audio clip input source](#set-audio-clip-input-source)
- [Set number of section repeats](#set-number-of-section-repeats)
- [Solo a clip](#solo-a-clip)
- [View VU-meter](#view-vu-meter)

---

# Add/remove columns anywhere in a clip

In CLIP view:

1. [Rotate the clip](#rotate-a-clip) so the place where you want add/remove columns in is at the end.
2. [Change clip length](#change-clip-length) to add/remove columns at the end.
3. [Rotate the clip](#rotate-a-clip) back to its original position.

# Arm resampling to start/stop with playback

- Hold `RECORD` and press `PLAY`. Recording and playback both start immediately.
- While resampling is in progress, in SONG view, hold `RECORD` and press `PLAY` to stop resampling at next loop point. Note: doing this will cut of any reverb trails.

# Assign CC to a gold knob in a MIDI clip

In CLIP view in a MIDI clip:
1. Press `MODE` button for the paramater whose CC you want to assign.
2. Hold `GOLD` and turn `SELECT` to assign the CC.

# Clear a clip

In CLIP view:
- Hold `HORIZONTAL` and press `BACK`.

# Change clip length

In CLIP view:
- Hold `SHIFT` and turn `HORIZONTAL`.

# Change clip play direction

In CLIP view:
- Hold `SHIFT` and press `PAD` unlabelled pad immediately below the left gold encoder, to the right of the `OSC SYNC PAD`.

# Change sample repeat mode for all kit rows

In CLIP view of a kit:
1. Open the sample repeat mode editor. See: [Edit a parameter](#edit-a-parameter). (Bottom left corner pad.)
2. Hold `AFFECT ENTIRE` while turning the `SELECT` encoder.

# Create a kit

In CLIP view:
1. Hold `SHIFT` and press `KIT`.
2. Select sample to load to first row of the kit.

# Delete a kit row

In CLIP view of a kit:
- Hold `PAD` on the kit row to delete and press `DELETE`. 

# Delete all unused kit rows
_Since community release 1.0._

In CLIP view of a kit:
- Hold `KIT`, hold `SHIFT`, and press `DELETE`.

# Edit a parameter

In CLIP view, use any of the following:
- Hold `AUDITION` and press `PAD` for the parameter.
- Hold `SHIFT` and press `PAD` for the parameter.
- Press `SELECT` and use the menu to select the parameter.

Note: in a KIT you must have a row selected first!

# Follow playhead

In ARRANGER:
- While playhead is visible on the grid, press `CROSS-SCREEN`.

# Learn a parameter to a gold knob

1. Open the parameter you want for editing. See: [Edit a parameter](#edit-a-parameter)
2. Hold `LEARN` and *turn* the `GOLD KNOB` you want to bind it to. (Turn, not press!)

# Load a folder of samples as a kit

In CLIP view:
1. [Create a kit](#create-a-kit)
2. Browse to the name of the folder you want, and long-press `SELECT`.

# Load or save a MIDI instrument
_Since community release 1.1._

In CLIP view:
- Hold `LOAD` and press `MIDI` to load.
- Hold `SAVE` and press `MIDI` to save.

# Move a kit row

In CLIP view of a KIT:
1. Hold both `MUTE` and `AUDITION` buttons on the row you want to move.
2. Rotate `VERTICAL` to move it.

# Rotate a clip

In CLIP view:
- Hold `VERTICAL` and turn `HORIZONTAL`.
- This _rotates_ the clip: turning left will move notes that used to be at the beginning of the clip to the end, and vice versa.

# Send MIDI from a drum kit

In a KIT:
- Hold `AUDITION` for a row and press `MIDI`. This converts the drum to a MIDI drum.
- Hold `AUDITION` and turn the upper and lower `GOLD` knobs to set the MIDI note and channel.

# Set audio clip input source

In SONG mode:
- Hold `INPUT` and press `PAD` on the audio clip row.

# Set number of section repeats

In GRID view, BLUE mode:
- Hold `SECTION` (`MUTE`) and turn `SELECT`.

In ROWS view:
- Hold `SECTION` (`AUDITION`) and turn `SELECT`.

# Solo a clip

In SONG view:
- Hold `<>` and press `MUTE` for the clip you want to solo. Solo starts at the end of loop.
- To solo the clip immediately, hold `SHIFT` while pressing `<>`.

# View VU-meter
_Since community release 1.1._

In SONG, ARRANGER, or PERFORMANCE view:
- Press `LEVEL` mod button while it is already lit, and `AFFECT ENTIRE` is on.

---

# Style guide
_Nothing official, just notes on how these are structured so far._

- If a specific firmware version is required, mention it explicitly, in the style of: _Since community release 1.0._
- Write short, to the point guides: readers are assumed to have a basic familiarity with the Deluge: skip self-evident things like "select the option you want using the encoder and press to confirm your selection".
- If more than 1-3 steps are required, if at all possible refer to a separate guide for some of them. For example, if user needs to have a parameter editor open, say something like "[Open the parameter for editing](#edit-a-parameter)" instead of spelling it out. Each guide should be just a few lines.
- If there are steps that need to be done in order, use an ordered list.
- If there are options or useful things to know, use an unordered list.
- Current style of button combo is "hold `X` and press `Y`", making the order in which the combo needs to be entered explicit. `X + Y` would be shorter, though, but since the order matters it is probably better to be explicit.
- Instead of using symbols like `<>` or `▲▼` use names like `HORIZONTAL`
- If the button has two labels, use the one more relevant to the action, regardless of if shift is pressed or not.
