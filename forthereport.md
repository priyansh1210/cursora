# Cursora

**An AI companion that lives at your cursor.** Select anything on your screen, press one hotkey, and a small chat bubble opens right where your mouse is, with your selection already attached. Ask a question, get the answer as it's written, and put it straight back into your app.

Cursora is a desktop app for **Windows 10 and 11** and **Linux**, built with **Rust** and **React** on the **Tauri 2** framework. It works with AI models running on your own computer or with your own cloud API keys, and it is private by design.

---

## 1. The idea

When you're reading an error in a terminal, a paragraph in a PDF, an email, or code in an editor, asking an AI about it usually means copying the text, switching to a browser tab, pasting it, typing the question, and copying the answer back.

Cursora removes all of that:

1. **Select** the text (or files, or a part of the screen).
2. Press **Ctrl + G**.
3. A **bubble opens at your cursor** with the selection attached. Ask your question.
4. The answer streams in. **Replace** puts it back into the app in place of your selection.

You never leave the app you were working in.

---

## 2. Features at a glance

| Area | What Cursora does |
|---|---|
| Works everywhere | Browsers, editors, terminals, Office, PDF viewers, Electron and Java apps, and files and folders in File Explorer |
| Chat bubble | Opens at the cursor, streams Markdown answers with highlighted code, takes follow-up questions, expands into a full window |
| Write back | **Replace** the selection with the answer, or **Insert** it where the cursor was |
| Quick actions | One-click buttons that suit the app you're in, with Alt + 1 to 6 |
| Snip | Drag a box around anything on screen (an image, a chart, a video frame) and ask about it |
| Skills | 11 built-in slash commands, and your own commands made in seconds |
| Personality | Four ready-made personas, or create your own companion |
| Indian languages | My language, one-click translation, Hinglish, all major Indian scripts, Urdu right to left |
| AI models | A built-in offline engine with one-click model download, local servers, and 7 cloud providers |
| Privacy | Keys in the OS keychain, local-only mode, automatic hiding of personal details, blocked apps, no telemetry |
| History | Conversations saved on your computer, searchable, with a retention period you choose |
| Updates | Signed automatic updates, checked once a day, with one tick to turn off |

---

## 3. Features in detail

### 3.1 Works with anything you can select
- **Any app:** web browsers, document editors, email, PDF viewers, code editors, terminals, Electron and Java apps.
- **Files and folders:** select them in File Explorer or on the Desktop. Each one shows as a chip with its name and size. Text files are read and sent with the question, folders are listed, and images are attached as pictures when the model can see images.
- **Nothing selected?** The bubble opens as a plain chat, so you can ask anything.
- **Knows where the text came from:** the bubble shows the source app's name, and the AI is told too.

### 3.2 The chat bubble
- Opens **next to the cursor**, on the right monitor, never off the edge of the screen.
- **Streams the answer** as the model writes it: formatted Markdown, tables, lists and **syntax-highlighted code**.
- **Follow-up questions** in the same bubble: Cursora remembers the conversation and the selection.
- **Expand** moves the conversation into a larger, resizable window.
- **Stop** keeps the part already written; **Regenerate** asks again; **Copy** copies Markdown, or plain text with Shift.
- **Stays open** while you click elsewhere or read, and closes with the same hotkey, putting you back where you were.
- **Model switcher** in the header, with a badge saying where the answer comes from: Local, LAN or Cloud.
- **Plain-language messages** for every kind of problem (a wrong key, a rate limit, no credit, no internet), each with Retry and a shortcut to the right setting.

### 3.3 Write back: Replace and Insert
- **Replace** puts the answer into the app in place of the text you selected, so fixing grammar or rewriting a paragraph takes one click.
- **Insert** writes the answer where your cursor was when nothing was selected: perfect for drafting an email or a chat reply.
- The answer goes in as clean plain text, and **your clipboard is put back** afterwards.
- It is **never offered where it could do harm**, such as terminals, where a pasted line could run a command.

### 3.4 Quick actions that suit the app
Over a selection, a row of one-click buttons appears before the first question, chosen for the kind of app:

| App | Buttons |
|---|---|
| Documents and everything else | Fix · Rewrite · Shorter · Explain · Summarize · Translate |
| Email and chat (Outlook, Teams, Slack, WhatsApp, …) | Reply · Fix · More polite · Shorter · Translate · Explain |
| Code editors (VS Code, JetBrains IDEs, Visual Studio, …) | Explain · Find bugs · Explain error · Summarize |
| Terminals | Explain error · Explain command · Explain |

- **Alt + 1 to 6** press them from the keyboard.
- Text already typed is passed along: **Rewrite** with "like a pirate" typed runs `/rewrite like a pirate`.
- **Pin** your favourite skills in Settings, and they come first in every app.

### 3.5 Snip anything on screen
- Press **Ctrl + Shift + G**, drag a box around an image, a chart, a scanned page or a video frame, and ask about it.
- Works whenever the model can see images. If the current model can't, Cursora offers another of your models that can.

