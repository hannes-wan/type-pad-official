# Type Pad 808 Classic for Ardour

This note-name map labels the 16 drum pads in Type Pad 0.1.1’s **808 Classic** factory kit. Use it alongside an exported MIDI clip to edit the kick, hats and other parts by name. A collaborator can read the labels without installing Type Pad.

1. Download [Type-Pad-808-Classic.midnam](https://raw.githubusercontent.com/hannes-wan/type-pad-official/main/examples/ardour/Type-Pad-808-Classic.midnam) and copy it into the `patchfiles` folder in your Ardour user configuration directory. Create the folder if needed. On Linux with Ardour 9, the default path is `~/.config/ardour9/patchfiles/`.
2. Restart Ardour. Open a MIDI track and increase its height until you can see **External MIDI Device**. For a MIDI-only editing track, choose **-none-** as its instrument. A synth that provides its own MIDI names can hide the external-device selector.
3. Select the **Type Pad 808 Classic** model under **Hannes Software**, and the **808 Classic** device mode if a mode selector appears. Select the Draw or Edit tool and zoom the track’s keyboard to notes 36–51. The note-name preference is under **Appearance → Editor**.

MIDI note 36 is **Kick 808**, note 42 is **Closed Hat**, and note 51 is **Ride Bell**. The same labels apply on MIDI channels 1–16. For playback with Type Pad, select the 808 Classic kit in the instrument itself. When sharing a MIDI session, include the link to this map so the other editor can display the same names.

Ardour 9.0 loaded this file in a clean Linux configuration. All 16 channels returned the same note names as the released Type Pad plugin for MIDI 36–51, and no labels outside that range.

[Type Pad controller and DAW setup](https://hannes-software.com/type-pad/help/vst3-daw-setup-and-midi-controllers/) · [Ardour MIDNAM guide](https://manual.ardour.org/appendix/midnam-reference/) · [Ardour MIDI track controls](https://manual.ardour.org/working-with-tracks/midi-track-controls/)
