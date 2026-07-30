# ULTRON v1.0.0

ULTRON is an Android client for the supplied OpenJarvis backend. The Android app provides the UI, voice input/output, persistent local conversation memory, settings, and an explicit Android action layer.

## Included

- Futuristic ULTRON chat UI
- Text and Android speech-recognition input
- Android Text-to-Speech output
- OpenJarvis OpenAI-compatible `/v1/chat/completions` connection
- Configurable server URL, model and API key
- Connection test from Settings
- Persistent local conversation history (last 40 messages)
- Local facts/memory (`remember ... is ...`)
- Explicit Android actions:
  - open YouTube / Chrome
  - open URLs
  - web searches
  - open Android Settings
  - set alarms
  - set timers
  - send a notification
- Structured tool protocol so OpenJarvis can request Android actions using JSON
- Runtime microphone and Android 13+ notification permission handling
- Clear local-memory control

## Example commands

- `open YouTube`
- `open Chrome`
- `open https://example.com`
- `search for weather tomorrow`
- `set an alarm for 7 AM`
- `set a timer for 5 minutes`
- `send me a notification Test from ULTRON`
- `open settings`
- `remember my favourite colour is blue`

## OpenJarvis tool protocol

The model may return an action object such as:

```json
{"ultron_action":{"name":"open_url","args":{"url":"https://example.com"}}}
```

Supported names: `open_url`, `search_web`, `open_app`, `set_alarm`, `set_timer`, `open_settings`, `notify`. The Android app executes only the supported actions and reports success/failure to the user.

## Build

Open the `android-ultron` directory in Android Studio. The project uses Android Gradle Plugin 8.7.3, Kotlin 2.0.21, compile/target SDK 35 and min SDK 26. Android Studio can generate/use the Gradle wrapper for the selected Gradle version.

## Connection

For an OpenJarvis server running on the same computer as the Android emulator, `http://10.0.2.2:8000` is the usual emulator route. For a physical phone, use the computer's LAN address and ensure the server accepts LAN connections.

ULTRON does not receive unrestricted device control. Sensitive Android capabilities should use the platform permission/intent model and remain user-controlled.
