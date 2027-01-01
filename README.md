# g733-battery-voice

Press the multi-function button on a **Logitech G733** headset and hear its battery level, on Linux.

> "Battery at fifty-seven percent. Charging."

Logitech's G HUB doesn't run on Linux, so that button does nothing useful there. This small Python script listens for it, asks the headset for its battery voltage and speaks the result. It has no Python dependencies.

## Requirements

- Linux with systemd, and Python 3.8 or newer
- `spd-say` (speech-dispatcher) for the default voice
- Optional: `pw-play` (PipeWire) to use your own voice clips, `ffmpeg` to create them
- Optional: [Solaar](https://github.com/pwr-Solaar/Solaar). If installed, its battery curve is used. Without it, the percentage is a rough estimate.

## Install

```sh
git clone https://github.com/stageddat/g733-battery-voice
cd g733-battery-voice

install -Dm755 g733-battery-voice ~/.local/bin/g733-battery-voice
install -Dm644 g733-battery-voice.service ~/.config/systemd/user/g733-battery-voice.service

# Access to the headset without root (not needed if you have Solaar)
sudo cp 70-g733.rules /etc/udev/rules.d/
sudo udevadm control --reload && sudo udevadm trigger

systemctl --user daemon-reload
systemctl --user enable --now g733-battery-voice
```

Press the button and it should speak. If it doesn't, check `journalctl --user -u g733-battery-voice`.

## Use a better voice

The default voice is robotic. There are only 102 possible phrases, so you can record them once with any text-to-speech service or your own voice:

1. Generate audio from [`phrases/en.txt`](phrases/en.txt) or [`phrases/es.txt`](phrases/es.txt), in one or several files. For another language, keep the same order: 0 to 100, then "Charging."
2. Cut it into clips, passing the files in order:

   ```sh
   ./split-clips part1.mp3 part2.mp3 part3.mp3
   ```

It saves them in `~/.local/share/g733-voice/`, and the button uses them right away. It only checks the number of phrases, so listen to a few to make sure they match.

No clips are included, because the license depends on the voice you use.

## Options

Add them to `ExecStart` in the service file:

| Option | What it does |
|---|---|
| `--lights-off` | Keeps the headset lights off |
| `--lang es --text "Batería al {pct} por ciento" --charging-text cargando` | Changes the default voice's language and text |
| `--voice-dir DIR` | Uses clips from another folder |

In a systemd file, write `%%` if you need a literal `%`.

## Compatibility

Tested on one G733 (USB ID `046d:0b1f`) on Fedora. The IDs `0ab5` and `0afe` are also accepted, but untested.

Not affiliated with Logitech.

## License

MIT
