# Changelog

## 1.4

- Replaced the icon with the new freeform VerbaQ logo.
- Switched to one 512px PNG icon and removed the per-size icon exports.
- Renamed the desktop entry and autostart icon name to `verbaq`.

## 1.3

- Replaced the generated tones with real sound sets. Material is the default,
  Minimal is a shorter alternative. Both use Google's Material sound
  resources under CC BY 4.0.
- The Sound screen lists the sets, and Left/Right changes the selected one.
- Every cue file starts with 200 ms of pure silence, then fades in. The
  daemon waits 20 ms after resuming the output, so the audible cue starts
  about 270 ms after the shortcut. The silent tone that caused a vibration
  was removed, and the cue level was lowered.
- A new cue stops the previous one, so start and stop cannot overlap.
- The start cue plays before the microphone opens and the stop cue before
  audio processing, so feedback is not delayed by device setup.
- Added a sound output setting. The Sound screen lists every audio sink and
  stores the chosen one in the config. The system default stays available.
- The daemon resumes a suspended sink before playback and falls back to the
  system default if the chosen sink is gone.
- Non-text clipboard content is saved and restored around the paste, so an
  image or file copy no longer blocks dictation.
- The settings screen is a two-pane TUI. Tab switches between the section
  list and the controls, Up/Down moves, Left/Right changes, Enter opens or
  uses. A cyan border and a Focus label show focus. The mouse wheel,
  PgUp/PgDn and Home/End scroll, F1 opens the key map, and single-letter
  shortcuts are gone.
- The setup wizard offers the sound set and output choice.
- `verbaq doctor` reports the sound set and a missing sound output.

## 1.2

- Fixed sound playback. The cue is written as a WAV file and played with
  `pw-play`, then `pw-cat`, then `paplay`. Raw PCM on stdin is no longer used.
- Raised cue volume and length so the start, stop and error sounds are audible.
- Removed the decorative glyphs from the settings menu and list rows.
- Bumped the version to 1.2.

## 1.1

- First release.
- Local dictation with whisper.cpp and Whisper Small as the default model.
- Optional Turbo model.
- Hold to talk or press to toggle, switchable at any time.
- Global shortcut with free/used suggestions read from KDE, GNOME, sway, i3
  and Hyprland, custom capture, and a full list of known shortcuts.
- Text insertion by clipboard and a virtual keyboard.
- Sound cues only. Notifications removed because desktops hide them.
- New monochrome waveform icon, installed as a new icon name so desktop caches cannot show the old one.
- Strict single-transcription state machine: busy presses are ignored, long
  recordings stop at the limit, hung transcriptions time out.
- Terminal settings screen with a Service screen for start, stop and start at
  login.
- First-run wizard with explanations for every step.
- The setup test shows the transcript and waits for Enter. No judgement prompt.
- Health check with shortcut conflict detection.
- Visual settings screen with a status header, icons, level and download bars, help overlay, scrolling and destructive-action confirmations.
- Arch, Debian and RPM packages with the C++ runtime dependencies declared.
- Clean package metadata: no directory permission warnings, refreshed desktop entry with service actions.
- Reliability: model reload on change, sound setting honored by the daemon, clipboard safety for non-text data, bounded external commands, cancellation with job generations, microphone error handling, audio fallback and a level-only meter.
