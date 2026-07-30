# ULTRON v0.3

## Actual Settings + Command/Action foundation

### Settings
`UltronSettingsScreen` provides:
- OpenJarvis server URL
- API key
- Voice responses toggle
- Local persistence using SharedPreferences

### Command/action system
`UltronCommandParser` + `UltronActionExecutor` currently support:
- `open https://example.com`
- `open youtube`
- `open chrome`
- `set an alarm for 7 am`
- `set an alarm at 19:30`

`UltronCommandDispatcher.tryExecute()` can be called before sending a
message to the AI backend. If it handles the command, the message need
not go to the server.

### Important Android limitation
This does not grant unrestricted device control. Android actions must use
supported intents/APIs and explicit permissions. More sensitive automation
should be added only through appropriate Android mechanisms and user consent.

### Next integration
Wire `UltronSettingsScreen` into the existing navigation/activity and call
`UltronCommandDispatcher.tryExecute()` from the chat send handler. Then add
a structured tool protocol so OpenJarvis can request Android actions rather
than relying only on natural-language matching.
