Fleeting Notes are positions in the world which contain text data which players can display if they hover over it with their crosshair. In addition, Fleeting Notes are usually capped to a specific duration until they are removed.

This feature is currently used when a player leaves the world, which will leave a message behind.

# Commands

- `/nemuelch fleetingNote ...` manages fleeting notes
- `/nemuelch fleetingNote create` creates a new fleeting note.
  - `duration` duration in ticks until it will be removed
  - `distance` max distance, in which players can still see the note
  - `maxDeviationAngle` max crosshair angle to the note point in screen space, in which players can still see the note
  - `pos` location of the note
  - `lines` Text which the note will display. Use `|` to separate into multiple lines

# GameRules

- `playerLeftNotes` toggles fleeting notes being left behind by leaving players
- `playerLeftNoteDuration` duration of leaving players' fleeting notes
- `playerLeftNoteHideName` only prints text, which tells that someone left this area, not who it was

# Config Entries

- `preventGeneralFleetingNotesRendering` toggles feature
- `spriteSize` adjusts size of the rended note marker in the world (not the tooltip with text). A value of `0` disables the note marker rendering
- `spriteColorArgb` defines in which color the note marker sprite is displayed. Use ARGB Hex codes