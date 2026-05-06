# 🧠 StudyMind AI — Intelligent Study Assistant

> **AI & Prompt Engineering Final Project** · Built with Claude Sonnet 4 · RAG Architecture

[![Made with Claude](https://img.shields.io/badge/Powered%20by-Claude%20Sonnet%204-7c6af7?style=flat-square)](https://anthropic.com)
[![HTML](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-f7c46a?style=flat-square)]()
[![RAG](https://img.shields.io/badge/Architecture-RAG-6af7c4?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

---

## 🎯 Project Overview

**StudyMind AI** is a browser-based intelligent study assistant that implements **Retrieval-Augmented Generation (RAG)** without a backend. Students upload their lecture notes, textbooks, or any study material — and the app injects that content directly into Claude's context window, enabling hyper-precise, grounded answers specific to their curriculum.

This project demonstrates:
- ✅ **Real-world Prompt Engineering** — dynamic system prompts that adapt to loaded context
- ✅ **RAG Pattern** — document injection into LLM context for grounded responses
- ✅ **Conversation Memory** — full multi-turn dialogue history management
- ✅ **No backend required** — pure client-side, deployable anywhere

---

## ✨ Features

| Feature | Description |
|---|---|
| 📄 **Document Upload** | Upload TXT, MD files directly into AI context |
| ✏️ **Paste Content** | Paste lecture notes or paragraphs instantly |
| 💬 **Multi-turn Chat** | Full conversation memory across turns |
| ⚡ **Quick Actions** | One-click: Summarize, Quiz, Flashcards, Mind Map, Critique |
| 📊 **Session Stats** | Live stats: messages sent, docs loaded, context usage % |
| 🎨 **Beautiful UI** | Dark-mode, responsive, accessible design |
| 🔑 **Secure API** | Key stored in localStorage — no server, no leaks |

---

## 🏗️ Architecture & How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                     STUDYMIND AI — FLOW                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   [Student uploads docs]                                        │
│          │                                                      │
│          ▼                                                      │
│   [Documents stored in JS array]                                │
│          │                                                      │
│          ▼                                                      │
│   [User sends a question]                                       │
│          │                                                      │
│          ▼                                                      │
│   ┌──────────────────────────────────┐                          │
│   │      PROMPT ENGINEERING LAYER    │                          │
│   │  ┌────────────────────────────┐  │                          │
│   │  │      System Prompt         │  │                          │
│   │  │  - AI Persona & Behavior   │  │                          │
│   │  │  - Injected Documents      │  │  ◄── RAG happens here   │
│   │  │  - Response Guidelines     │  │                          │
│   │  └────────────────────────────┘  │                          │
│   │  ┌────────────────────────────┐  │                          │
│   │  │  Conversation History      │  │  ◄── Memory management  │
│   │  │  [user, assistant, user…]  │  │                          │
│   │  └────────────────────────────┘  │                          │
│   └──────────────────────────────────┘                          │
│          │                                                      │
│          ▼                                                      │
│   [Claude Sonnet 4 API] → [Response rendered in UI]             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Prompt Engineering Design

The system prompt is **dynamically constructed** at runtime:

```javascript
function buildSystemPrompt() {
  let system = `You are StudyMind AI — an expert educational assistant...
  [persona + behavior instructions]`;

  if (documents.length > 0) {
    system += `\n\n═══ STUDENT'S KNOWLEDGE BASE ═══\n`;
    for (const doc of documents) {
      system += `--- Document: ${doc.name} ---\n${doc.content}\n\n`;
    }
    system += `Base your answers primarily on this content.`;
  }

  return system;
}
```

**Why this is good prompt engineering:**
1. **Role assignment** — Clear persona keeps responses educational and encouraging
2. **Context injection** — Documents are labeled and separated for clarity
3. **Behavioral constraints** — Explicit instructions on format, depth, and grounding
4. **Graceful degradation** — Works without documents too (falls back to general knowledge)

---

## 🚀 Quick Start

### Option 1: Open Directly (Easiest)
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/studymind-ai.git
cd studymind-ai

# Open in browser — no build step needed
open index.html
```

### Option 2: Serve Locally
```bash
# Python
python -m http.server 8080

# Node.js
npx serve .

# Then open: http://localhost:8080
```

### Option 3: Deploy to GitHub Pages
1. Go to repo **Settings → Pages**
2. Set source to `main` branch, `/ (root)`
3. Your app is live at `https://username.github.io/studymind-ai`

---

## 🔑 Setup

1. Get your Anthropic API key from [console.anthropic.com](https://console.anthropic.com)
2. Open the app → paste your key in the **"API Configuration"** panel
3. Click **Connect**
4. Upload your study material or paste text
5. Start learning! 🎉

> **Security:** Your API key is only stored in your browser's localStorage. It's never sent anywhere except directly to `api.anthropic.com`.

---

## 📚 Prompt Engineering Techniques Used

### 1. System Prompt with Dynamic Context Injection (RAG)
The system prompt is rebuilt on every message, injecting all uploaded documents. This is the RAG pattern without a vector database — suitable for classroom-scale content.

### 2. Persona Engineering
```
"You are StudyMind AI — an expert educational assistant...
Patient, encouraging, and clear..."
```
Careful persona design ensures consistent tone and appropriate depth of explanation.

### 3. Preset Prompt Templates
Six carefully engineered prompt templates for common study tasks:

| Template | Purpose |
|---|---|
| Summarize | Structured extraction of main points |
| Quiz Me | 10 questions with mixed formats + answers |
| Explain | Beginner-friendly explanation with analogies |
| Flashcards | 15 Q/A pairs in consistent format |
| Mind Map | Hierarchical text representation |
| Critique | Critical analysis for deeper understanding |

### 4. Conversation Memory Management
Full history is maintained and sent with each request, enabling:
- Follow-up questions ("Can you explain point 3 more?")
- Context-aware clarifications
- Progressive learning within a session

### 5. Context Window Management
```javascript
const MAX_CONTEXT_CHARS = 80000;
// Documents are truncated if they exceed limit
// Users see a live "Context %" indicator
```

---

## 🗂️ Project Structure

```
studymind-ai/
│
├── index.html          # Complete app (single file — no dependencies)
├── README.md           # This file
├── LICENSE             # MIT License
│
└── docs/
    ├── architecture.md # Detailed architecture notes
    ├── prompts.md      # All system prompts documented
    └── screenshots/    # Demo screenshots
```

---

## 🧪 Example Use Cases

**Case 1: Exam Prep**
1. Upload PDF lecture slides (converted to TXT)
2. Click "Quiz Me" → get 10 targeted questions
3. Ask follow-ups: *"Explain why answer 3 is correct"*

**Case 2: Concept Clarification**
1. Paste a confusing paragraph from a textbook
2. Ask: *"Explain this like I'm 5"*
3. Ask: *"Give me 3 real-world examples"*

**Case 3: Study Notes**
1. Upload all your notes
2. Click "Summarize" → structured overview
3. Click "Flashcards" → export and study

---

## 🔬 Technical Decisions & Tradeoffs

| Decision | Reason |
|---|---|
| **Single HTML file** | Zero setup friction, anyone can run it |
| **No vector DB** | RAG via direct injection is sufficient for ≤80K chars of study material |
| **localStorage for API key** | Simplest secure option without a backend |
| **claude-sonnet-4** | Best balance of speed, intelligence, and cost for educational Q&A |
| **Full history per request** | Ensures coherent multi-turn conversations |

---

## 🎓 Learning Outcomes Demonstrated

- **RAG (Retrieval-Augmented Generation)** — document context injection
- **Prompt Engineering** — dynamic system prompts, persona design, template engineering
- **Conversation Management** — multi-turn history with context limits
- **LLM API Integration** — Anthropic API, streaming-ready architecture
- **Frontend Development** — responsive UI, file handling, markdown rendering

---

## 🔮 Future Improvements

- [ ] **PDF text extraction** via PDF.js for native PDF support
- [ ] **Vector embeddings** (Chroma, Pinecone) for true semantic retrieval at scale
- [ ] **Export chat** to PDF or Markdown
- [ ] **Highlight mode** — underline which doc passage answered the question
- [ ] **Spaced repetition** — track which flashcards to review
- [ ] **Multi-user** support with backend (Supabase / Firebase)

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 👤 Author

**[Your Name]**  
AI & Prompt Engineering Course — Final Project  
[Your University] · [Year]

---

*Built with ❤️ using Claude Sonnet 4 by Anthropic*
