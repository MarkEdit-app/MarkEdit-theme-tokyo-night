# MarkEdit-theme-tokyo-night

[Tokyo Night](https://github.com/tokyo-night) Day and Night for [MarkEdit](https://github.com/MarkEdit-app/MarkEdit).

- [CSS theme](dist/markedit-theme-tokyo-night.css) for **MarkEdit v1.38.0+**, following the editor window's appearance and preserving font family, size, and spacing settings.
- [Legacy JavaScript theme](dist/markedit-theme-tokyo-night.js), retained for compatibility with older builds and using [MarkEdit-theming](https://github.com/MarkEdit-app/MarkEdit-theming).

<img width="344" title="Tokyo Night Day" src="https://github.com/user-attachments/assets/314243e9-4dc4-4fdb-a540-bd4dd4fc0caa" /> <img width="344" title="Tokyo Night" src="https://github.com/user-attachments/assets/7df199aa-6cd5-4a81-9a7e-b88f2986e0c1" />

For CSS customization, see MarkEdit's [Theming guide](https://github.com/MarkEdit-app/MarkEdit/wiki/Theming). Keep personal overrides in `editor.css` instead of modifying the installed theme.

## Installation

Install from the [MarkEdit Extension Registry](https://markedit-app.github.io/extensions/#markedit-theme-tokyo-night).

Fresh CSS installations select Tokyo Night for both appearances without restarting. When updating an enabled JavaScript installation to CSS, relaunch once to select its replacement automatically. Legacy theme-specific customizations are not transferred.

## Settings

The CSS theme works like a built-in theme: choose its Day and Night palettes in **Settings**. Switching CSS themes does not require restarting.

The following configuration applies **only to the legacy JavaScript build**. In [settings.json](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#advanced-settings), its defaults are:

```json
{
  "extension.markeditThemeTokyoNight": {
    "enabledMode": "both"
  }
}
```

- `enabledMode`: Enabled color scheme (`both`, `light`, `dark`, or `none` to disable).

For legacy color overrides, see the [MarkEdit-theming customization guide](https://github.com/MarkEdit-app/MarkEdit-theming/wiki#customization).

## Development

The [CSS stylesheet](dist/markedit-theme-tokyo-night.css) is authored directly and needs no build step.

`yarn install && yarn build` rebuilds the **legacy JavaScript** locally in `dist`, preserving the CSS file. It does not install or copy either build into MarkEdit.

## Credits

The palettes and syntax colors are adapted from [@uiw/codemirror-theme-tokyo-night-day and @uiw/codemirror-theme-tokyo-night](https://github.com/uiwjs/react-codemirror) v4.24.0. Editor controls use the palettes adapted to MarkEdit. Attribution and the MIT license are included in the stylesheet.
