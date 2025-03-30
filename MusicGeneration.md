

# Recommended Practices for Creating Music with HuTrack
- **Operate in 60Hz Mode**  
  Make sure your project is running in 60Hz (NTSC) mode. HuTrack relies on this timing for correct playback.

- **Use Arpeggio “Macros,” Not “Effects”**  
  HuTrack only supports the arpeggio macro feature in Deflemask, not the arpeggio effect commands.  
  Always define your arpeggiated sequences as macros in the instrument settings to ensure compatibility.

- **Include Volume Macros in Instruments**  
  If a channel produces no sound, confirm that the instrument’s volume envelope (volume macro) is set.  
  Even a basic volume macro can resolve silent-channel issues.

- **Isolate and Test Channels Individually**  
  If you suspect a problem on a specific channel, create a test file that isolates that channel in Deflemask.  
  Build a ROM and run it in your preferred emulator to verify sound output.

- **Check Instrument Settings Carefully**  
  Small tweaks (e.g., volume envelopes, macros) can restore missing audio.  
  Compare a “working” instrument to any silent one to spot differences.