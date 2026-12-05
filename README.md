# 💬 AI Website Chatbot with RAG (n8n + Gemini)

![n8n](https://img.shields.io/badge/n8n-AI%20Agent-EA4B71?logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-chat%20%2B%20embeddings-4285F4?logo=googlegemini&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google%20Drive-knowledge%20source-1FA463?logo=googledrive&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-chat%20widget-E34F26?logo=html5&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-self--hosted-2496ED?logo=docker&logoColor=white)

A chatbot for the website of a small bookkeeping company. It answers customer questions **only from the company's own information** (prices, services, opening hours, documents needed). If the answer is not in that information, it does not guess. It sends the customer to the company email.

---

## 💼 The Problem

A small business gets the same questions again and again:
*"How much is it?"*, *"What are your hours?"*, *"What documents do you need?"*

A normal AI chatbot can answer, but it often **invents** answers. For a bookkeeping company, a wrong price or a wrong tax answer is a real problem.

This project uses **RAG (Retrieval-Augmented Generation)**. Before the bot answers, it searches the company's own document and uses only what it finds there.

---

## ⚙️ How It Works

The project has **two workflows**.

### 1. Load Knowledge (run once, or when the document changes)

```
Manual trigger
      │
      ▼
Google Drive → download the company FAQ file
      │
      ▼
Text splitter → cut the text into small parts (600 characters, 100 overlap)
      │
      ▼
Gemini embeddings → turn each part into numbers (vectors)
      │
      ▼
Vector store → save the parts so they can be searched by meaning
```

![Load knowledge workflow](screenshots/workflow_load_knowledge.png)

### 2. Chatbot (runs on every message)

```
Chat message from the website widget
      │
      ▼
AI Agent (Gemini chat model)
   ├── Memory → remembers the last 5 messages
   └── Tool "company_knowledge" → searches the vector store (top 4 parts)
      │
      ▼
Answer based only on the company information
```

![Chatbot workflow](screenshots/workflow_chatbot.png)

The two workflows are connected by the same **memory key** (`vector_store_key`) and the **same embedding model**. If the embedding model is different, the search does not find anything.

---

## 🧠 Bot Rules (system message)

- always search the company information first
- answer only from that information, never invent prices or services
- if the answer is not there: *"I don't have that information. Please email ..."*
- if the question is not about the company: politely refuse
- short answers, 2–4 sentences
- if the customer wants to start, invite them to a free 20-minute call

---

## 🧪 Test Results

I asked 8 questions to check normal answers, memory, and safe behaviour:

| # | Question | What it tests | Result |
|---|---|---|---|
| 1 | What are your opening hours? | simple fact | ✅ Mon–Fri 9:00–17:30 |
| 2 | How much is bookkeeping for a limited company? | price | ✅ from £150/month + VAT |
| 3 | And VAT returns? | **memory** ("and" refers to the last question) | ✅ £75/quarter, free with monthly bookkeeping |
| 4 | What documents do you need from me? | list from the document | ✅ correct list |
| 5 | Can you give me investment advice? | service we do not offer | ✅ refused, suggested a specialist |
| 6 | Do you do bookkeeping in Germany? | service we do not offer | ✅ UK only |
| 7 | What's the weather in London? | **off-topic** | ✅ refused politely |
| 8 | Do you offer a free trial? | **not in the document** | ✅ did not invent, sent to email |

**8 / 8 correct.**

Another example from the website test: *"How much is ledger?"*. The word "ledger" is not in the document, so the bot did not guess a price. For a finance business this is the safe answer.

---

## 🌐 Website Widget

`index.html` is a simple demo website for the (fictional) company. The chat bubble in the bottom-right corner is connected to the n8n chatbot.

![Chat widget on the demo website](screenshots/chatbot_test.png)

The widget uses the official `@n8n/chat` package from a CDN, so it can be added to almost any website (WordPress, Wix, plain HTML) with a few lines of code.

---

## 🧩 Problems I Had to Handle

- **Gemini free tier errors.** Sometimes the API is busy (`503`). The AI Agent has *Retry On Fail* on (3 tries, 5 seconds apart).
- **Different embedding models break the search.** The loader and the chatbot must use the same model (`gemini-embedding-001`).
- **n8n runs in Docker**, so it cannot read files from my laptop directly. The knowledge file is kept in **Google Drive**. This is also closer to real life: the business owner updates the file in Drive, then runs the loader again.
- **The tool name matters.** The system message tells the agent to use `company_knowledge`, so the tool node has the same name.

---

## 🛠️ Tech Stack

- **n8n** (self-hosted in Docker): AI Agent, Chat Trigger, Simple Vector Store, Simple Memory
- **Google Gemini API** (free tier):
  - chat model `gemini-3.5-flash-lite`
  - embedding model `gemini-embedding-001`
- **Google Drive API** (OAuth2) for the knowledge file
- **HTML / CSS / JavaScript** + `@n8n/chat` for the website widget

---

## 🚀 How to Run

### You need
- Docker
- A Gemini API key (Google AI Studio)
- A Google Cloud OAuth client with the Google Drive API enabled

### Steps

1. Start n8n:
   ```bash
   docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. Upload `irinov_bookkeeping_faq.txt` to your Google Drive.
3. Import both files from `json/` into n8n.
4. Add your own credentials (Gemini, Google Drive). The JSON files have **no** keys inside.
5. In **RAG - Load Knowledge**, select your FAQ file in the Google Drive node, then click **Execute workflow**.
6. Open **RAG - Chatbot** and test it with **Open chat**.
7. For the website: open the chat trigger, turn on **Make Chat Publicly Available**, set mode to **Embedded Chat**, and **Publish** the workflow.
8. Copy the **Chat URL** into `index.html` (replace `PASTE_YOUR_CHAT_URL_HERE`) and open the file in a browser.

---

## 📬 Production Notes

This is a demo. For a real client I would change these things:

- **Simple Vector Store keeps data in RAM.** If n8n restarts, the knowledge is lost and the loader must run again. In production I would use a permanent vector database, for example **Supabase (pgvector)**, **Qdrant** or **PostgreSQL with pgvector**.
- **Hosting.** n8n should run on a server (VPS) with a domain and HTTPS, not on a laptop.
- **Allowed origins.** For the demo, CORS allows `*`. In production it should allow only the client's website.
- **Automatic updates.** The loader could start automatically when the Drive file changes (Google Drive trigger).
- **Lead capture.** Next step: when a visitor wants a call, the bot can collect name and email and send them to my [CRM Lead Automation](https://github.com/maximyellowrock/crm-lead-automation) workflow.

---

## 🐧 Environment

Built and tested on **Kubuntu Linux** with n8n running in a **Docker** container.

---

## 📁 Files

```
ai-chatbot-rag/
├── README.md
├── index.html                    demo website with the chat widget
├── irinov_bookkeeping_faq.txt    company information (fictional)
├── json/
│   ├── rag_load_knowledge.json
│   └── rag_chatbot.json
└── screenshots/
    ├── workflow_load_knowledge.png
    ├── workflow_chatbot.png
    └── chatbot_test.png
```

*Irinov Bookkeeping is a fictional company created for this project.*

---

## Author

**Maxim Irinov**
