# cc-speak

A Claude Code plugin that reads each reply aloud with
[Kokoro](https://huggingface.co/hexgrad/Kokoro-82M), an open-source text-to-speech
model running on your own machine.

- **Free and private:** speech is generated locally, so it costs no tokens and
  no text or audio leaves your machine.
- **Only the parts worth hearing:** code blocks, tables, URLs and markdown
  symbols are skipped, and file paths are shortened to file names.
- **Never in the way:** playback runs in the background, and sending your next
  prompt stops it.
- **Replay:** hear the last reply again, one section of it, or any text you
  select on screen.

Pair it with Claude Code's built-in voice dictation (`/voice`) and you can talk
with Claude in both directions.

## Requirements

- Claude Code
- Python 3.8 or later
- Docker, to run the Kokoro server
- Linux with `mpv` for playback and `wl-clipboard` for reading a selection
  (Wayland)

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

4. Optional: add a `cc-speak` command to your terminal, for replay and
   desktop shortcuts. Run it once, after Claude Code has finished one reply
   with the plugin installed:

   ```sh
   python3 ~/.claude/plugins/cache/cc-speak/cc-speak/*/bin/cc-speak install-cli
   ```

   This writes a small `~/.local/bin/cc-speak` script that keeps working when
   the plugin updates.

## Usage

In a terminal, or inside Claude Code with a `!` in front (`! cc-speak replay`),
which runs the command without sending anything to Claude:

| Command | Does |
|---|---|
| `cc-speak replay` | read the last reply again |
| `cc-speak sections` | list the last reply's sections, numbered |
| `cc-speak replay 3` | read only section 3 |
| `cc-speak selection` | read the text selected with the mouse, or else the clipboard |
| `cc-speak stop` | stop speaking |
| `cc-speak off` / `on` | turn the automatic reading off or on |
| `cc-speak status` | show whether it is on and Kokoro is reachable |
| `cc-speak say "text"` | read any text, cleaned up the same way |

Stopping the Kokoro container also stops the reading: the hook stays silent when
Kokoro is not reachable.

### Desktop shortcuts

Bind keys to these commands in your desktop's shortcut settings. For example,
in Hyprland:

```
bind = SUPER ALT, R, exec, ~/.local/bin/cc-speak selection
bind = SUPER CTRL, R, exec, ~/.local/bin/cc-speak replay
bind = SUPER ALT, ESCAPE, exec, ~/.local/bin/cc-speak stop
```

## Settings

Set these as environment variables, or in the `env` block of
`~/.claude/settings.json`:

| Variable | Default | |
|---|---|---|
| `CC_SPEAK_URL` | `http://127.0.0.1:8880` | Kokoro-FastAPI address |
| `CC_SPEAK_VOICE` | `af_heart` | any Kokoro voice, e.g. `af_bella`, `am_michael`, `bf_emma` |
| `CC_SPEAK_SPEED` | `1.0` | e.g. `0.9` for slower speech |
| `CC_SPEAK_MAX_CHARS` | `0` | stop near this many characters; `0` reads the whole reply |
| `CC_SPEAK` | `1` | `0` turns it off for one session, e.g. for `claude -p` scripts |

List the voices with `curl -s http://127.0.0.1:8880/v1/audio/voices`.

## How it works

The plugin adds two hooks. When Claude finishes a reply, the `Stop` hook gets
its text, removes what does not make sense spoken, and starts a background
process that streams MP3 from Kokoro-FastAPI into `mpv`. The hook returns at
once, so Claude Code never waits. When you send a prompt, the `UserPromptSubmit`
hook stops any playback still running. The last reply is kept in
`~/.local/state/cc-speak/` for replay.

## License

MIT
