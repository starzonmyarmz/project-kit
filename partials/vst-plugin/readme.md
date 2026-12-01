A VST3 and CLAP plugin for macOS and Windows.
<!-- Then a sentence or two on what it does to the sound and who it's for. -->

## How it works

<!-- A numbered list of what the engine does to the signal, in plain words. -->

## Controls

| Control | Range | What it does |
|---|---|---|
{% if starter -%}
| Gain | -30 to +30 dB | Output level |
| Stomp | On / Off | The footswitch. Off fades the effect out and passes the input untouched |
{% endif %}
Drag a knob up or down (hold Shift for fine moves), scroll, or use the
arrow keys. Double-click a knob to reset it.

## Tips

<!-- A few settings for particular sounds. -->

## Installing

Download the zip from
[Releases](https://github.com/{{ owner }}/{{ name }}/releases/latest)
and follow `INSTALL.txt` inside it. The plugin isn't signed or
notarized, so macOS may need `xattr -dr com.apple.quarantine` on it
first; `INSTALL.txt` has the exact command.

## Built with

- [nice-plug](https://codeberg.org/RustAudio/nice-plug), pinned to
  [a fork](https://github.com/{{ owner }}/nice-plug/tree/patina) that
  adds `ActivateContext::gui_context()`.
- Started from
  [project-kit](https://github.com/{{ owner }}/project-kit).
