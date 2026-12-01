# Editing an 808 Classic pattern in REAPER

[Download the note-name map](https://raw.githubusercontent.com/hannes-wan/type-pad-official/main/examples/reaper/type-pad-808-classic.txt) to label the 16 pads from Type Pad 0.1.1’s **808 Classic** kit in a REAPER MIDI item. Each label includes the corresponding key from Type Pad’s compact computer-keyboard layout. This is useful when another musician sends you an exported pattern and you want to see which drum each note plays.

1. Open the MIDI item in REAPER’s MIDI editor.
2. Under **File → Note/CC names**, choose **Load note/CC names from file** and select the downloaded text file.
3. Choose **Named notes** in the editor’s view mode. Find MIDI note 36 and compare its label with the bottom-left pad in the 808 Classic kit.

The file labels pitches 36 through 51. Loading it keeps the original MIDI notes, velocities and timing. Use the numbers if your DAW and Type Pad display different octave names. A kit with custom samples or renamed pads may need different labels.

### Play the pattern on a General MIDI kit

For a General MIDI instrument, open the [Type Pad 808 Classic to General MIDI converter](https://drumverter.com/convert/hannes-type-pad-to-general-midi/) and select your exported MIDI file. For example, Type Pad plays its shaker on note 48, while General MIDI plays that sound on note 70. The converter moves seven of the kit’s sixteen pitches and preserves the timing and velocity of the hits. To keep playing the pattern through Type Pad itself, use the original MIDI file.

For playing the pattern through the instrument, see [Type Pad’s VST3 and MIDI controller setup](https://hannes-software.com/type-pad/help/vst3-daw-setup-and-midi-controllers/).
