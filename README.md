# 🏥 Bilingual AI Clinic & Consultancy Appointment Agent (n8n)

An autonomous, conversational AI front-desk receptionist built with **n8n**, **Groq LLM**, and **Google Sheets**. Designed for clinics, wellness centers, and consultancies, this agent understands and replies naturally in both **English** and **Romanized Nepali**, answers service/pricing FAQs, validates booking details, and logs confirmed appointments directly into Google Sheets in real time.

---

## ✨ Key Features

- **Bilingual Conversational Intelligence:** Automatically detects and responds in the user's preferred language (**English** or **Romanized Nepali**).
- **Sub-Second Inference & Tool Calling:** Powered by Groq (`openai/gpt-oss-120b` / `qwen/qwen3.8-27b`) for low-latency responses (~750ms) and reliable structured tool execution.
- **Context-Aware Conversation Memory:** Uses `Simple Memory` (Window Buffer Memory) to retain patient details across multi-turn chats without repeating questions.
- **Automated Lead & Booking Logging:** Validates all required fields (`Full_Name`, `Phone_Number`, `Service_Interested`, `Preferred_Date`) before executing the `Save_Booking` Google Sheets tool.
- **Timezone-Accurate Scheduling:** Dynamically injects `Asia/Kathmandu` (`+05:45`) date/time context so relative booking requests (e.g., *"tomorrow at 11 AM"*) resolve accurately.

---

## 🏗️ System Architecture

```text
┌───────────────────┐      ┌──────────────────────────────────────────┐
│   Chat Trigger    │─────▶│                 AI Agent                 │
│ (User Message)    │      │  • System Prompt (Bilingual Receptionist)│
└───────────────────┘      │  • Dynamic Date/Time (Asia/Kathmandu)    │
                           └──────┬──────────────┬──────────────┬─────┘
                                  │              │              │
                        ┌─────────▼───┐    ┌─────▼──────┐   ┌───▼──────────────┐
                        │  Groq LLM   │    │   Simple   │   │   Google Sheets  │
                        │ Chat Model  │    │   Memory   │   │ (`Save_Booking`) │
                        └─────────────┘    └────────────┘   └──────────────────┘
```

### Workflow Nodes
1. **When chat message received (`Chat Trigger`):** Entry point for user queries (easily extendable to Telegram, WhatsApp Cloud API, or web chat widgets).
2. **AI Agent (`Tools Agent`):** Orchestrates conversation flow, FAQ responses, information gathering, and tool invocation.
3. **Groq Chat Model:** Handles natural language understanding in English/Nepali and structured parameter extraction.
4. **Simple Memory:** Stores recent conversation turns per session.
5. **Save_Booking (`Google Sheets Tool`):** Appends a verified booking row into the connected spreadsheet.

---

## 📸 Screenshots & Demo

> *Upload your screenshots into an `images/` folder in this repository to display them below.*

### 1. n8n Workflow Canvas
![n8n Workflow Canvas](images/workflow-canvas.png)

### 2. Bilingual Chat & Live Google Sheets Output
![Bilingual Chat Demo](images/chat-demo.png)
![Google Sheets Lead Log](images/google-sheets-output.png)

---

## 🚀 Quick Setup Guide

### Prerequisites
- Self-hosted **n8n** instance (Docker / Docker Compose) or n8n Cloud.
- Free API key from [Groq Console](https://groq.com).
- Google Cloud project with **Google Sheets API** and **Google Drive API** enabled (OAuth2 credentials).

### Step 1: Prepare Your Google Sheet
1. Create a new Google Sheet named **`AI_Appointment_Leads`**.
2. Add the following exact column headers in **Row 1**:
   ```text
   Timestamp | Full_Name | Phone_Number | Service_Interested | Preferred_Date | Language_Used
   ```

### Step 2: Import the Workflow
1. Download [`Automated Clinic & Consultancy Appointment Agent.json`](./Automated%20Clinic%20%26%20Consultancy%20Appointment%20Agent.json) from this repository.
2. Open your n8n dashboard → **Workflows** → **Import from File** and select the JSON file.

### Step 3: Configure Credentials & Timezone
1. **Groq Chat Model Node:** Add your Groq API key credential and select `openai/gpt-oss-120b` (or `qwen/qwen3.8-27b`).
2. **Save_Booking (Google Sheets Tool):** Connect your Google Sheets OAuth2 credential and select your `AI_Appointment_Leads` document and `Sheet1`.
3. **AI Agent System Message:** Ensure dynamic date injection is active at the top of the prompt:
   ```text
   Current Date & Time (Nepal): {{ \$now.setZone('Asia/Kathmandu').toFormat('ffff') }}
   ```

### Step 4: Test the Agent
Click **Open Chat** in n8n and test with either language:
- **English:** *"Hi, how much does teeth cleaning cost? Can I book for tomorrow at 11 AM?"*
- **Romanized Nepali:** *"Namaste, malai teeth cleaning garnu thiyo. Bholi 11 AM milcha?"*

---

## 🛠️ Tech Stack
- **Orchestration:** [n8n](https://n8n.io) (Self-hosted via Docker Compose)
- **LLM Inference:** [Groq](https://groq.com) (`openai/gpt-oss-120b`)
- **Database / CRM:** Google Sheets API
- **Environment:** Docker + WSL2 (`Asia/Kathmandu` timezone)

---

## 👤 Author

**Ankush Sedhai**  
B.Tech in Artificial Intelligence — Kathmandu University  
- GitHub: [@MachineLearner9000](https://github.com)

---

## 📄 License
This project is licensed under the [MIT License](./LICENSE).
