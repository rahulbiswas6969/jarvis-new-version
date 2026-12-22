# JARVIS — Desktop Voice Assistant

**A Smart Voice-Controlled Desktop Assistant**

JARVIS is an AI-powered desktop assistant designed for Windows, macOS, and Linux. It communicates through voice, performs tasks on your computer, searches the web, manages files, and helps with everyday productivity.

It features a futuristic animated HUD with an assistant face that synchronizes its lips with speech.

**Maintained and modified by Rahul Biswas and helped  by tecno techak**

---

## 🚀 Features

### 🎙️ Voice Interaction
- Real-time voice conversations powered by Google Gemini Live.
- Push-to-talk support (`Ctrl + Space`).
- Optional wake-word activation using "Hey Jarvis".
- Natural voice responses.

### 💻 Computer Control
- Open desktop applications.
- Change system settings.
- Control mouse and keyboard.
- Manage files and folders.

### 🌐 Web Integration
- Search the internet.
- Control the web browser.
- Search YouTube.
- Check weather information.
- Search for flights.

### 👁️ Vision Capabilities
- Analyze your screen.
- Use webcam-based visual input.
- Describe visual information.

### ⚡ Productivity
- Set reminders.
- Send messages.
- Assist with coding.
- Process documents and files.

### 📊 System Monitoring
- Live futuristic HUD.
- Proactive system alerts.
- Background monitoring.

### 🧠 Long-Term Memory
- Retains information between sessions.
- Provides continuity across conversations.

### 📱 Remote Dashboard
- Control the assistant remotely using your phone.

### 🔌 Plugin System
- Extend functionality using Python plugins.
- Add custom abilities through the `plugins/` directory.
- Use `plugins/_template.py` as a starting point.

### 🎨 Customisation
- Custom accent colours.
- Multiple HUD styles.
- Customisable animated assistant face.

---

## ✨ Customisations in This Version

- Updated assistant identity and system prompt.
- Redesigned animated assistant face.
- Solid red head design.
- Pale-blue glowing eyes.
- Gold forehead gem.
- Alternative glass-style wireframe appearance.
- Updated application window title.
- Modified interface details.

---

## 📋 Requirements

| Requirement | Details |
|---|---|
| Python | 3.11–3.13 |
| API | Google Gemini API key |
| Microphone | Required |
| Speakers | Required |
| Internet | Required |

Get your API key from [Google AI Studio](https://aistudio.google.com).

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/rahulbiswas6969/jarvis-new-version.git
```

### 2. Navigate to the project directory

```bash
cd jarvis-new-version/Mark-LIV-main
```

### 3. Install dependencies

```bash
python setup.py
```

### 4. Start JARVIS

```bash
python main.py
```

The `setup.py` script installs the required dependencies for your operating system and downloads the browsers needed for web automation.

### 🔑 API Key Configuration

On the first launch, the setup screen asks for your Gemini API key.

The key is stored locally in:

```text
config/api_keys.json
```

**Important:** Never upload or commit your API keys to GitHub.

---

## 🎮 How to Use

| Action | Shortcut / Instruction |
|---|---|
| Talk to JARVIS | Hold `Ctrl + Space` |
| Enable wake word | Go to ⚙ → WAKE WORD |
| Wake word | Say "Hey Jarvis" |
| Fullscreen | `F11` |
| Mute | `F4` |
| Interrupt speech | `Esc` |
| Change appearance | Customise Assistant |

---

## 🎭 Customising the Assistant Face

### Face Colours

Open:

`core/avatar.py`

Available settings:

- `FACE_COLOR` — Controls the face colour.
- `EYE_COLOR` — Controls the eye colour.
- `GEM_COLOR` — Controls the forehead gem colour.
- `SHOW_GEM` — Enables or disables the forehead gem.

Set `FACE_COLOR` to `None` to follow the HUD theme.

### Avatar Appearance

Open:

`core/avatar_mesh.py`

Set `AVATAR_LOOK` to:

- `"solid"` — Solid avatar appearance.
- `"wire"` — Glass-style wireframe appearance.

---

## 📁 Project Structure

```text
Mark-LIV-main/
│
├── main.py
├── ui.py
│
├── actions/       # Built-in assistant abilities
├── core/          # Prompt, avatar, audio and wake word
├── memory/        # Settings and long-term memory
├── dashboard/     # Remote control web application
└── plugins/       # Custom Python plugins
```

---

## 🛠️ Technologies Used

- Python
- Google Gemini Live API
- MediaPipe
- Voice processing
- Browser automation
- Desktop UI and HUD
- Python plugin architecture

---

## 📜 License and Attribution

This project is distributed under the **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** license.

- Commercial use is not permitted.
- The upstream JARVIS project is by FatihMakes.
- Modifications and maintenance of this version are by Rahul Biswas.
- The face mesh is based on the MediaPipe canonical face model, licensed under Apache 2.0 (© The MediaPipe Authors).

See the [`LICENSE`](LICENSE) file for complete license terms.

---

## 👨‍💻 Maintainer

**Rahul Biswas**

- GitHub: [@rahulbiswas6969](https://github.com/rahulbiswas6969)
- Repository: [JARVIS — Desktop Voice Assistant](https://github.com/rahulbiswas6969/jarvis-new-version)

---

**JARVIS — Your Desktop. Your Assistant.**