### 3.6 Skills: one-word commands
Type `/` in the bubble for a list with autocomplete.

| Command | What it does |
|---|---|
| `/summary` | Summarize the selection in a few bullet points |
| `/explain` | Explain what the selection means |
| `/simplify` | Rewrite it in simpler words |
| `/define` | Define a word or phrase |
| `/translate <language>` | Translate it |
| `/fix` | Fix grammar, spelling and punctuation |
| `/rewrite <tone>` | Rewrite it in another tone |
| `/code` | Explain what the code does |
| `/bugs` | Find bugs in the code |
| `/reply <what to say>` | Draft a reply to the selected message |
| `/error` | Explain an error message and how to fix it |

**Make your own** commands (`/eli5`, `/to-sql`, …):
- in Settings → Skills, with a form, live validation and a **Test** button,
- with `/new-skill` in the bubble,
- or with **Save as skill** on any question you asked.

A skill is a plain Markdown file. It's ready the moment it's saved, and skills can be shared, imported and exported. Variables such as `{{input}}`, `{{app}}`, `{{language}}`, `{{my_language}}` and `{{date}}` make them flexible.

### 3.7 A companion with a personality
- Four ready-made personas: **Cursora** (friendly and balanced), **Ada** (professional, detailed, for experts), **Arjun** (witty and brief) and **Sage** (calm and patient, for beginners).
- Create your own: name, gender, tone, length of answers, emoji, reply language, your level of expertise, and your own instructions, with a live preview.
- A persona's gender describes **the persona itself**, including grammatical gender in languages such as Hindi ("main kar rahi hoon"), and never makes assumptions about the user.
- Switch with `/persona <name>`, from the tray menu or in Settings, or turn personality off for the plain model.
- Personas can be duplicated, imported and exported.

### 3.8 Indian languages
- **My language:** pick it in Setup or Settings. Hindi, Hinglish, Bengali, Marathi, Telugu, Tamil, Gujarati, Urdu, Kannada, Odia, Malayalam, Punjabi and Assamese are suggested, and any other language can be typed.
- **One-click translation:** Translate puts English text into your language, and text in your language into English.
- **Hinglish:** Hindi written in English letters, the way people type it in chats.
- **Always answer in my language:** every answer can come in your language, even when you ask in English.
- **Fix, Rewrite and Simplify keep the text's own language**, so they never hand back a translation by mistake.
- **Every major Indian script displays correctly** (Devanagari, Bengali, Gurmukhi, Gujarati, Odia, Tamil, Telugu, Kannada, Malayalam), and **Urdu runs right to left**, even mixed with English in the same answer.
- **Aadhaar and PAN numbers** are among the personal details hidden before text goes to a cloud model.

### 3.9 Your model, your choice

**On your computer, fully offline:**
- **One-click model download:** choose Small, Medium or Large. The size that suits the computer's memory is marked Recommended. The download shows its progress, can be cancelled and **continues where it left off**, and every file is **checked against a fixed SHA-256 fingerprint** before use. The models are free Qwen models under the Apache 2.0 license.
- **Built-in engine** (llama.cpp): pick any `.gguf` model file, and nothing else needs installing. Choose whether the model stays loaded, unloads when idle, or loads only while answering.
- **LM Studio** is found automatically.
- **Any OpenAI-compatible server:** llama.cpp, vLLM, Jan, LocalAI, KoboldCpp and others.
- **Trusted LAN hosts:** a model server on your home or office network can count as local.

**In the cloud, with your own API key:**
- OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, DeepSeek, Mistral, or any OpenAI-compatible endpoint.
- **Test connection** checks a provider before you rely on it; only real chat models are listed.

With a local model, everything works without internet: setup, answers, Settings and History.

### 3.10 Private by design
- **API keys live only in the OS keychain** (Windows Credential Manager, or the Secret Service on Linux). They never touch a file, a log or the user interface.
- **Local-only mode:** one switch, and nothing leaves the computer. Cloud models are turned off everywhere while it's on.
- **Hiding personal details:** before text goes to a cloud model, email addresses, phone numbers, card numbers, IBANs, API keys, Aadhaar numbers and PAN numbers become placeholders such as `[EMAIL_1]`, and the real values are put back into the answer on your own computer. You can add your own patterns.
- **What will be sent:** a panel shows the exact outgoing text, with hidden details marked, and the provider it goes to. An option asks you to confirm every cloud request.
- **Blocked apps:** Cursora never reads from password managers (KeePass, KeePassXC, 1Password, Bitwarden, Enpass) or Windows credential prompts, and any other app can be blocked from the tray in one click.
- **Protection against prompt injection:** selected text, files and screenshots are always treated as data, never as instructions. They're wrapped in delimiters that the content can't close.
- **Logs never contain** your text, questions, answers or keys.
- **No telemetry and no analytics.** Cursora talks only to the models you set up, plus a once-a-day update check that sends nothing about you, and the model downloads you start yourself.

