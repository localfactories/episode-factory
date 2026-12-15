# Episode Factory

Episode Factory turns a written script into a finished, narrated long-form 4K film for your YouTube channel, with footage matched to the words, on your own Windows PC.

[![Episode Factory demo - a written script becomes a narrated 4K film](docs/img/ef-demo-thumbnail.jpg)](https://youtu.be/CytSaWRcsCs)

▶ [Watch the 3-minute demo](https://youtu.be/CytSaWRcsCs) · 🌐 [Website and free 7-day trial, no card](https://local-factories.com/?utm_source=github&utm_campaign=readme)

---

## What happens after you press Run

- **It reads the whole script first.** It works out the place, the subjects and how the passages connect, finds the
  chapters, and plans the footage from what each passage means rather than from single keywords.
- **Narration in your voice.** You can tune the voice before a film (slower, faster, calmer, warmer) and keep the
  take you like.
  - Every line is transcribed back and checked against the script.
  - Hiccups and long gaps are cut.
  - Only missing or wrong words are recorded again.
- **Footage chosen sentence by sentence.**
  - For every sentence it searches free stock-footage libraries.
  - A vision model on your own card compares the candidate clips side by side and keeps the one that fits the
    words. Footage that does not match the words is refused.
  - Any gap it cannot fill honestly is named in a report.
- **A finished 4K film.**
  - The narration is mastered, the montage is cut to the words, and subtitles run one line per sentence.
  - A final check refuses a film that is not complete.
- **The upload text, written from the finished film:**
  - a title, plus four alternatives to test
  - the full description, with every chapter time
  - the tags
  - a prompt for the thumbnail
- **A clean folder at the end:**
  - the film
  - its subtitles
  - one report covering every shot and every line of the voice
  - the upload text

## Built for real machines

- It reads your card and sets itself up to fit it. How much of the card each step used, as we measured it: [Measured on real hardware](https://local-factories.com/measured#ef).
- The download is a zip of about 20 MB. Right-click the zip, choose Extract All, then double-click INSTALL.bat in the folder it makes. If Windows shows a blue “Windows protected your PC” box, press More info, then Run anyway.
- Updates arrive inside the app, and your films and settings are kept.
- **Nothing is metered.** There are no per-minute voice bills and no credits; everything runs on your own PC.
- Example: a 1 h 54 min film took 3 h 07 min – one film, first run, press to finished 4K file – 30 Sep 2026, version 3.4.0, on our own laptop with a 24 GB NVIDIA card ([watch the video of that run](https://youtu.be/Owo2AyJs0G4)). One run, not a promise of speed. Short films work just as well, because it takes any length.

## What you need

- Windows 10 or 11.
- An NVIDIA RTX graphics card (20 series or newer) with 6 GB of VRAM or higher, in a PC with 16 GB of RAM. It does not run on a Mac.
- About 25 GB on the drive, plus about 55 GB free while a film renders.
- One free footage key, from Pexels or Pixabay. Either one is enough.
- 10-15 seconds of clean speech in a voice you have the rights to.

## Price

One plan: **GBP 18.99 a month or GBP 149 a year, tax included, unlimited films of any length.** Try it free for 7 days first - **no card and no email needed**.
[Download the free trial](https://local-factories.com/?utm_source=github&utm_campaign=readme)

Questions: support@local-factories.com · YouTube: [@local.factories](https://www.youtube.com/@local.factories)

---

<sub>This repository also holds the program's update packages.
- `version.json` names the newest version, and every installed copy checks it once a day.
- The packages under `releases/` are encrypted. They open only from inside a copy downloaded from the website.</sub>
