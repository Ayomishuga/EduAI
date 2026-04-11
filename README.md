# EduAI — Smart Learning for Every Student 🎓

> An AI-powered educational app that explains any concept in English, Yoruba, Hausa, Igbo, and Nigerian Pidgin — with quizzes, offline lessons, and voice input.

---

## What It Does

EduAI is a mobile-first educational web app built for Nigerian secondary school students, which is going to be updated soon to be used for tertiary institutions as well. It connects to the Claude AI API to explain any concept — from photosynthesis to calculus to Bernoulli's principle — in simple, relatable language. Students can interact in their local language, test themselves with AI-generated quizzes, and access preloaded lessons even without internet.

---

## Features

- 🤖 **AI Tutor** — Ask any question and get a clear, step-by-step explanation
- 🌍 **Multilingual** — Responds in English, Yoruba, Hausa, Igbo, and Nigerian Pidgin
- 📝 **Revision Tool** — Enter any topic to get an AI-generated summary and 5-question quiz
- 📚 **Offline Library** — 8 preloaded lessons available without internet (Science, Maths, English, History)
- 🎤 **Voice Input** — Speak your question instead of typing
- ⚡ **Offline Mode** — Cached responses and preloaded content work without a connection
-     **Visualization** - Explains any concepts by visualizing it 

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript (vanilla) |
| AI Backend | Anthropic Claude API (`claude-sonnet-4-20250514`) |
| Voice Input | Web Speech API (built into browsers) |
| Fonts | Google Fonts (Syne + DM Sans) |
| Hosting | Any static host (GitHub Pages) |

---

## Getting Started

### 1. Clone or Download the Project

```bash
git clone https://github.com/yourusername/eduai.git
cd eduai
```

Or simply download the `index.html` file directly.

### 2. Get a Claude API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up or log in
3. Click **API Keys** → **Create Key**
4. Copy your key (starts with `sk-ant-api03-...`)
5. Add a payment method under **Billing** to activate the key

### 3. Add Your API Key

Open `index.html` and find this line near the top of the `<script>` section:

```javascript
const API_KEY = '';
```

Replace it with your key:

```javascript
const API_KEY = 'sk-ant-api03-your-key-here';
```

### 4. Run the App

**Option A — VS Code Live Server (Recommended):**
1. Install the Live Server extension in VS Code
2. Right-click `index.html` → Open with Live Server
3. App opens at `http://localhost:5500`

**Option B — Python (No VS Code needed):**
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

> ⚠️ Do NOT open the HTML file directly by double-clicking it — the browser will block API calls due to CORS security rules.

---

## Supported Languages

| Language | Code Used |
|---|---|
| English | `English` |
| Yoruba | `Yoruba` |
| Hausa | `Hausa` |
| Igbo | `Igbo` |
| Nigerian Pidgin | `Nigerian Pidgin` |

Switch languages using the dropdown in the top-right of the AI Tutor screen.

---

## Offline Library — Preloaded Lessons

The following lessons are available without internet:

| Subject | Topic |
|---|---|
| Science | Photosynthesis |
| Science | The Water Cycle |
| Science | Electricity Basics |
| Maths | Fractions & Decimals |
| Maths | Pythagoras Theorem |
| Maths | Statistics & Data |
| English | Essay Writing |
| History | Nigerian Independence |

---

## Project Structure

```
eduai/
└── index.html      ← Entire app (HTML + CSS + JavaScript in one file)
```

The entire app lives in a single HTML file — no build tools, no frameworks, no installation required.

---

## How the AI Integration Works

When a user sends a message, the app calls the Anthropic Claude API directly from the browser:

```javascript
const response = await fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': API_KEY,
    'anthropic-version': '2023-06-01',
    'anthropic-dangerous-direct-browser-access': 'true'
  },
  body: JSON.stringify({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 600,
    system: '...tutor instructions...',
    messages: chatHistory
  })
});
```

The system prompt instructs Claude to respond as a Nigerian secondary school tutor in the selected language.

---

## Known Limitations

- **Igbo and Pidgin TTS** — Browser-native text-to-speech has limited support for these languages; English voice is used as fallback
- **API costs** — Each message costs a small amount (typically less than $0.01). A full session costs well under $0.10

---

## Roadmap

- [ ] Visual concept animations (p5.js integration)
- [ ] Text-to-speech for all 4 Nigerian languages
- [ ] Expand offline library to 50+ lessons
- [ ] Progress tracking and student profiles
- [ ] Teacher dashboard

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## License

MIT License — Copyright 2026 [Scholar Team - 01 BNI Hackathon].

---

## Acknowledgements

- [Anthropic](https://anthropic.com) — Claude AI API
- [Google Fonts](https://fonts.google.com) — Syne & DM Sans typefaces
- [Anthropic Claude](https://claude.ai) — AI assistant used during development
- Built with ❤️ by [Scholar Team - 01 BNI Hackathon]for Nigerian students

> Built by Scholar Team -01 _Build Nigeria Initiative AI Hackathon Challenge (BNI AI Hackathon)