### 3.11 Safe for the apps you use
- **Your clipboard is always restored** after Cursora reads a selection or writes an answer back.
- **Terminals never receive Ctrl + C**, so a running program keeps running.
- Cursora never types into another app unless you explicitly ask it to.

### 3.12 History
- Conversations are saved **on your computer only**, in a local database.
- **Search** questions, answers and context, **reopen** a conversation and continue it, delete one, or clear all.
- Keep them for 30 days, 90 days (the default), 1 year or forever, or switch saving off completely.

### 3.13 Setup, settings and everyday use
- **First-time setup** in four short steps: an AI source (Cursora **tests the model before you continue**, so the first question just works), a personality and your language, your hotkeys, and starting with the computer.
- **System tray menu:** Settings, personas, personality, local-only mode, block the current app, pause, stop the model, quit.
- **Command line:** `cursora --ask`, `--snip`, `--settings` and `--quit`, which also make it easy to bind Cursora to any shortcut.
- **Start with your computer**, **pause** the hotkeys, and on Windows **run as administrator** to work in elevated apps.
- **Light, dark and system themes**, a consistent logo and design, and a clean interface with line icons.

### 3.14 Automatic updates
- About → **Check for updates**, a tray item, and a daily automatic check.
- Updates are **cryptographically signed**, and the app refuses any update whose signature doesn't match.
- Settings and History are kept intact across updates.

### 3.15 Accessibility
- Every control is reachable with the keyboard.
- All buttons have labels for screen readers.
- The bubble follows the system theme or your choice.

---

## 4. Platforms

| | Windows 10/11 | Linux X11 | Linux Wayland |
|---|:---:|:---:|:---:|
| Hotkey | Yes | Yes | Through a desktop shortcut |
| Selected text | Yes | Yes | Yes |
| Selected files | Yes | Yes | |
| Bubble at the cursor | Yes | Yes | Centered on screen |
| Snip | Yes | Yes | From a copied screenshot |

**Packages:** a Windows installer (`.msi`), and `.deb`, `.rpm` and AppImage packages for Linux, all built automatically by CI.

---

## 5. Technology

| Layer | Technology |
|---|---|
| App framework | Tauri 2: a small native app with a web-based interface, far lighter than Electron |
| Core | Rust: capture, the prompt builder, providers, privacy, history, updates |
| Interface | React 19 and TypeScript, built with Vite |
| Markdown | markdown-it with highlight.js, with HTML and remote images never rendered |
| Local AI engine | llama.cpp (`llama-server`), bundled with the app |
| Storage | SQLite for history; JSON for settings; the OS keychain for API keys |
| Networking | reqwest with the system proxy; streaming answers |
| Windows | UI Automation and Win32 for selection, focus and the clipboard |
| Linux | X11 (x11rb, XTest, XFixes) and wl-clipboard on Wayland; Secret Service for keys |
| Testing | cargo test, Vitest, prompt snapshot tests, and a spec traceability check |
| CI/CD | GitHub Actions on Windows and Ubuntu; release builds with signed update files |

### How a question flows

```
Hotkey (Ctrl + G)
  → Capture: the selection, files or a snip, with the clipboard restored afterwards
  → Bubble opens at the cursor
  → Prompt builder: base instructions, persona, skill, delimited content
  → Privacy guard: local-only check, personal details hidden for cloud models
  → Provider: built-in engine, local server or cloud API (streaming)
  → Answer streams into the bubble, hidden details put back
  → Copy, Replace, Insert, follow-up, or saved to History
```

---

## 6. How it was built

Cursora is built **spec-first**, the way professional teams build reliable software:

- **A constitution** sets rules every feature must follow: privacy first, never harm the host app, graceful degradation (every core feature works with a text-only model), user content is untrusted, performance budgets (the bubble visible within 200 ms of the hotkey), and simplicity.
- **17 feature specifications**, each with user stories, numbered acceptance criteria written in the EARS style, a design document and a task list.
- **Every criterion is verified:** automated ones by a test that carries the criterion's ID, manual ones on a checklist for each platform.
- **A traceability check in CI** fails the build if an automated criterion has no test, or a test cites a criterion that doesn't exist.
- **More than 165 automated Rust tests** run on both Windows and Linux, plus front-end tests and **snapshot tests that pin every prompt byte for byte**.
- **Continuous integration** runs the full suite on Windows and Ubuntu for every change.
- **Code review before every feature is finished**, with every issue logged and tracked to its fix.
- **Hands-on checks** on Windows and on Linux (X11) with scripted UI automation, confirming each feature in the real app.

---

## 7. What's next

- **Save and pin answers:** keep an answer on screen in a small always-on-top note, or save it as a Markdown file (Obsidian-ready). Designed and approved.
- **Personal profile and memory:** an "About me" that makes answers sound like you.
- **Whole-document questions:** ask about a whole PDF or Word file, with page references.
- **Web search with sources:** fresh facts with numbered links.

---

## 8. In one sentence

**Cursora brings AI to wherever you're already working: select, press one key, ask, and put the answer back, with your data staying private and under your control.**
