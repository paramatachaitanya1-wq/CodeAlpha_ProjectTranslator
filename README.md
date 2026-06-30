# Translator Studio 🌎✨

A professional, high-fidelity translation dashboard designed with **React, TypeScript, and Tailwind CSS**, powered by **Gemini 3.5 Flash**. 

This application provides natural language translations, phonetic guides, and contextual nuance alternatives. It also features a built-in **Direct Export Engine** that bundles the entire experience into a single, portable, self-contained `index.html` file (using vanilla HTML, CSS via Tailwind CDN, and JS) that can be run completely standalone or offline in any browser.

---

## 🎨 Key Features

- **Gemini-Powered Translations**: Translates input text into 15+ major global languages with deep context, tone, and idiom matching.
- **AI-Powered Translation Insights**:
  - **Phonetic Guide**: Shows pronunciation help (e.g., Romaji for Japanese, Pinyin for Chinese, or general transliterations).
  - **Contextual Alternatives**: Offers 2-3 alternative translations with exact explanations of their register or nuance (e.g., formal, slang, business).
- **Auto-Detect Language**: Automatically determines the input language using Gemini's semantic model.
- **Dual Engine Architecture**:
  - **Server-Side Integration**: Runs on the containerized Node.js backend using the official `@google/genai` SDK and secure API environment secrets.
  - **Portable HTML Exporter**: Instantly compiles a standalone single-file version using the lightweight *MyMemory API* (free, zero-config) or optional direct browser-to-Gemini API keys.
- **Micro-interactions & UX**:
  - **Text-to-Speech (TTS)**: Listen to native audio pronunciation for both source and translated text.
  - **Keyboard Shortcuts**: Press `Ctrl + Enter` (or `Cmd + Enter`) for rapid translations.
  - **Instant Clipboard Integration**: Visual feedback for copies and one-click text resets.

---

## 🚀 Running the Development Server

The application runs as a full-stack project with an Express server acting as a secure API gateway for the Gemini API.

### 1. Requirements
- Node.js (v18 or higher)
- npm or yarn

### 2. Configure Environment Secrets
Create a `.env` file in the root directory (or use the platform secrets panel in AI Studio) and add your API key:
```env
GEMINI_API_KEY="your-gemini-api-key-here"
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Start Development Mode
To boot the Express API backend and mount the Vite development middleware:
```bash
npm run dev
```
The server will bind to `http://localhost:3000`.

### 5. Production Build
To bundle the frontend assets and compile the TypeScript Express server into a self-contained CommonJS target (`dist/server.cjs`):
```bash
npm run build
npm start
```

---

## 📦 Using the Portable Export Feature

You can easily extract the app for offline or local use:

1. In the Translator Studio dashboard, locate the **Export Portable App** panel on the right.
2. Under the **Download File** tab, click **Download HTML Page**.
3. Save the resulting `translator.html` file anywhere on your computer.
4. **Double-click** the file to run the entire app. It will run in any browser without needing to run `npm install` or configure a Node.js server.
