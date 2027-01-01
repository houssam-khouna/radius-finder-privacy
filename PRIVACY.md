# Radius Finder privacy policy

Version 1.0.0 · January 1, 2027

## Page inspection

When you activate Radius Finder, it runs in the current tab and in embedded frames that the browser allows it to access. It uses pointer positions, clicks, element dimensions, computed CSS styles and changes to the page structure to locate corners and show their radius. This processing takes place in your browser.

## Clipboard

Clicking an inspected corner asks the browser to write the CSS radius value to your clipboard. This can replace the current clipboard contents. Radius Finder does not read your clipboard. Your browser and operating system control what happens to copied values after that.

When an embedded MDN example blocks clipboard writes, Radius Finder passes the selected CSS value and example origin through its extension worker to the active MDN page in the same tab. The extension checks the origin and requests the clipboard write there. This exchange stays in the browser.

## Optional MDN examples

On developer.mozilla.org, Radius Finder checks the embedded example's address to identify its hosting site. It passes that site's origin to the extension's background worker to check existing browser permissions. If you choose **Inspect MDN example**, it requests browser access to the specific HTTPS subdomain of mdnplay.dev that hosts the example. You can decline and continue inspecting the surrounding page.

MDN may use a different subdomain for a later example. The browser manages any permissions you grant. You can review or revoke them in the browser's extension settings.

## Retention and sharing

Radius Finder keeps inspection state in memory while it runs. Choose **Exit Radius Finder** or toggle the toolbar action to stop inspection and remove the overlays. Exiting leaves browser-managed permissions and clipboard contents under your control.

Radius Finder does not save a history of inspected pages or values, send inspection data to the developer or third parties, or use advertising or analytics services.
