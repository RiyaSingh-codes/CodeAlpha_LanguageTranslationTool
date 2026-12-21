# Language Translation Tool

A simple web app that translates text between languages using a third-party translation API (MyMemory). Built as part of the CodeAlpha Artificial Intelligence Internship (Task 1).

## Features
- Enter text and choose source and target languages
- Text is sent to the MyMemory Translation API and the translated text is shown on screen
- Swap languages with one click
- Copy button to copy the translated text
- Text-to-speech to listen to the translation
- Basic error handling (empty text, same language, text too long, daily limit reached)

## Tech Stack
- HTML, CSS, JavaScript
- MyMemory Translation API (`api.mymemory.translated.net`)
- Browser APIs: Fetch, Clipboard, Web Speech (SpeechSynthesis)

## How It Works
1. The user types text and picks the source and target languages.
2. JavaScript sends a request to the MyMemory API with the text and the language pair.
3. The API returns the translated text as JSON.
4. The page shows the translation, with options to copy it or hear it.

## How to Run
1. Clone the repository
2. Open `index.html` in a browser (no installation needed)

## Note
The free MyMemory API has a daily character limit and accepts up to about 500 bytes of text per request.