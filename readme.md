# Fun SourceMod Plugin

A SourceMod plugin for Counter-Strike: Source that lets players play fun sounds to everyone on the server.

## Features

- Play sounds to all players via chat trigger or menu
- One sound plays at a time — a new sound cannot be triggered until the current one finishes
- Per-player opt-out that persists across sessions (via client cookies)
- Sounds are precached on map start and added to the downloads table automatically

## Commands

| Command | Description |
|---|---|
| `sm_funsounds` | Open the main menu (toggle sounds on/off or browse the sound list) |
| `sm_funsoundslist` | Open the sound list menu directly |
| `sm_funsoundsenable` | Toggle fun sounds on/off for yourself |

Chat triggers also work — type a sound's key name in chat (e.g. `baka`) to play it.

## Adding Sounds

1. Place `.mp3`, `.wav`, or `.ogg` files in `sound/fun/`.
2. Run `generate.py` to regenerate the config:
   ```
   python generate.py
   ```
   This scans `sound/fun/`, reads the duration of each file, and writes `addons/sourcemod/configs/fun_sounds.cfg`. The key name for each sound is the filename without extension.

### Config format

The generated config (`fun_sounds.cfg`) is a SourceMod KeyValues file:

```
"FunSounds"
{
    "baka"
    {
        "file"      "baka.mp3"
        "duration"  "1.02"
    }
}
```

- `file` — filename relative to `sound/fun/`
- `duration` — length in seconds; used to block new sounds until playback finishes
