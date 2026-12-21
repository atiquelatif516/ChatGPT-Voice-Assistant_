# ChatGPT Voice Assistant 🌍🎙️  
### Multilingual Voice Assistant (97 Languages)

A web-based **AI voice assistant** that understands and responds in **97 spoken languages**.  
The application uses **OpenAI Whisper** for automatic speech recognition (ASR) and **ChatGPT** for intelligent conversational responses, with real-time text-to-speech output.

---

## Overview

This voice assistant allows users to interact with ChatGPT using voice input in multiple languages.  
The system transcribes speech, sends the transcription to the ChatGPT API, and speaks the AI-generated response back to the user.

---

## Key Features

- 🎧 **Multilingual Speech Recognition** (97 languages)
- 🧠 **AI-Powered Conversations** using ChatGPT
- 🗣️ **Text-to-Speech Output**
- 🔘 **Push-to-Talk Interface**
- 🌐 **Web-Based Application**
- ⚡ **Real-Time Interaction**

---

## Tech Stack

- **Python**
- **Streamlit** (Web UI)
- **OpenAI Whisper** (Speech-to-Text)
- **ChatGPT API** (Natural Language Understanding & Response)
- **Text-to-Speech Engine**
- **Docker** (Optional deployment)

---

## Prerequisites

- Python 3.9+
- OpenAI API Key
- pip
- (Optional) Docker

---

## Setup & Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Master-Dev201/voice-assistant-chatgpt.git
cd voice-assistant-chatgpt
````

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Configure OpenAI API Key

Add your OpenAI API key inside the application configuration (or as an environment variable).

---

## Running the Application

### ▶️ Run Locally

```bash
streamlit run voicechat.py
```

Open your browser at:

```
http://localhost:8501
```

---

## Docker Deployment (Optional)

### Build Image

```bash
docker build -t voicebot-chatgpt .
```

### Run Container

```bash
docker run -it -p 8501:8501 \
  -e OPENAI_API_KEY=your_api_key_here \
  voicebot-chatgpt
```

---

## How It Works

1. User presses **Push-To-Talk**
2. Voice input is captured via microphone
3. **Whisper ASR** converts speech to text
4. Text is sent to **ChatGPT API**
5. Response is generated
6. **Text-to-Speech** converts response to audio
7. Audio response is played back to the user

---

## Screenshot

![Voice Assistant Preview](./VoiceAssistantchatGPT.png)

---

## Use Cases

* Multilingual conversational AI
* Voice-controlled assistants
* Accessibility tools
* AI-powered customer support prototypes
* Speech-based AI research projects

---

## License

This project is licensed under the **MIT License**.
