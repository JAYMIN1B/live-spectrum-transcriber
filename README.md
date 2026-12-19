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

## Version 5
- Chrome built-in Gemini Nano is the main AI answer provider and needs no API key.
- Gemini API key is kept only as a fallback for Hindi/Hindi-English mixed questions or when Nano is unavailable.
- Question detection now handles lead-ins such as “So, what is soft computing?” and “Students, tell me what is soft computing?”
- Repeated questions reuse the previous answer instead of calling AI again.
- Incomplete one-word answers are retried with a stronger complete-answer prompt.
- Version 4 is preserved in `older-versions/version-4/`.

## Version 6
- Separate tabs: Live Transcript only, Questions & Answers only, Transcript + Q&A together, and big Live Captions.
- Live local text-file auto-save after choosing a `.txt` file once in Chrome.
- Browser backup with restore button.
- Simple conversation-style changes are recorded in `CHANGES.txt`.
- Version 5 is preserved in `older-versions/version-5/`.


## Version 7
- Upload college PDF(s) in Questions & Answers; AI searches PDF text first.
- Green answer = from uploaded PDF, with file/page source. Red answer = generated outside PDF.
- PDF text chunks are saved in browser IndexedDB for reuse.
- Live Captions uses the same normal text size as Live Transcript.
- Transcript is grouped under big highlighted date headings, with time on each line.
- Version 6 is preserved in `older-versions/version-6/`.


## Version 8
- Study-file upload supports PDF, PPTX, PPT (best-effort text extraction), TXT, and XML.
- Auto-save controls moved to Settings. Choose Documents once (Desktop second choice); every Start creates `Live Spectrum Transcriber/YYYY-MM-DD/Start listening N - HH-MM-SS.txt` and saves live.
- Browser backup restore is in Settings.
- Futuristic glass/neon UI.
- Version 7 is preserved in `older-versions/version-7/`.
