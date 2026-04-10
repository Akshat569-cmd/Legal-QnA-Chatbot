<h1 align="center">⚖️ Legal QnA Chatbot</h1>
<h3 align="center">AI-powered Indian Legal Assistant using LangChain, RAG & Groq</h3>

---

## 📌 Project Overview

An intelligent chatbot trained on **Indian Legal Acts & Punishment data** that answers legal queries with exact **Act and Section numbers** — powered by LangChain, FAISS, and Groq LLM.

---

## ✨ Features

- 📚 Reads & processes Indian legal PDF documents
- 🔍 RAG based — retrieves most relevant legal sections
- 🧠 Powered by **Llama 3.3 70B** via Groq API
- ⚡ Fast vector search using **FAISS + FastEmbeddings**
- 📌 Always mentions **Act & Section number** in answers
- 🔒 Secure API key handling via **.env file**

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-000000?style=for-the-badge&logo=chainlink&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_API-F55036?style=for-the-badge&logo=groq&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-00B4D8?style=for-the-badge&logo=python&logoColor=white)
![FastEmbed](https://img.shields.io/badge/FastEmbedding-4CAF50?style=for-the-badge&logo=python&logoColor=white)

---

## 📁 Project Structure

Legal-QnA-Chatbot/
├── main.py                  # Main chatbot application
├── indian_legal_pdfs/       # Indian legal PDF documents
├── indian_legal_faiss/      # Saved FAISS vector store
├── .env                     # API keys (never upload this!)
├── .gitignore               # Ignores .env file
├── requirements.txt
└── README.md

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/Akshat569-cmd/Legal-QnA-Chatbot.git

# Install dependencies
pip install -r requirements.txt

# Create .env file and add your Groq API key
GROQ_API_KEY=your_groq_api_key_here

# Add Indian legal PDFs in indian_legal_pdfs/ folder

# Run the chatbot
python main.py
```

---

## 📊 How It Works

Indian legal PDFs load aur chunks mein split hote hain
FastEmbeddings se vector embeddings banti hain
FAISS vector store mein save hoti hain
User ka question vector search se match hota hai
Groq LLM (Llama 3.3 70B) answer generate karta hai
Act & Section number ke saath answer milta hai

---

## 💬 Example

Question: IPC section 302 ki saza kya hai?
Answer: IPC Section 302 ke under murder ki saza
death penalty ya umar qaid (life imprisonment)
aur saath mein jurmana (fine) bhi ho sakta hai.

---

## 👨‍💻 Developer

**Akshat Solanki** — AI/ML Developer
- 📧 akshatsolanki569@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/akshat-solanki-909578386)
- 🐙 [GitHub](https://github.com/Akshat569-cmd)
