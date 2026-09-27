A server can set up multiple notification zones and register `listeners` to them. If any player enters or leaves those zones, all `listeners` get notified and optionally get a notification sound.

A zone's shape is defined by multiple vertices (3D points in space), which define a 2D polygon as the boundaries of the zone. The height of a zone is defined by the lowest and the highest vertices.

<img width="600" alt="grafik" src="https://github.com/user-attachments/assets/3c355872-5eeb-4981-9c3f-20f626c5c09d" />

# Commands

- `/nemuelch notificationZone zone register ...` registers a new empty notification zone with a unique identifier (namespace:entry_name)
- `/nemuelch notificationZone zone listener ...` manages listeners of the specified zone
- `/nemuelch notificationZone zone vertices ...` manages vertices of the specified zone
- `/nemuelch notificationZone zone vertices <example:id> list ...` shows vertices of a zone. This shows the index of a vertex _(index might change upon modification of the zone)_ and their actual positions in 3D space. You can copy those values by clicking them, to e.g. remove specific vertices eventually.

# Gamerules

- `notificationZoneTickSpeed` defines how often players should be checked. This process is heavily optimized with chunk bucketing, spatial indexing, and other means of caching, but if you notice performance issues, increase this value or use a value of `0` to disable this feature

# Debugging

You can visually display zones, if you are listed as a listener of that zone, in the <kbd>F3</kbd> + <kbd>G</kbd> debug view.