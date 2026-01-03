## 🤖 Agentic AI College Chatbot (LangChain + RAG)

> An intelligent college chatbot built using an agentic AI workflow that dynamically routes user queries to specialized agents for accurate and contextual responses.

---

## 📌 About

This project implements an **agent-based conversational AI system** for a college environment using **LangChain**.

- 🧠 Uses **multiple AI agents** based on prompt intent
- 🔀 Dynamically routes queries to the appropriate agent
- 📚 Implements **RAG (Retrieval-Augmented Generation)** for FAQs
- 📖 Answers questions using a **college resource book**
- 🎯 Improves accuracy through task-specific agents

---

## 🛠️ Tech Stack

<p align="left">

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/LangChain-0E76A8?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Agentic%20AI-Workflow-purple?style=for-the-badge"/>
<img src="https://img.shields.io/badge/RAG-Retrieval_Augmented_Generation-green?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Vector%20DB-FAISS-orange?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Chatbot-Conversational_AI-blue?style=for-the-badge"/>

</p>

---

## ⚙️ Workflow

```text
User Prompt → Intent Detection → Agent Selection
           → (FAQ Agent / General Agent / Tool Agent)
           → RAG Retrieval (if needed)
           → LLM Response
