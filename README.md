# Voldio AI | Your Digital Second Brain

![Voldio AI Banner](https://img.shields.io/badge/Status-Live-success?style=for-the-badge&logo=render) ![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python) ![Django](https://img.shields.io/badge/Django-5.0-green?style=for-the-badge&logo=django)

**Voldio AI** is an advanced voice-first productivity platform designed to bridge the gap between chaotic thoughts and structured execution. By leveraging state-of-the-art Generative AI, Voldio transforms unstructured voice notes, meetings, and ramblings into actionable tasks, scheduled events, and professional correspondence.

It is not just a transcriber; it is an **agentic system** that understands context, separates creative brainstorming from concrete action items, and automates your digital workflow.

---

## 🚀 Live Demo

**🔗 Access the Application:** [https://voldio-ai.onrender.com](https://voldio-ai.onrender.com)

> **⚠️ Note on Cold Start:**
> voldio AI is deployed on a serverless infrastructure (Render). If the app hasn't been accessed recently, it may take **up to 2 minutes** to wake up and load the first time. Please be patient; subsequent loads will be instant.

---

## ✨ Key Features

### 1. Intelligent Voice Processing
*   **Speaker Diarization:** Distinguishes between speakers (e.g., "You" vs. "Client") to attribute tasks correctly.
*   **Context-Aware Analysis:** Powered by **Gemini 2.5 Flash**, the system understands the *intent* behind your words. It knows that "We should probably email them" is a task, while "I wonder if they use email" is just a thought.

### 2. The "Action-First" Pipeline
Voldio doesn't just Dump text; it categorizes it:
*   **✅ Actionable To-Dos:** Automatically synced to **Google Keep**.
*   **📅 Calendar Events:** Dates and deadlines are detected ("Meet John next Friday") and added to **Google Calendar**.
*   **✉️ Smart Drafts:** If you mention sending an update, Voldio writes a professional email draft for you to review and send via **Gmail**.

### 3. Smart Filtering
*   **Reel vs. Real:** Creators often mix content scripting with actual work. Voldio identifies "Scripting mode" (e.g., "Hey guys welcome back...") and ignores it for task generation, keeping your dashboard clean.

### 4. Enterprise-Grade Reporting
*   **Instant Reports:** Download full comprehensive reports of your meetings or brain dumps in **JSON** format, preserving all metadata, summaries, and transcripts.

---

## 🔒 Security & User Guide

### Google Authentication & Permissions
Voldio integrates deeply with your Google Workspace to automate tasks. 

> **⚠️ Important Safety Notice:**
> When logging in for the first time, Google may display a warning screen ("Google hasn't verified this app") or a "Back to Safety" prompt.
>
> **Reason:** This is a standard security measure for applications in closed beta or testing phases that request sensitive scopes like *Gmail* and *Calendar* access.
>
> **Action:** To proceed, click **"Advanced"** and then select **"Go to Voldio AI (unsafe)"**. Rest assured, your data is processed securely and is never shared with third parties.

### Privacy
*   **Ephemeral Processing:** Audio is processed for analysis and then archived securely. 
*   **You Control the Trigger:** No action (Email sent, Event created) happens without your explicit click and approval on the application dashboard.

---

## 🛠️ Technology Stack

*   **Core:** Django 5.0 (Python)
*   **AI Engine:** Google Gemini 2.5 Pro & Flash
*   **Speech Intelligence:** ElevenLabs Scribe v1
*   **Database:** PostgreSQL (Neon Tech Serverless)
*   **Storage:** Cloudinary (Secure Media Management)
*   **Frontend:** TailwindCSS + Vanilla JS (No-Build bloat)

---

## 📄 License
© 2026 Voldio AI. All Rights Reserved.
This project is proprietary. Unauthorized copying, modification, distribution, or reverse engineering of this source code is strictly prohibited.
