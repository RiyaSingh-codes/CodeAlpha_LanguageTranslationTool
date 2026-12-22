<h1 align="center">🌐 Language Translation Tool</h1>

<p align="center">
  A simple web app that translates text between languages using a third-party translation API.<br/>
  <b>CodeAlpha Artificial Intelligence Internship - Task 1</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-ES6-yellow?logo=javascript" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-orange?logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-blue?logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/API-MyMemory-green" alt="MyMemory API" />
</p>

---

## 📸 Screenshots

| Translator interface | Translation result |
|---|---|
| ![Translator interface](screenshots/home.png) | ![Translation result](screenshots/result.png) |

---

## ✨ Features

- 🔤 Enter text and choose the source and target languages
- 🌍 12 languages including English, Hindi, Spanish, French, German and Japanese
- 🔁 Swap languages with one click
- 📋 Copy button to copy the translated text
- 🔊 Text-to-speech to listen to the translation
- 🛟 Error handling for empty text, same language, long text and daily limit reached

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Language | JavaScript (ES6) |
| Interface | HTML, CSS |
| Translation | MyMemory Translation API |
| Browser APIs | Fetch, Clipboard, Web Speech (SpeechSynthesis) |

## ⚙️ How It Works

1. The user types text and picks the source and target languages.
2. JavaScript sends a request to the MyMemory API with the text and the language pair.
3. The API returns the translated text as JSON.
4. The page shows the translation, with options to copy it or hear it.

## 📁 Project Structure

```
CodeAlpha_LanguageTranslationTool
├── index.html     # page, styling and logic
├── README.md
└── screenshots/   # images used in this README
```

## 🚀 How to Run

1. Clone the repository
2. Open `index.html` in a browser (no installation needed)

## ⚠️ Limitations

- The free MyMemory API has a daily character limit and accepts only short text (about 500 bytes) per request.
- Translations are machine generated, so they may not be perfect for long or complex sentences.