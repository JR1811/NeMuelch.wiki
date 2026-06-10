# Camera Utility

NeMuelch adds ways to change the behaviour of a client player's camera.
Multiple Displacements can be queued up in a Sequence to move and rotate cameras as needed.

## Commands

- `/nemuelch shake sequence` creates and manages a full sequence (multiple displacements). The Identifier (`namespace:example_name`) is used to identify and use the created sequence later on
- `/nemuelch shake sequence edit <your:example> addDisplacement` is used to add new displacement points to already registered sequences
  - `duration` is the time it takes to travel to the next displacement values
  - `finalHoldDuration` is the time it will pause until the next displacement is started or the sequence finishes
  - `easing` speed behaviour of how the camera transitions to the next displacement, similar to many other traditional animation software easing
  - `yaw`, `pitch`, `roll` target rotation of the camera, `0 0 0` keeps the current angle as is
  - `posOffset` is optional but can dislocate and move the camera. Keep in mind that the values are centred around and rotated with the camera, so using `~ ~ ~` might result in unexpected behaviour
- `/nemuelch shake apply` runs and stops registered sequences for target players
- `/nemuelch shake item` creates a new admin tool item where you bind a registered sequence to run it upon item interaction