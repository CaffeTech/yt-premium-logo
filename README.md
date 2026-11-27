# YouTube Premium Logo

A lightweight browser extension for Chrome, Edge and Brave that replaces the YouTube logo in the top-left corner with the YouTube Premium logo. Works in both light and dark themes.

- CSS only, **no JavaScript**, no permissions, no data collection
- The logo is bundled inside the extension, so it makes no network requests

> **Disclaimer:** this is a purely visual, local change and does not unlock any YouTube Premium feature. It is an unofficial project and is not affiliated with Google or YouTube. "YouTube" and the YouTube Premium logo are trademarks of their respective owners.

## Installation (Chrome, Edge, Brave)

1. Download this repository (**Code → Download ZIP**) and extract it, or use `git clone`.
2. Open `chrome://extensions` and enable **Developer mode**.
3. Click **Load unpacked** and select the project folder.
4. Reload YouTube.

## Adjusting the size

At the top of `style.css`, change `width` and `height` (keep the aspect ratio at roughly 4.9:1):

```css
width: 78px !important;
height: 16px !important;
```

## Known issues

- Relies on the `ytd-topbar-logo-renderer #logo-icon` selector. If YouTube changes its layout, the original logo may come back: open an issue or update the selector.
- Only works on `www.youtube.com`.

## License

MIT. The code is free to use; the trademarks and the logo belong to their respective owners.
