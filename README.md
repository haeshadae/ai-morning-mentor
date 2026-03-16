# ai-morning-mentor

# 🌅 AI Morning Mentor

A fully automated daily motivational audio experience powered by AI.

Every morning at 7:00am, a unique inspirational message is generated,
converted into natural speech, and delivered directly to my inbox —
creating a lightweight, intentional start to the day.

🎥 **Demo Video:** [Watch the demo](https://www.loom.com/share/e7236c3a37844dc3bb4a39ba7beedfca)
---

## ✨ What It Does

This automation runs entirely on its own:

1. **Schedule by Zapier** triggers the workflow daily at 7:00am
2. **Claude (Anthropic)** generates a 60–90 second motivational message
3. **ElevenLabs** converts the message into realistic speech
4. **Gmail** delivers a clean playback link via email

Result:
A private, AI-generated morning audio ritual.

---

## 🧠 Why I Built This

The goal was to explore ways to embed AI systems into my daily routine besides doing one-off prompts in ChatGPT. I
wanted to build something that works quietly in the background.

---

## ⚙️ Architecture

Schedule -> Claude -> ElevenLabs -> Gmail

---

## 📁 Repository Structure

- `/prompts` — system + generation prompts
- `/docs` — workflow architecture
- `/examples` — sample output transcript

---

## 🔒 Security

No API keys, credentials, or personal data are stored in this repository.
