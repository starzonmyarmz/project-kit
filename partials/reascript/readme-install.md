## Install

1. Install [ReaPack](https://reapack.com), then restart REAPER.
2. In REAPER, open Extensions → ReaPack → Import repositories, and paste:
   ```
   https://{{ owner }}.github.io/{{ name }}/index.xml
   ```
3. In Extensions → ReaPack → Browse packages, install **{{ display_name }}**.

Manual install: download the [latest release](https://github.com/{{ owner }}/{{ name }}/releases/latest), copy the `{{ reapack_category }}` folder into REAPER's `Scripts` folder, then load `{{ display_name }}.lua` from Actions → Load ReaScript.