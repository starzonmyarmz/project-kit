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
{% if 'homebrew-cask' in ships %}
On macOS, with [Homebrew](https://brew.sh):

```sh
brew install --cask {{ owner }}/tap/{{ name }}
```

The cask installs the VST3 and CLAP plugins and clears the quarantine
flag, so macOS lets your DAW load them. If you installed {{ display_name }} from
the zip before, delete `{{ display_name }}.vst3` and `{{ display_name }}.clap` from
`~/Library/Audio/Plug-Ins` first: Homebrew won't install over them.

To install all of my plugins at once, trust the tap first, so Homebrew
can load each plugin's cask:

```sh
brew trust --tap {{ owner }}/tap
brew install --cask {{ owner }}/tap/audio-plugins
```

On Windows, or without Homebrew, download the zip from
{%- else %}
Download the zip from
{%- endif %}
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
