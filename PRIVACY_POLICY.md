# NeuralReader Privacy Policy

**Product:** NeuralReader | Sovereign Core (Chrome extension, version 3.4)
**Developer:** Joseph Rocco Peransi
**Contact:** peransiscript@gmail.com
**Last updated:** November 26, 2026

NeuralReader is a local-first audio interface. It reads text aloud and turns
your voice into text. This policy explains exactly what data the extension
touches, what stays on your device, and the two cases where Chrome itself
sends data to a speech service.

## What NeuralReader collects

NeuralReader does **not** collect, store on a server, sell, or share your
personal data. The developer operates no server that receives your browsing
content, your selected text, or your voice.

The extension has no user accounts, no analytics, no advertising, and no
tracking of any kind.

## Data stored on your device only

Your settings are saved in Chrome's local extension storage
(`chrome.storage.local`) on your own device, and nowhere else:

- Reading speed (rate)
- Chosen voice
- Speech-recognition language
- Chosen microphone

You can delete this data at any time by removing the extension or clearing
its storage in Chrome's extension settings.

## Text you ask it to read

Text you highlight on a page, or paste into the popup, is passed to Chrome's
built-in text-to-speech engine (`chrome.tts`) and spoken aloud.

- If you choose a **local voice** (marked [Loc] in the voice list), speech is
  synthesized on your device and the text does not leave your machine.
- If you choose a **network voice** (marked [Net]), Chrome sends the text to
  that voice's provider (for example, Google or Microsoft) to synthesize the
  audio. That transfer is performed by Chrome and the voice provider, not by
  NeuralReader, and is covered by the provider's own privacy policy.

NeuralReader itself never transmits the text you read to the developer or to
any third party, and never keeps a copy of it.

## Voice input (speech-to-text)

When you tap the microphone button, NeuralReader uses Chrome's Web Speech
API (`webkitSpeechRecognition`) to transcribe your speech into the popup's
text box.

- Your microphone is only activated when you tap the microphone button, or
  when you open Settings to choose a microphone and language.
- Speech recognition is performed by Chrome's Web Speech API service. Audio
  may be processed by Google's speech-recognition servers, as with any use
  of Chrome's built-in speech recognition. NeuralReader does not record,
  store, or transmit your audio itself.
- The transcript appears only in the popup text box on your device. It is
  not saved after you close the popup unless you keep it there yourself.

## Page access

NeuralReader reads the text you have selected on the active tab only when
you invoke it: by opening the popup, pressing Alt+R, or choosing
"NeuralReader: Read Selection" from the right-click menu. It does not read
pages in the background, does not monitor your browsing, and does not collect
your browsing history.

## Payment

NeuralReader costs $2.99 as a one-time purchase, paid through Stripe at the
seller's checkout link. Google does not process payments for the Chrome Web
Store.

- Card payments are processed entirely by Stripe. NeuralReader never sees,
  handles, or stores your card details.
- Stripe shares order information (such as your name and email address)
  with the seller so the purchase can be supported. The seller uses that
  information only to respond to support and refund requests.
- Stripe's handling of your payment data is covered by Stripe's privacy
  policy at https://stripe.com/privacy

## Data sharing

The developer does not sell or transfer user data to third parties, does not
use user data for advertising, and does not use user data for any purpose
unrelated to NeuralReader's single purpose of reading text aloud and
transcribing speech.

## Children

NeuralReader is a general-purpose reading tool and is not directed at
children under 13.

## Changes to this policy

If this policy changes, the updated version will be posted at the same URL
with a new "Last updated" date before the change takes effect.

## Contact

Questions about this policy or about a purchase:
Joseph Rocco Peransi - peransiscript@gmail.com
