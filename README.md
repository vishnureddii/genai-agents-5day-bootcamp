# genai-agents-5day-bootcamp

# 🤖 AI Agents – 5 Day Intensive (Vibe Coding with Google)

This repository contains my **hands-on learning, experiments, and projects**
from the **5-Day AI Agents: Intensive Vibe Coding Course with Google**.

The focus of this course and repository is to move **beyond chatbots**
and build **agentic systems** that can reason, use tools, manage context,
ensure quality, and operate in production environments.

---

## 🚀 Course Themes & What I Built

### ✅ Day 1 – Introduction to Agents & Vibe Coding  
**Theme:** *Natural language as the new coding language*

- Transitioned from traditional AI chatbots to **autonomous agents**
- Implemented a basic **agent loop** (Reason → Act → Observe)
- Explored *vibe coding* where natural language instructions guide behavior
- Built **semantic search** using Gemini embeddings as a foundation

📁 Folder: `day-1-foundations/`

---

### ✅ Day 2 – Agent Tools & Interoperability  
**Theme:** *10x agents*

- Built **tool‑calling agents** (calculator, search, code execution)
- Explored **agent-to-agent communication**
- Designed planner–executor agent patterns
- Learned when tools reduce hallucinations and improve reliability

📁 Folder: `day-2-tools/`

---

### ✅ Day 3 – Context Engineering: Sessions, Skills & Memory  
**Theme:** *Skilled agents*

- Implemented **session memory** for conversational continuity
- Designed **long‑term memory** using embeddings + retrieval
- Built reusable **agent skills**
- Learned token‑efficient context strategies instead of dumping history

📁 Folder: `day-3-context-memory/`

---

### ✅ Day 4 – Agent Quality & Security  
**Theme:** *Quality agents*

- Added **guardrails** to control hallucinations
- Implemented **evaluation checks** (faithfulness, relevance)
- Tested **prompt injection and misuse scenarios**
- Understood new security risks unique to agentic systems

📁 Folder: `day-4-quality-security/`

---

### ✅ Day 5 – Prototype to Production  
**Theme:** *From Vibe to Live*

- Combined RAG + tools + memory into a **final agent application**
- Added **logging and observability**
- Considered **latency, cost, and failure handling**
- Learned how to graduate agents from local demos to production systems

📁 Folder: `day-5-production/`

---

## 🧠 Key Concepts Practiced

- Retrieval‑Augmented Generation (RAG)
- Embeddings & Vector Similarity Search
- Agent loops (ReAct‑style reasoning)
- Tool calling and interoperability
- Context engineering (sessions, memory, skills)
- Guardrails, evaluation, and security
- Production considerations for AI agents

---

## 🛠️ Tech Stack

- **LLMs & Embeddings:** Google Gemini
- **Frameworks:** LangChain
- **Language:** Python
- **Vector Search:** FAISS / Chroma
- **Patterns:** RAG, Agentic workflows, Tool calling

---

## 📂 Repository Structure

```text
ai-agents-vibe-coding-google/
│
├── day-1-foundations/
├── day-2-tools/
├── day-3-context-memory/
├── day-4-quality-security/
├── day-5-production/
│
├── experiments/
│   ├── temperature_tests.py
│   ├── prompt_variations.md
│   └── failure_cases.md
│
├── utils/
│   ├── embeddings.py
│   ├── vector_store.py
│   └── prompts.py
│
├── requirements.txt
├── .env.example
└── README.md
