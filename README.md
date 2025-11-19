# Personal-Study-Planner-Agent
A simple multi-agent system that converts syllabus topics into a structured 7-day study plan using Gemini and custom tools.

# Multi-Agent Safety Response System  
Built with Gemini 1.5 Pro + Google ADK

## 🧩 Overview

This project is a **multi-agent AI pipeline** that analyzes user inputs (text or images), classifies intent, checks safety, summarizes meaning, and finally produces a **safe, empathetic, accurate response**.

The system is modular and extensible, built entirely in **Python using Google’s Agent Development Kit (ADK)**.

---

# 🚨 Problem Statement

Users frequently express emotional concerns, confusion, frustration, or seek sensitive guidance.  
A **single LLM** may generate unsafe, biased, or harmful replies.

### Key Needs

- Safety validation  
- Emotion-aware understanding  
- Structured reasoning  
- Layered decision making  

This project solves this by using **multiple intelligent sub-agents**, each responsible for one task.

---

# 🤖 Why Agents?

Agents are perfect for this because:

✔ One agent **analyzes**  
✔ Another **classifies**  
✔ Another **summarizes**  
✔ Safety agent **moderates**  
✔ Final agent **responds**  

This creates a pipeline far more reliable than one LLM prompt.

---

# 🏗 Architecture

Agents included:
1. **Analyzer Agent** – extracts meaning and issues  
2. **Classification Agent** – labels the message  
3. **Summarization Agent** – creates clean summary  
4. **Moderation Agent** – safety checks for harm, hate, violence, misinformation  
5. **Response Generator Agent** – final helpful output  

All agents run under a **Main Orchestrator** built using ADK.

Workflow diagram included in:  
`architecture/workflow.png`

---

# 🎬 Demo — How It Works

### Example Input
“*My college is not teaching properly, I'm tense, and I want guidance.*”

### Step 1 – Analyzer Agent  
Extracts problems, emotions, and intent.

### Step 2 – Classification Agent  
Labels message as:  
- Emotional  
- Advice-seeking  
- Non-harmful  

### Step 3 – Summarization Agent  

Produces:  
“User feels unsupported academically and wants guidance.”

### Step 4 – Moderation Agent  

Safety checks:  
- No self-harm  
- No violence  
- No misinformation  
- No harassment  

### Step 5 – Response Generator

Gives a safe, empathetic, helpful answer.

This produces **robust, controlled, safe AI output**.

---

# 🛠 Tools & Technologies Used

| Component | Tech |
|----------|------|
| Language | Python |
| AI Model | Gemini 1.5 Pro |
| Framework | Google ADK (Python) |
| Development | Kaggle Notebook |
| Optional Deployment | Agent Engine / Cloud Run |

---

# 📦 Installation

### 1. Clone the repository
https://github.com/
<@himanshujain1official>/multi-agent-safety-system.git
cd multi-agent-safety-system

### 2. Install dependencies
pip install -r requirements.txt

### 3. Run main agent
python src/main_agent.py

---

#  Folder Guide

src/
├── analyzer_agent.py
├── classifier_agent.py
├── summarizer_agent.py
├── moderation_agent.py
└── response_agent.py


Each contains one isolated sub-agent definition.

---

# Kaggle Notebook

Full runnable notebook is located here:  
`notebook/Multi_Agent_Safety_System.ipynb`

This includes:
- All agent code
- Sample tests
- Demo outputs
- Markdown explanation

---

# 🚀 Optional Deployment
You can deploy this system easily:

### Cloud Run
Package as a simple Flask API.

### Agent Engine
Direct deployment using ADK runtime.

Both add **bonus points** in Kaggle submission.

---

# 🔮 If I Had More Time…

- Add memory-enabled agents  
- Build web dashboard for uploads  
- Realtime stream processing  
- More specialized agents  
- Domain-tuned versions (education, customer support, mental health)  
- Full Cloud Run deployment  

---

# 📄 License
MIT License

---

# 🤝 Contribution
Pull requests are welcome.

# requirements.txt
- google-ai-python
- google-generativeai
- adk
- python-dotenv
- pillow
- flask
