# Google Docs/Sheets Auto Zoom

Sets the in-app document zoom (the "125%" dropdown in the Docs/Sheets
toolbar, not Chrome's browser zoom) to 125% on every load of a Google Doc
or Sheet — including the reload that happens when your Google session
expires and redirects back into the doc.

Works by simulating a click on the zoom dropdown and selecting "125%" from
its menu, since Google doesn't expose this control through any extension
API. If Google changes the toolbar's internal markup, this may need
updating (see `content.js`).

## Install (unpacked, since this isn't published to the Chrome Web Store)

1. Open `chrome://extensions`
2. Toggle "Developer mode" on (top right)
3. Click "Load unpacked"
4. Select this folder (`google-docs-zoom-extension`)

That's it — no popup or icon, it just runs in the background.

## Changing the zoom level

Edit `TARGET_ZOOM_TEXT` in `content.js` (e.g. `"150%"`) and click the
reload icon for the extension on `chrome://extensions`.
