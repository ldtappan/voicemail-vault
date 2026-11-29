# Voicemail Vault

**Keep the voices that matter.**

Voicemail Vault is a simple, private place to save voicemails you never want to lose. That could be a birthday message from Grandma, a "just calling to say I love you" from a parent, or a message from someone who's no longer with us. Phones get replaced, accounts close, and voicemails disappear. The Vault keeps them safe and lets you play them back whenever you want.

👉 **Try it now:** [ldtappan.github.io/voicemail-vault](https://ldtappan.github.io/voicemail-vault/)

There's nothing to install and no account to create. Just open the link in your web browser.

---

## The idea behind it

Voicemail Vault was my uncle **Donald "Donny"**'s idea. He saw how easily these precious recordings can vanish, and he wanted a way to hold onto them for good. This project is his idea brought to life, and he decides where it goes next.

---

## What you can do

- **Save voicemails.** Drag an audio file into the Vault or choose one from your device. Most common formats work (MP3, M4A, WAV, and more). You can also record a message right in the browser.
- **Add the story behind each message.** Note who called, how they're related to you, the date, a transcript, and your own notes or memories.
- **Organize.** Sort messages into collections, add tags, and mark your most precious ones as favorites.
- **Find anything fast.** Search by name, date, notes, or anything else you've written.
- **Listen.** Each message shows its own waveform, so you can see the shape of the voice and jump to any moment.
- **Back up your whole vault.** Save everything, audio included, as one backup file. You can restore it later on the same device or a new one.

---

## Your messages stay private

Everything you add stays **on your own device, in your browser.** Nothing is uploaded to the internet, and nobody else can see or hear your messages.

That also means **the backup file is your safety net.** If you clear your browser data, switch browsers, or get a new device, your vault won't come along automatically. Click **Back up** from time to time and keep that file somewhere safe, like your email, a USB drive, or a cloud folder.

---

## How to get a voicemail off your phone

**iPhone:** Open the Phone app → Voicemail → tap the message → tap the share button (the square with an arrow) → save to Files or email it to yourself.

**Android:** Steps vary by phone and carrier. Look for a **Save**, **Export**, or **Share** option when you open the voicemail. If you don't see one, your carrier's voicemail app may have it.

Once the audio file is on your computer, drag it into the Vault.

---

## Tips

- Works in any modern browser (Chrome, Safari, Firefox, Edge) using the link above.
- Recording in the browser requires the secure (https) link above.
- If you save a copy of the page to your computer and open it from there, use Firefox. Chrome blocks storage for files opened that way.

---

## Feedback

This is an early version, and we're testing it with a small group first. If something is confusing, broken, or missing, please let us know. Your feedback will shape what comes next.

---

## For the technically curious

The whole app is one self-contained `index.html` file, with no build step, no server, and no outside dependencies. Audio and details are stored in the browser's IndexedDB, and backups are a single portable JSON file.
