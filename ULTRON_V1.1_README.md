# ULTRON v1.1 — Human Conversation

This version focuses on natural conversation rather than fixed command phrases.

## Conversation
- Persistent recent conversation history
- Context-aware system prompt
- User-approved long-term memory
- Natural local phrases such as “remember …”, “what do you remember?”, and “forget my memory”
- “cancel”, “stop”, and “never mind” handling
- Voice responses
- Voice interruption when the user presses mic/send
- Natural Android actions alongside normal AI conversation
- Structured AI-to-Android tool protocol foundation

## Architecture
Voice/text -> conversation manager -> local memory/action handling -> OpenJarvis
-> response -> optional text-to-speech.

Android actions remain permission/platform constrained. The app does not attempt
hidden or unrestricted device control.
