# Clear Feed – Hide Promoted Posts

A free browser extension for Chrome, Brave and Edge. It hides sponsored posts, "Suggested for you" posts and the sponsored box in the right column of your Facebook feed. On Marketplace it can keep local listings only.

- Runs entirely in your browser. It collects no data and makes no network requests.
- Privacy policy: [privacy-policy.html](privacy-policy.html) (also published at https://deanbp1225.github.io/clear-feed/privacy-policy.html)
- Chrome Web Store ID: `gffgencnmlkkmmcemjkpijiehfjmoidn`
- Support: deanpostings95@gmail.com
- Optional tips: https://paypal.me/deanbp1225

## Version 1.6.2

Clear Feed **1.6.2** is the current extension source in this repository.

This release fixes detection of Facebook ad labels that are drawn with deep or delayed SVG `<use>` chains. Facebook often paints "Sponsored" / "Ad" through nested references such as `<use href="#A">` → `<svg id="A"><use href="#B">` → … → `<text>Sponsored</text>`, and may insert or discard those nodes after the post first appears. Version 1.6.2 follows those chains (up to 64 hops, with a cycle guard), caches short label text by element ID when Facebook later removes the target, and re-queues every referrer when a hidden SVG symbol or `aria-labelledby` target shows up late.

## Extension source

Unpacked Chrome extension files live in [`extension/`](extension/):

| File | Role |
| --- | --- |
| `extension/manifest.json` | Manifest V3, version `1.6.2` |
| `extension/content.js` | Facebook feed and right-rail hiding |
| `extension/marketplace-local.js` | Marketplace local-only helpers |
| `extension/popup.html`, `popup.js`, `popup.css` | Toolbar popup and settings |
| `extension/icons/` | 16, 48 and 128 px icons |

To load it locally: open `chrome://extensions`, enable Developer mode, choose **Load unpacked**, and select the `extension/` folder.

GitHub Pages continues to serve `privacy-policy.html` from the repository root. That file and the Pages layout are unchanged.

Not affiliated with Meta Platforms, Inc.
