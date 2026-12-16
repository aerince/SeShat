# SeShat

[简体中文](README.md) · [Development board](https://github.com/aerince/SeShat/issues/7) · [Android milestone](https://github.com/aerince/SeShat/milestone/1) · [Attribution and licensing](../NOTICE.md#attribution-and-licensing) · [Upstream DSH Go](https://github.com/ccch1mneyyy/dsh-go)

**SeShat is my personal experiment in building a companion for my phone on top of DSH Go.**

I want to see whether an assistant can pick up a conversation we left unfinished days ago. I want it to remember what we did together and let go of habits that no longer suit me. I also want to have a say in when it speaks up, what it remembers, and what it can do on my behalf.

## Why start with the companion room?

I found parts of this idea already working in [DSH Go’s companion room](../docs/guide/en/19-companion.md). It can organize shared memories, follow up on a topic, and set reminders on the phone. Full mode also uses the DSH conversation engine and its tools.

I plan to keep these features and make the room the main screen for everyday use. I’ll use DSH plugins where they fit and keep microphone access, screen capture, and system permissions under the phone app’s control.

## Three questions I want to explore

- **How should a companion change over time?** Let shared experiences and feedback shape its emotional state, preferences, and behavior. Give the user a way to inspect, correct, or delete memories.
- **Can voice conversations feel more natural?** Keep speech and typing in one conversation and process vocal cues on the phone. When the user interrupts, stop playback without cancelling an ongoing task.
- **When should the assistant stop?** Treat viewing the screen, remembering content, and taking action as separate permissions. When the user explicitly ends a session, stop foreground and background work while preserving events already saved to the local calendar.

## Development status

**2026-12-16 · Android prototyping. There is no standalone SeShat release yet.**

I built a DSH Go test APK locally, installed it on my Android phone, and tried the existing companion room. The [current source changes](../NOTICE.md#modifications) disable usage and marketplace installation statistics.

Next I want to check whether launch, back navigation, and notification taps can all lead to the room, and whether a plugin can supply dynamic context to full-mode conversations while preserving existing memories and tools.

## Credits and license

I maintain SeShat independently. It is derived from [DSH Go](https://github.com/ccch1mneyyy/dsh-go), created by [ccch1mneyyy](https://github.com/ccch1mneyyy). I’m grateful to the author and upstream contributors for the companion room, mobile interface, and engine integration. SeShat is not affiliated with DSH Go or DeepSeek.

The main codebase remains licensed under the [GNU AGPL-3.0](../LICENSE). Branding, artwork, and third-party components have separate terms. See [Attribution and licensing](../NOTICE.md#attribution-and-licensing). The [upstream English README](../README.en.md) describes DSH Go and links to upstream downloads.
