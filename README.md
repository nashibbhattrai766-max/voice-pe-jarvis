# Voice PE firmware for Jarvis

> Part of my homelab. See the overview: **[homelab-overview](https://github.com/nashibbhattrai766-max/homelab-overview)**

A fork of the official [Home Assistant Voice PE firmware](https://github.com/esphome/home-assistant-voice-pe), based on upstream commit [`a0e98ab`](https://github.com/esphome/home-assistant-voice-pe/commit/a0e98ab) (3 Dec 2026). The only change is a more sensitive **"Hey Jarvis"** wake word, so the Voice PE hears me from across the living room. Everything it hears is handled by my [Jarvis assistant](https://github.com/nashibbhattrai766-max/jarvis-assistant) on the PC, which acts as the Voice PE's speech-to-text, text-to-speech and conversation agent through Home Assistant's Wyoming integration.

## What's different

| File | Change |
|---|---|
| [`jarvis-voice.yaml`](jarvis-voice.yaml) | Copy of `home-assistant-voice.yaml` with lower `hey_jarvis` probability cut-offs: **Slightly sensitive 0.92 → 0.80**, **Very sensitive 0.83 → 0.60** |
| [`jarvis-factory.yaml`](jarvis-factory.yaml) | Copy of the factory config that includes `jarvis-voice.yaml`, version `jarvis-1` |

Everything else is unchanged upstream code.

**Trade-off:** a lower cut-off wakes more often on the TV. Jarvis filters those out on the PC side with a "speaker gate" built from labelled clips (see `speaker_gate.py` in jarvis-assistant), which is easier to tune than the firmware.

## Build and flash

```bash
pip install esphome
esphome run jarvis-factory.yaml      # first time over USB-C; later over the network
```

Then in Home Assistant pick **Hey Jarvis** as the wake word and set sensitivity in the device page.

> The stock firmware's auto-update points at the official manifest. Installing an official update replaces these tweaks, so re-flash `jarvis-factory.yaml` afterwards (or remove the `update:` block).

## License

Upstream's [ESPHome License](LICENSE), unchanged. All credit for the firmware goes to the ESPHome / Nabu Casa team.

---

## Upstream README

# Home Assistant Voice: Preview Edition

This is the ESPHome source code of the [Home Assistant Voice: Preview Edition](https://www.home-assistant.io/voice-pe/).

See [the documentation](https://voice-pe.home-assistant.io/) for set up and troubleshooting.

If you need to re-install the firmware, [use this installer](https://esphome.github.io/home-assistant-voice-pe/).
