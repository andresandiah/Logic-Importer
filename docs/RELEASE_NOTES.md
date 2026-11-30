# Logic Importer 0.4.2 (beta)

- **Balanced track colors:** Logic's hues are kept closely. Dark shades are brighter and glaring
  yellows, greens and cyans are calmer. Color importing was seen working in real LUNA with 0.3.0.
  This palette was visually approved in a real LUNA test session with one track per color (all 96
  read back correctly). A test script set those colors; a full Logic import with this palette has
  not been checked.
- **New look** modeled on LUNA's own dialogs.
- **Fixed:** the same Logic project could list buses in a different order from one export to the
  next. This fix is in the helper: run the included installer again to get it. Without it,
  everything else works with the helper you already have.
- Includes the track colors added in 0.3.0.

Unofficial. Builds a new LUNA session from a Logic Pro project. **Not an exact copy.**

**Download `Logic-Importer.lunaaddon`** and open it in LUNA, then follow the four steps.
Requires Apple silicon and LUNA 3.1.2 or later. The helper installer is included.

**This build's installer is not signed or notarized.** macOS will block it at first
(System Settings > Privacy & Security > Open Anyway).

Not yet verified: the installer, the new screen inside LUNA, the macOS pickers, saving to a
chosen folder and a second Mac. MIDI, automation, sends and the mute, solo, send and
bypass checks are tested only against a mock LUNA. See the README for all known limits.

Please do not attach project exports or reports to issues without removing private names.
