# NeuralReader - Chrome Web Store Submission Notes

Status: PREPARATION ONLY. Nothing in this file has been submitted or
published. NeuralReader is not listed in the Chrome Web Store yet.

## Files prepared for the submission

| File | State |
| --- | --- |
| `manifest.json` (updated in repo) | Icons wired in (`icons` + `action.default_icon`). Version stays 3.4. Permissions unchanged - two decisions below still open. |
| `icons/icon16.png`, `icon32.png`, `icon48.png`, `icon128.png` | GENERATED and ready, but NOT in this repo yet. The GitHub connector used to push this pack can only push text files, so the PNGs are held with the submission pack. Add them by uploading the `icons/` folder through the GitHub web UI (Add file > Upload files) or a local git push, before zipping. Artwork: cyan book with sound waves and neural nodes on deep navy (#0f172a), matching the popup. The 128px file doubles as the store icon. |
| `PRIVACY_POLICY.md` (in repo) | Full draft. Still needs a public hosted URL (GitHub Pages on this repo, or velora3ai.ai) for the dashboard's privacy policy field. |
| `STORE_LISTING.md` (in repo) | Paste-ready listing copy, single-purpose statement, per-permission justifications, data-use answers, test instructions. |
| `store-assets/screenshot-*.png` | NOT captured yet. Need 3-5 real screenshots at 1280x800 (shot list below). Do not submit without at least one. |
| Promo tiles 440x280 / 1400x560 | Optional. Not made yet. Only needed for store featuring. |

## Two permission decisions before zipping

1. **Remove `audioCapture`.** No code in the extension calls
   chrome.audioCapture. Unused permissions are a leading rejection cause.
   Delete it from `permissions` in manifest.json.
2. **Test dropping `<all_urls>`.** All selection reading goes through
   user-invoked activeTab paths (popup open, Alt+R command, context menu).
   Build a test zip without `host_permissions`, Load Unpacked, and test
   read-selection on several sites. If it works, submit without it -
   broad host permissions trigger in-depth review and add days to weeks.
   If it fails anywhere, keep it and use the justification in
   STORE_LISTING.md.

Also leave `scripts/` (authorship check) and the `.md` files out of the
upload zip, and drop the undeclared, effectively empty `content.js` from
the zip. The zip should contain only: manifest.json, background.js,
popup.html, popup.js, options.html, options.js, and the icons/ folder,
with manifest.json at the zip root (not inside a subfolder).

## Screenshot shot list (1280x800 PNG, square corners, no padding)

1. An article page with a paragraph highlighted and the NeuralReader popup
   open over it.
2. The popup close-up on a plain background, text in the box, voice list
   visible.
3. The Settings page (microphone and language choices).
4. (Optional) The popped-out NeuralReader window beside an article.
5. (Optional) The right-click menu showing "NeuralReader: Read Selection".

Capture them from the real extension loaded in Chrome - the store requires
screenshots to show the actual experience.

## Before you press Submit

- Verify the Stripe checkout link actually opens a $2.99 NeuralReader
  checkout in a private/incognito window:
  https://buy.stripe.com/eVq8wH5jSaPM7zEgA8e3e00
  (An automated page check on Nov 26, 2026 returned an error page for this
  link - that can be a bot block, but confirm it by eye. If it is dead,
  create a fresh payment link in Stripe and update the listing copy and
  README to match.)
- Confirm the developer account's publisher/contact email is verified in
  the dashboard (Account tab) - review stalls without it.
- Host the privacy policy and paste its URL into the Privacy tab.
- Read STORE_LISTING.md once against the final zip so the listing, the
  manifest, and the privacy answers all describe the same build.
