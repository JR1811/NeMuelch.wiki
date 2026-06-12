Players can adjust their own speeds by holding the `Reduce Movement` Keybind in the `NeMuelch` Keybind group (check your Control settings) while scrolling with their mouse wheel. This way, they can adjust their walk speed to slower entities and match their pace.

# Commands

- `/entity speed setLimiter` adjusts the speed change for the target entity (non-player entities too)
- `/entity speed setLimiterLock` prevents specified players from adjusting their speed

# Config Entry

- `speedLimiterIncrement` adjusts on the client side, in which increments a mouse scroll changes the current speed percentage. This expects values between 0 and 1, which means the default value of 0.05 equals to 5% for every mouse wheel input change

# Note

- This feature is intentionally non-persistent. After a World / Server restart, the speed might get reset to its original value
- This feature intentionally only allows for lowering the speed, not increasing the default speed
- In the backend, this feature applies a temporary Entity Attribute Modifier