# NeuralReader - Chrome Web Store Listing Copy (paste-ready)

Status: PREPARATION ONLY. NeuralReader is not listed in the Chrome Web Store
yet. Everything below is drafted to paste into the Developer Dashboard.

## Store listing tab

**Title** (comes from manifest.json `name`):
NeuralReader | Sovereign Core

**Summary** (short description, from manifest `description` - recommended
replacement for the current manifest text):

> Reads highlighted web text aloud and turns your voice into text.
> Local-first, no account, no subscription.

**Category:** Accessibility
**Language:** English (United States)

**Detailed description:**

> NeuralReader | Sovereign Core V3.4 is a local-first audio interface for
> Chrome. Highlight any text on a page, press Alt+R or hit READ, and
> NeuralReader reads it out loud. That's it - it's already set up, you don't
> have to juggle a bunch of buttons.
>
> WHAT IT DOES
> - Reads what you highlight - select text, press Alt+R, or right-click and
>   choose "NeuralReader: Read Selection"
> - Reads what you paste - type or paste text into the box and hit READ
> - Talk instead of typing - tap the mic and speak, your words appear in
>   the box
> - Pick your voice - choose from the voices on your computer, local or
>   online
> - Change the speed - slide it slower or faster, 0.5x to 3.0x
> - Stop anytime - tap the stop button to stop reading
> - Minimize and keep listening - close the popup and the reading keeps
>   going in the background
> - Pop it out - open NeuralReader in its own window you can drag around,
>   resize, and keep up while you read
> - Remembers your settings - your speed and voice are saved for next time
>
> Long passages are read in sentence-sized pieces, so long articles and
> documents read smoothly without hanging.
>
> LOCAL-FIRST
> Reading runs through Chrome's own text-to-speech voices on your machine.
> There is no NeuralReader account, no sign-up, and no analytics. Your
> settings stay in Chrome's local storage on your device. Speech-to-text
> uses Chrome's built-in Web Speech API. See the privacy policy for the
> full details.
>
> PRICE - $2.99 ONE-TIME
> NeuralReader is $2.99, one time, sold by Joseph Rocco Peransi. Google no
> longer collects payments in the Chrome Web Store, so you buy through the
> seller's Stripe checkout:
> https://buy.stripe.com/eVq8wH5jSaPM7zEgA8e3e00
> Pay once - no subscription. The extension installs free from the store;
> buying supports the developer and is how NeuralReader is sold. There is
> no license key.
>
> Support: peransiscript@gmail.com

**Official URL:** (optional - velora3ai.ai when live)
**Support URL:** https://github.com/PascalKeeper/Neural-Reader-VER-3.4/issues

## Privacy practices tab

**Single purpose statement** (paste verbatim):

> NeuralReader's single purpose is to convert text to speech and speech to
> text for the user: it reads highlighted or pasted web text aloud using
> Chrome's text-to-speech voices, and transcribes the user's spoken words
> into text in its popup.

**Permission justifications** (paste one per field in the dashboard):

- **activeTab:** "NeuralReader acts only on the tab the user is currently
  viewing, and only when the user invokes it (opening the popup, pressing
  Alt+R, or choosing the context-menu item). activeTab gives temporary
  access to that one tab so the extension can read the user's current text
  selection for text-to-speech. No background access to tabs is used."

- **scripting:** "Used only to run a single function on the active tab -
  window.getSelection().toString() - when the user opens the popup, presses
  Alt+R, or clicks the 'Read Selection' context-menu item. This retrieves
  the text the user has highlighted so it can be read aloud. No scripts are
  injected for any other purpose and no page content is modified."

- **tts:** "Core function. NeuralReader speaks the user's selected or
  pasted text aloud through chrome.tts, using the voice and speed the user
  chooses, and stops speech when the user taps Stop. Long text is split
  into sentence-sized chunks and spoken in sequence."

- **storage:** "Saves the user's own preferences - reading speed, chosen
  voice, speech-recognition language, and chosen microphone - in
  chrome.storage.local on the user's device only, so settings persist
  between sessions. No user data is stored remotely."

- **contextMenus:** "Adds one right-click item, 'NeuralReader: Read
  Selection', shown only when text is selected. Clicking it reads the
  selected text aloud. No other menu items are created."

- **windows:** "Powers the POP OUT button, which opens the NeuralReader
  popup as a small standalone window (360x540) the user can move and keep
  open while reading. No other windows are created."

- **audioCapture - DO NOT PASTE A JUSTIFICATION. REMOVE THIS PERMISSION.**
  The current code never calls the chrome.audioCapture API: microphone
  access is handled by Chrome's Web Speech API and the Settings page.
  A permission with no matching feature is a common rejection reason.
  Remove "audioCapture" from manifest.json before zipping (see
  STORE_SUBMISSION.md). If it is ever genuinely needed later, add it back
  in that version with its justification.

- **Host permission <all_urls>:** "NeuralReader's scripting call must work
  on whatever page the user is currently reading - news sites, documents,
  study material - when the user invokes it. The only script ever run is
  window.getSelection().toString() on the active tab to fetch the text the
  user highlighted. Nothing is read in the background and no page is
  modified."
  NOTE: keeping <all_urls> triggers Google's in-depth review and a longer
  wait. Before submitting, test a build with this line removed - popup,
  Alt+R and context-menu invocation all go through activeTab, and if
  selection reading still works everywhere you test, submit WITHOUT
  <all_urls> and delete this justification.

**Remote code declaration:** No. All JavaScript is inside the package.
No remotely hosted code, no eval, no external scripts.

**Data use disclosures** (dashboard checkboxes):
- Website content: YES - the text the user selects or pastes, processed for
  text-to-speech. It is not transmitted to the developer.
- Audio recordings: YES - the user's voice when they tap the microphone,
  transcribed by Chrome's Web Speech API. NeuralReader does not store or
  transmit audio itself.
- Personally identifiable information: NO (the extension collects none;
  Stripe handles purchase details outside the extension).
- Web history: NO. User activity: NO. Location: NO. Health/financial/auth
  data: NO.
- Certify all three Limited Use statements: data is not sold or transferred
  except as necessary for the single purpose; not used for unrelated
  purposes; not used for creditworthiness or lending.

**Privacy policy URL:** host PRIVACY_POLICY.md as a public web page first
(GitHub Pages on this repo is the fastest route) and paste that URL here.
A raw repo file link is not a substitute for a hosted page.

## Distribution tab

- Visibility: Public
- Regions: All regions
- Pricing: the store no longer handles payments - nothing to set. The
  $2.99 purchase happens at the Stripe link in the description.

## Test instructions tab (paste)

> No account or credentials are needed. To test: (1) open any article page,
> highlight a paragraph, right-click and choose "NeuralReader: Read
> Selection" - the text is read aloud. (2) Or press Alt+R with text
> selected. (3) Or open the popup, paste text, and press READ. Voice input
> is optional: tap the mic button in the popup and speak; Chrome will ask
> for microphone permission. Settings (gear icon) lets you choose a
> microphone and recognition language.
