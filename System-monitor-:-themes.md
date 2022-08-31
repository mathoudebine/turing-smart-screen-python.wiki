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

**This entry and its properties are mandatory.**

```yaml
display:
  # Specify the display orientation for this theme: portrait, landscape, reverse_portrait, reverse_landscape
  DISPLAY_ORIENTATION: portrait

  # Backplate RGB LED color (for HW revision 'flagship' devices only)
  DISPLAY_RGB_LED: [0, 0, 255]
```

### `static_images` entry
The `static_images` entry defines some pictures to be displayed once at boot, like a background picture.  
**This entry is mandatory, but can be empty.  **

Classic images formats are supported: jpg, png, etc. Run `python3 -m PIL` to get all supported formats.  
Images are fetch from the theme sub-folder.  
They are drawn in the order they are listed, the top image will be drawn first.  

```yaml
static_images:
  MY_THEME_BACKGROUND:
    PATH: background.png
    X: 0
    Y: 0
    WIDTH: 320
    HEIGHT: 480
  MY_CUSTOM_LOGO:
    PATH: logo1.jpg
    X: 150
    Y: 100
    WIDTH: 50
    HEIGHT: 50
```



