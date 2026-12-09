# 🏥💬 opd-helpdesk-chatbot-prompt-engineering

> 🤖 **A multilingual OPD help-desk chatbot built with prompts, not code.** It answers timings, fees and insurance questions in English, Hindi or Punjabi, refuses medical advice and sends emergencies to 108.

![Course](https://img.shields.io/badge/Course-Prompt%20Engineering%2C%20AI%20%26%20ML-blue)
![Program](https://img.shields.io/badge/MBA-Healthcare-red)
![Model](https://img.shields.io/badge/Model-Google%20Gemini-4285F4?logo=googlegemini&logoColor=white)
![UI](https://img.shields.io/badge/UI-Gradio-orange)
![Day](https://img.shields.io/badge/Day-1-lightgrey)

**🎓 Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School | Day 1
**👤 Author:** [Your Name]

---

## 🧭 Table of Contents

- [✨ What It Does](#-what-it-does)
- [🛠️ How I Built It](#️-how-i-built-it)
- [🧠 My System Prompt](#-my-system-prompt)
- [🖼️ Screenshots](#️-screenshots)
- [📚 What I Learned](#-what-i-learned)
- [📁 Files](#-files)
- [🎯 Skills Shown](#-skills-shown)
- [🤖 AI Use](#-ai-use)

---

## ✨ What It Does

A chatbot for the **fictional Sunrise Multispeciality Hospital**.

| Feature | Behaviour |
|---------|-----------|
| 🕐 OPD timings | Answers from the knowledge in the system prompt |
| 💰 Fees | Answers consultation and service fee questions |
| 🛡️ Insurance | Answers insurance and TPA questions |
| 🌐 Languages | Replies in **English, Hindi or Punjabi**, matching the user |
| 🚫 Medical advice | Politely refuses and suggests seeing a doctor |
| 🚑 Emergencies | Tells the user to call **108** straight away |

---

## 🛠️ How I Built It

1. 📝 Wrote a **system prompt** with knowledge, format and guardrail rules.
2. 💻 Ran it in **Google Colab** with the **Gemini API** and a **Gradio** chat window (Prompt Studio).
3. 🔁 Changed the prompt and watched the bot change. A/B tested a **weak vs a strong** prompt.
4. 📓 Sent my session to **NotebookLM** and asked which prompts worked best.

```text
System prompt ──► Gemini API ──► Gradio chat window ──► Test & A/B compare ──► NotebookLM review
```

---

## 🧠 My System Prompt

*Example structure (replace it with your final system prompt):*

> **Role:** You are the OPD help-desk assistant for Sunrise Multispeciality Hospital (a fictional hospital).
>
> **Knowledge:** OPD timings, consultation fees and accepted insurance/TPA details go here. Answer only from this knowledge and say "please check at the help desk" if the answer is not listed.
>
> **Format:** Short, friendly replies in the user's language (English, Hindi or Punjabi). Use a bullet list for timings and fees.
>
> **Guardrails:**
> - Never give medical advice, diagnosis or medicine doses. Suggest speaking to a doctor.
> - If the user describes an emergency (for example chest pain, heavy bleeding, difficulty breathing), tell them to call **108** immediately.
> - Do not ask for or store personal health information.

[Paste your final system prompt here]

---

## 🖼️ Screenshots

![Hindi answer](screenshots/day1-chatbot-hindi-answer.png)

> 📸 Add your own screenshots to the `screenshots/` folder with the same file name.

---

## 📚 What I Learned

[Two or three lines in your own words.]

---

## 📁 Files

```text
opd-helpdesk-chatbot-prompt-engineering/
│
├── 📄 README.md
├── 📓 Day1_Your_First_Hospital_Chatbot.ipynb   # The notebook (open it in Colab)
├── 📊 prompt_log_day1.csv                      # Every prompt I tried
├── 📚 notebooklm_source_pack_day1.md           # The pack I uploaded to NotebookLM
├── 📝 Day1_Lab_Report.docx                     # Lab report
└── 🖼️ screenshots/
    └── day1-chatbot-hindi-answer.png
```

---

## 🎯 Skills Shown

`System prompts` · `Guardrails` · `Multilingual chatbot` · `Gradio` · `Gemini API` · `NotebookLM` · `CLO01-CLO03`

---

## 🤖 AI Use

Answers come from **Google Gemini**. The hospital is **fictional**; **no real patient data** was used. Testing and conclusions are my own.

---

## ⚠️ Disclaimer

This is a learning project. The chatbot is not a medical device and must not be used for real patient care. In a real emergency in India, call **108**.

---

<p align="center">Built for MBA Healthcare learners 🏥💬</p>
