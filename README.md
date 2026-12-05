# cc-speak

A Claude Code plugin that reads each reply aloud with
[Kokoro](https://huggingface.co/hexgrad/Kokoro-82M), an open-source text-to-speech
model running on your own machine.

- **Free and private:** speech is generated locally, so it costs no tokens and
  no text or audio leaves your machine.
- **Only the parts worth hearing:** code blocks, tables, URLs and markdown
  symbols are skipped, and file paths are shortened to file names.
- **Never in the way:** playback runs in the background, and sending your next
  prompt stops it (or, with `"on_prompt": "keep"`, lets it finish).
- **Several tabs:** each Claude Code session keeps its own reply. Replies from
  different tabs take turns instead of talking over each other.
- **Replay:** hear the last reply again, one section of it, or any text you
  select on screen.
- **Your keys, your desktop:** keyboard shortcuts for replay, reading a
  selection and stopping, set once in a config file and generated for Hyprland,
  Sway, i3, GNOME, KDE, macOS or Windows.

Pair it with Claude Code's built-in voice dictation (`/voice`) and you can talk
with Claude in both directions.

## Requirements

- Claude Code
- Python 3.8 or later, as `python3`
- Docker, to run the Kokoro server
- An audio player: `mpv` (recommended, starts speaking soonest) or `ffplay`.
  Without either, it falls back to `afplay` on macOS or `pw-play`, `paplay` or
  `aplay` on Linux.
- To read a mouse selection on Linux: `wl-clipboard` (Wayland), or `xclip` or
  `xsel` (X11)

| | Status |
|---|---|
| Linux (Wayland and X11) | tested on Hyprland |
| macOS | should work; install `mpv` with Homebrew for the best results |
| Windows | experimental and untested; needs `mpv` or `ffplay` on `PATH` |

## Install

1. Start Kokoro-FastAPI. It downloads about 2 GB the first time and uses about
   1 GB of RAM while running:

   ```sh
   docker run -d --name kokoro --restart unless-stopped \
     -p 127.0.0.1:8880:8880 ghcr.io/remsky/kokoro-fastapi-cpu:latest
   ```

   There is also a GPU image, `ghcr.io/remsky/kokoro-fastapi-gpu`.

2. Install the plugin in Claude Code:

   ```
   /plugin marketplace add totoro-light/cc-speak
   /plugin install cc-speak@cc-speak
   ```

3. Restart Claude Code. The next reply is read aloud.

When Claude Code starts with the plugin enabled, it also adds a `cc-speak`
command for replay and keyboard shortcuts: a small `~/.local/bin/cc-speak` script
that keeps working when the plugin updates. This happens on every machine the
plugin is enabled on, including one that gets your `~/.claude/settings.json`
synced from another.

- It never replaces a file of yours already at that path.
- Delete the script to remove the command: the plugin will not put it back.
  To bring it back later, run
  `python3 ~/.claude/plugins/cache/cc-speak/cc-speak/*/bin/cc-speak install-cli`.
- If `~/.local/bin` is not on your `PATH`, the keyboard shortcuts still work, as
  they use the full path. In a terminal, type `~/.local/bin/cc-speak` or add the
  folder to `PATH`.

## Usage

In a terminal, or inside Claude Code with a `!` in front (`! cc-speak replay`),
which runs the command without sending anything to Claude:

| Command | Does |
|---|---|
| `cc-speak replay` | read this tab's last reply again |
| `cc-speak sections` | list that reply's sections, numbered |
| `cc-speak replay 3` | read only section 3 |
| `cc-speak sessions` | list the sessions with a saved reply, numbered |
| `cc-speak replay -s 2` | replay session 2's reply (`sections -s 2` lists its sections) |
| `cc-speak selection` | read the selected text, or else the clipboard |
| `cc-speak stop` | stop all speaking |
| `cc-speak off` / `on` | turn the automatic reading off or on |
| `cc-speak status` | show whether it is on, Kokoro, the player and your desktop |
| `cc-speak say "text"` | read any text, cleaned up the same way |

Stopping the Kokoro container also stops the reading: the hook stays silent when
Kokoro is not reachable.

### Several Claude Code tabs

Each session's last reply is saved separately, along with the terminal it runs
in:

- `cc-speak replay` (with `!` inside Claude Code) replays the reply of the tab
  you type it in. From a keyboard shortcut, which belongs to no tab, it replays
  the newest reply of any session.
- When two tabs finish at about the same time, the second reply waits for the
  first to end. A new reply in the same tab replaces that tab's earlier one.
- Sending a prompt stops only that tab's speech. `cc-speak stop` stops everything.
- To keep listening while you type the next prompt, set `"on_prompt": "keep"` in
  the config file: the reading plays to the end, and the tab's next reply waits
  for it instead of replacing it. `cc-speak stop` still stops everything,
  waiting replies included.
- When the reading switches to another session, it first says the
  project folder's name, such as "From my-app." Set `"announce": false` in the config file to turn that off.

## Keyboard shortcuts

Three actions can have a shortcut. The defaults:

| Action | Default | "super" is the Windows key, or Command on macOS |
|---|---|---|
| Read the selection | `super+alt+r` | |
| Replay the last reply | `super+ctrl+r` | |
| Stop | `super+alt+escape` | |

See what they look like for your desktop:

```sh
cc-speak shortcuts
```

It detects your desktop and prints ready-to-use bindings. Pick another with
`--desktop hyprland-lua | hyprland | sway | i3 | gnome | kde | macos | windows`.

Where it can be done safely, it also installs them:

```sh
cc-speak shortcuts --install   # Hyprland, Sway, i3, GNOME
cc-speak shortcuts --remove    # undo it
```

- **Hyprland, Sway, i3:** writes its own file next to your config (for example
  `~/.config/hypr/cc-speak.conf`) and adds one `source` or `include` line to your
  main config. `--remove` deletes both, leaving your config as it was.
- **GNOME:** adds them as custom shortcuts in Settings, next to any you already
  have.
- **KDE Plasma:** prints what to enter in System Settings > Keyboard >
  Shortcuts.
- **macOS:** prints lines for [Hammerspoon](https://www.hammerspoon.org) or
  [skhd](https://github.com/koekeishiya/skhd).
- **Windows:** prints an [AutoHotkey](https://www.autohotkey.com) v2 script.

macOS and Windows have no mouse selection, so "read the selection" reads the
clipboard there: copy the text first.

### Change the keys

```sh
cc-speak config init    # writes ~/.config/cc-speak/config.json
```

Edit the `shortcuts` part, then run `cc-speak shortcuts --install` again (or
re-copy the printed lines):

```json
"shortcuts": {
  "selection": "ctrl+alt+s",
  "replay": "ctrl+alt+r",
  "stop": ""
}
```

A shortcut is modifiers (`super`, `ctrl`, `alt`, `shift`) plus one key: a letter,
a digit, `f1` to `f12`, or `escape`, `space`, `period`, `comma`, `slash`,
`return`, `tab`, `backspace`, `delete`. An empty value turns that shortcut off.

## Settings

All settings live in `~/.config/cc-speak/config.json`. Environment variables
override the file, which is handy for one session:

| Setting | Variable | Default | |
|---|---|---|---|
| `url` | `CC_SPEAK_URL` | `http://127.0.0.1:8880` | Kokoro-FastAPI address |
| `voice` | `CC_SPEAK_VOICE` | `af_heart` | any Kokoro voice, e.g. `af_bella`, `am_michael`, `bf_emma` |
| `speed` | `CC_SPEAK_SPEED` | `1.0` | e.g. `0.9` for slower speech |
| `max_chars` | `CC_SPEAK_MAX_CHARS` | `0` | stop near this many characters; `0` reads the whole reply |
| `announce` | | `true` | say the project name ("From my-app.") when the reading switches to another session |
| `on_prompt` | | `stop` | `stop`: sending a prompt stops that tab's reading. `keep`: it plays to the end, and the tab's next reply waits for it |
| | `CC_SPEAK` | `1` | `0` turns the hook off for one session, e.g. for `claude -p` scripts |

Prefer the config file over Claude Code's `env` settings: keyboard shortcuts run
outside Claude Code and only see the file.

List the voices with `curl -s http://127.0.0.1:8880/v1/audio/voices`.

## How it works

The plugin adds three hooks. When a session starts, the `SessionStart` hook
records where the plugin is, for the `cc-speak` command, and adds that command
if it is missing (see Install). When Claude finishes a reply, the `Stop` hook gets
its text, removes what does not make sense spoken, and starts a background
process that streams audio from Kokoro-FastAPI into the player. The hook returns
at once, so Claude Code never waits. When you send a prompt, the
`UserPromptSubmit` hook stops that session's playback (unless `on_prompt` is
`keep`). A lock makes replies take turns: from different sessions always, and
from the same session too with `keep`. Each session's last reply is kept in
`~/.local/state/cc-speak/sessions/` for replay, for a week.

## License

MIT
