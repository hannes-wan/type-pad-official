# Type Pad drum names in Qtractor

MIDI note 50 plays a cowbell in **808 Classic**, a chord stab in **909 Club**, and an FM bell in **Synthwave FM**. When editing a Type Pad pattern, choose its kit to see the right sound names on the drum grid.

1. [Download the instrument definition](https://raw.githubusercontent.com/hannes-wan/type-pad-official/main/examples/qtractor/type-pad-factory.ins). In Qtractor, open **View → Instruments…** and import the `.ins` file.
2. In the MIDI track’s **Instrument** settings select **Hannes Software Type Pad**. Choose the program named for the kit used in the pattern. For example, select **Lo-Fi Dusty** and look for **Tape Snare** on note 38.
3. For playback through Type Pad, check that the instrument itself has the same kit selected. A custom kit may use different samples or pad names. The [MIDI controller and DAW setup guide](https://hannes-software.com/type-pad/help/vst3-daw-setup-and-midi-controllers/) covers the instrument side.

The definition covers notes 36–51 in all six factory kits. The labels come from the released Type Pad 0.1.1 VST3 plug-in. All 96 program-and-note pairs were loaded with Qtractor’s instrument-definition reader and compared against the plug-in’s pitch-name interface.

For other ways to assign patches, see the [Qtractor manual’s MIDI Instruments section](https://www.qtractor.org/doc/Manual%20-%204%20Qtractor--An%20Overview.html).
