The System Monitor (`main.py`) uses themes to display your computer HW sensors & metrics.  
Themes are located in `res/themes`, each in a sub-folder.  
A theme folder contains a `theme.yaml` and optionally some pictures like a background picture, logos etc.
It can be easily shared with the community: just share the theme sub-foler.
The theme used at startup is specified in `config.yaml` at repository root.

| ⚠ Do not remove entries from this file! You can hide content with the `SHOW: False` setting instead |
|------------------------------------------------------------------------------------------------------|

## theme.yaml
The mandatory `theme.yaml` file defines what to show on the screen and where to show it.
The file is structured in several entries:

### `display` entry
The `display` entry defines the display specific configuration for this theme:
* orientation
* backplate RGB LEDs colors for supported HW

This entry and its properties are mandatory.

```yaml
display:
  # Specify the display orientation for this theme: portrait, landscape, reverse_portrait, reverse_landscape
  DISPLAY_ORIENTATION: portrait

  # Backplate RGB LED color (for HW revision 'flagship' devices only)
  DISPLAY_RGB_LED: [0, 0, 255]
```



