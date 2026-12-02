GAME ON v1.4.0 for macOS  -  Topside Operations
Chiptune / melodic-trap loop generator instrument (VST3 + CLAP)
Universal build: runs natively on Apple Silicon (M1-M4) and Intel Macs, macOS 11 Big Sur or newer.

INSTALL
1. Copy GameOn.vst3 into:   ~/Library/Audio/Plug-Ins/VST3/
   Copy GameOn.clap into:   ~/Library/Audio/Plug-Ins/CLAP/
   (In Finder: Go menu > Go to Folder... and paste the path. Create the folder if missing.)
2. This is a test build that isn't notarized by Apple yet, so macOS blocks plug-ins that
   came from a download/email. Open Terminal and run these two lines once:
     xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/GameOn.vst3
     xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/CLAP/GameOn.clap
3. Restart your DAW and rescan plug-ins. GAME ON shows up as an instrument by Topside Operations.

WORKS IN: Ableton Live, FL Studio (Mac), Bitwig, Reaper, Studio One, Cubase (VST3); Bitwig/Reaper (CLAP).
NOT YET: Logic Pro and GarageBand need the Audio Unit (AU) format, which isn't in this build.

USING IT
- Press START (or play your DAW). Loops follow the project tempo and key.
- MOOD: classic game styles + 6 melodic-trap styles (Euphoria, Fallback, Opium, Bullion,
  Waves, Icon). Engines: 8-BIT, 16-BIT FM, STUDIO (Juno / DX7 / Minimoog-style sounds).
- Export: dragging a LEAD/HARM/BASS/DRUM/FULL MIDI/WAV button saves the file and opens it
  selected in Finder - drag it from there into your DAW. Files are saved in
  ~/Documents/GameOn/Exports.

IF IT DOESN'T SHOW UP / WON'T LOAD
- Make sure step 2 was run, then rescan.
- Apple Silicon only, if the DAW still refuses it, run once in Terminal:
     codesign --force --deep -s - ~/Library/Audio/Plug-Ins/VST3/GameOn.vst3
- Send feedback (DAW name + version, Mac model, macOS version) to the developer.
