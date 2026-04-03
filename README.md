# 🤖 AI Email Reply Agent (n8n Workflow)

An automated AI-powered workflow built using **n8n** that reads emails, generates intelligent replies using AI, and sends responses — all triggered via Telegram.

---

## 🚀 Features

- 📩 Fetch unread Gmail messages automatically  
- 🧠 Generate AI-powered email replies  
- ✨ Convert responses into clean HTML emails  
- 📤 Send replies directly via Gmail  
- 📲 Telegram integration for triggering & notifications  
- 📄 Email summarization support  

---

## 🧩 Workflow Overview

This workflow connects multiple services to automate the entire reply process:

1. **Telegram Trigger**
   - Starts the workflow when a message is received

2. **Command Check**
   - Validates input (e.g., `/start` command)

3. **Gmail Integration**
   - Fetch unread emails with specific labels
   - Retrieve full email thread

4. **Message Processing**
   - Extract last message from thread
   - Prepare content for AI

5. **AI Processing (OpenAI / Gemini)**
   - Generate:
     - Email summary
     - Smart reply

6. **Formatting**
   - Convert AI response → HTML email

7. **Email Sending**
   - Encode message (base64)
   - Send reply via Gmail

8. **Telegram Notification**
   - Notify user after success

---

## 🛠️ Tech Stack

- **n8n** (Workflow automation)
- **Gmail API**
- **Telegram Bot API**
- **OpenAI / Gemini API**
- **JavaScript (inside n8n nodes)**

---

## 📸 Workflow Screenshot

![Workflow](./workflow.png)

---

## ⚙️ Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/ai-email-agent.git
cd ai-email-agent
