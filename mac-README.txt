CW DECODER (DeepCW + HamNoise) for Mac (Apple Silicon)
===================================================

Install
1. Drag CW DECODER.app into the Applications folder.
2. The app is not signed with an Apple certificate, so macOS says it is
   "damaged" and refuses to open it. In Terminal, remove the quarantine
   flag and give it a local ("ad hoc") signature:
     xattr -cr "/Applications/CW DECODER.app"
     codesign --force --deep -s - "/Applications/CW DECODER.app"
   If macOS still blocks it: right-click > Open > Open, or System
   Settings > Privacy & Security > "Open Anyway".
3. On first launch allow microphone access (needed to read the USB audio
   input).

Use
- Press Start, then open Settings and pick your radio's USB audio
  interface under "Input".
- "Monitor output": where to hear the audio (headphones/speakers).
- Noise reduction (HamNoise):
    Off                no noise reduction
    Monitor only       cleans only the audio you hear (default)
    Monitor + decoder  also feeds the cleaned audio to waterfall and decoder
- Language: Italiano or English, in Settings > Appearance or in the
  Language menu. On first launch it follows the system language.
- A- / A+ change the text size, "Copy text" puts it on the clipboard,
  "Clear" empties it. Callsigns are highlighted in amber.
- The Settings button hides the side panel.
- Automatic tuning (AFC, on by default): finds the CW signal, narrows the
  passband onto it (150 Hz) and follows it. Turn it off in Settings >
  Decoder.
- Click the waterfall to switch to another station, scroll to fine-tune.
- Decoder model (Settings > Decoder): Original DeepCW or Contest
  (retrained by IU6CWS on simulated contest CW: pile-ups, flutter, QSB,
  chirp). Try both on the air and keep the one that copies better.
- Bandwidth: 50 and 75 Hz are also available, useful in pile-ups.
- Pileup mode decodes several signals at once. Engine: WASM or WebGPU.
  In Pile-up the Window menu sets the waterfall speed (8-24 s).
- Decoded text: size and colour (9 colours) in Settings > Appearance,
  separate for Normal and Pile-up.

CW keyer (e.g. Yaesu FTDX101MP)
- In the radio: PC KEYING = DTR and BK-IN on.
- Settings > CW keyer: USB "Standard" port (the "Enhanced" one stays with
  MacLoggerDX), line DTR, Connect.
- F1-F6 messages with {MYCALL} {CALL} {RST} {NR}; type and Enter to send,
  Esc stops. Click a callsign = {CALL} field.

MacLoggerDX
- In MacLoggerDX: Preferences > Station > UDP Broadcast (port 9932).
- On first use allow CW DECODER to control MacLoggerDX.
- Frequency in the top bar; the callsign opens in MacLoggerDX by itself;
  "Log QSO" (or Cmd+L) logs the contact with RST and note.

Everything runs locally, with no network.

Credits
DeepCW   https://github.com/e04/web-deep-cw-decoder  (MIT, (c) 2026 e04)
HamNoise https://github.com/e04/HamNoise             (MIT, (c) 2026 e04)
