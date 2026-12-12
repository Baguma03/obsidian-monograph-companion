# Monograph Companion

Companion plugin for the [Monograph theme](https://github.com/Baguma03/obsidian-theme-monograph).
It shows each note's folder above its title, adds keyboard link hints for
clicking anything on screen, and lets the theme hide the interface until it is
hovered.

## Features

A theme is plain CSS, so it cannot read the vault's folder structure or react to
settings. The plugin supplies that information to the theme as classes and CSS
variables. Two of its three features only change what Monograph draws; link
hints work with any theme.

| Feature | Needs the Monograph theme | What the plugin does |
| --- | --- | --- |
| Folder label above the note title | Yes | Sets `--monograph-folder` and `.monograph-has-folder` on each markdown view |
| Hide interface until hovered | Yes | Sets `.monograph-autohide` on `<body>` |
| Keyboard link hints | No | Adds the **Show link hints** command, styled by the plugin's own `styles.css` |

With another theme, the folder label and the hide-until-hovered setting have no
visible effect, but the classes and variable are still set, so a CSS snippet can
use them.

### Folder label

For every open markdown view whose note is inside a folder, the plugin sets the
folder's name as the `--monograph-folder` CSS variable (a quoted string, ready
for `content:`) and adds the `.monograph-has-folder` class to the view
container. Notes at the vault root get neither. Both update when a file is
opened, the layout changes or a file is renamed or moved. Monograph shows the
folder name above the inline title.

### Hide interface until hovered

When the setting is on, the plugin adds `.monograph-autohide` to `<body>` in the
main window and in every popout window. Monograph then fades out the ribbon,
sidebars, tab strip, view header, title bar controls and status bar until the
pointer is over them.

### Keyboard link hints

The **Show link hints** command labels every visible clickable element (links,
buttons, tabs, file explorer items, checkboxes, menu items and similar) with a
short letter code. Typing a label clicks that element.

- Labels use home-row letters first, and all labels in one set have the same
  length.
- **Backspace** removes the last typed letter. A letter that no label continues
  with is ignored.
- Any other key, such as **Esc**, closes the hints, as do a mouse click,
  scrolling, resizing the window, switching windows or a layout change. Running
  the command again also closes them.
- While hints are showing, every key press goes to the hints, never to the
  editor or to other hotkeys.
- When a menu or modal is open, only its elements are labelled.
- With Monograph's hide-until-hovered interface, the hidden parts are revealed
  while hints are showing, so they can be labelled too.

The command has no default hotkey. Assign one under **Settings → Hotkeys** by
searching for "Show link hints". **Ctrl+;** (**Cmd+;** on macOS) is bound to
**Add file property** by default, so remove that binding first if you want to
use it.

## Settings

| Setting | Default | Effect |
| --- | --- | --- |
| Hide interface until hovered | On | Adds `.monograph-autohide` to `<body>`, which Monograph uses to fade out the ribbon, sidebars, tab strip, view header and status bar until hovered |

## Installation

### From Community plugins

Once the plugin is listed in the community plugin directory, open
**Settings → Community plugins → Browse**, search for **Monograph Companion**,
install it and enable it.

### Manually

1. Download `main.js`, `manifest.json` and `styles.css` from the latest
   [release](https://github.com/Baguma03/obsidian-monograph-companion/releases).
2. Copy them into `<vault>/.obsidian/plugins/monograph-companion/`.
3. Reload Obsidian, then enable **Monograph Companion** under
   **Settings → Community plugins** (Restricted mode must be off).

For the theme itself, see the
[Monograph repository](https://github.com/Baguma03/obsidian-theme-monograph).

## Development

`main.js` is plain CommonJS with no build step; Obsidian loads it as it is. Its
DOM-independent helpers (`makeLabels`, `dropNested`, `continuesLink`) are
exported as `module.exports.__test` so they can be tested outside Obsidian.

## Releasing

Obsidian installs a plugin from the GitHub release whose tag equals the
`version` in `manifest.json`, so tags are the bare version number, without a
`v` prefix.

1. Set the new version in `manifest.json`, and raise `minAppVersion` if the
   release uses newer Obsidian APIs.
2. Add the same version to `versions.json`, mapped to that `minAppVersion`.
3. Commit both files.
4. Tag the commit with the version and push the tag:

   ```sh
   git tag 1.2.1
   git push origin 1.2.1
   ```

The `release` workflow (`.github/workflows/release.yml`) then checks that the
tag matches `manifest.json` and publishes a release with `main.js`,
`manifest.json` and `styles.css` attached. A tag that does not match fails the
workflow and creates no release.

## License

[MIT](LICENSE)
