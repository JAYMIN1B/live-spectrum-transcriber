# Live Spectrum Transcriber

Web-based classroom live transcription prototype for MacBook.

## Use
1. Open `index.html` in Chrome, or use the hosted Muse link.
2. Allow microphone permission.
3. Choose **Classroom · Teacher focus**.
4. Press **Start listening**.

## Features
- Wide 20 Hz–20 kHz live spectrum
- Manual low-cut and high-cut frequency controls
- Noise gate and gain
- Classroom teacher-focus preset for fan-noise reduction
- Live timestamped transcript with copy/download

## Limits
Frequency filtering reduces fan rumble and hiss, but cannot fully remove student voices in the same range as the teacher. Stronger separation needs a local Mac app with AI denoise/speaker isolation. Chrome speech recognition may require internet.

## Version 2
- Detects and highlights questions in English, Hindi, mixed Hindi-English, and Gujarati.
- Optional Auto-answer ON/OFF control.
- Gemini answers in English using the user's own API key, entered and saved only in their browser.
- Answer styles: short, easy, detailed, or a custom prompt.
- Version 1 is preserved in `older-versions/version-1/`.

## Version 3
- Added an access-key screen before the dashboard opens.
- Version 2 is preserved in `older-versions/version-2/`.

## Version 4
- Dark graphical dashboard with separate tabs: Live Transcript, Spectrum, Questions & Answers, and Settings.
- Only the selected dashboard section is visible.
- Faster AI answers with less context and answer-length limits.
- Version 3 is preserved in `older-versions/version-3/`.
