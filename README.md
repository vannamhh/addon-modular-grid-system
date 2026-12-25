# WP 14px Rhythm Inspector

A Chrome extension that overlays a 14px grid on any element of a page, for WordPress developers who check vertical rhythm and spacing by eye.

## Features

- Highlights the element under the pointer with a blue outline.
- Click an element to pin the grid to it. The grid starts at the element's outer border edge.
- Clicks pass through the grid, so links, buttons and form fields under it keep working.
- Grid size from 1 to 100px and any hex color. The defaults are 14px and `#00FFFF`.
- Keyboard shortcut to turn the inspector on and off.
- Draws the grid inside a Shadow DOM, so page styles do not change it.
- Restores the pinned grid after a page reload.

The extension only shows the grid. It does not measure distances or report misaligned elements.

## Requirements

- Google Chrome
- Node.js 20.18.1 or later, with npm, to build the extension

## Installation

There is no packaged release, so build the extension from source:

```bash
git clone https://github.com/vannamhh/addon-modular-grid-system.git
cd addon-modular-grid-system
npm ci
npm run build
```

Then load it in Chrome:

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and select the `dist` folder.
3. Reload any tab that was already open.

## Usage

1. Click the extension icon and choose **Activate Inspector**, or press `Alt+Shift+G`.
2. Move the pointer over the page and click the element you want to check.
3. To pick another element, turn the inspector off and on again.

To change the grid, open the popup, set **Grid Size (px)** and **Grid Color**, then click **Save Settings**. An open grid updates right away. You can change the shortcut at `chrome://extensions/shortcuts`.

### Good to know

- The extension runs on every site, not only WordPress.
- The pinned element is saved in the site's `localStorage`. Until you turn the inspector off, the grid also appears on other pages of the same site that have a matching element.
- An element with `position: static` is set to `position: relative` while the grid is pinned to it.

### Development

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Builds the extension into `dist` |
| `npm test` | Runs the Vitest unit tests |
| `npm run package` | Builds the extension and creates `dist.zip` |

`test-page.html` is a page for trying the inspector by hand.

## Changelog

### 1.0.0

- Element highlighting and a pinned, click-through grid.
- Keyboard shortcut.
- Grid size and color settings.
- Separate on/off state for each tab.

## Author

Hoang Nam (https://github.com/vannamhh)

## License

`package.json` declares the MIT license. The repository does not include a license file yet.
