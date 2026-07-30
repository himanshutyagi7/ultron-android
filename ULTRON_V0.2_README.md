# ULTRON v0.2

This version adds the foundation for Android device actions and configurable
OpenJarvis server settings.

## Added
- `UltronDeviceActions`: safe, explicit Android intents for opening URLs and setting alarms.
- `UltronSettings`: server URL, API key and voice preference model.
- The OpenJarvis backend remains separate and unchanged.

## Next
Wire these actions into the chat/tool dispatcher, add a Settings UI, and then
add explicit Android permissions/features for notifications, app launching,
contacts, calendar, and accessibility-based automation where appropriate.

Do not grant accessibility or other sensitive permissions unless the user
understands and explicitly enables them.
