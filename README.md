# Hi, I'm Kunal Bisht 👋

I'm an AI/ML engineer from Pithoragarh, India 🏔️, focused on building LLM pipelines, RAG systems, and full-stack applications. I've spent the past couple of years learning how to take AI features from prototype to something that actually works in production.

📫 **kunalbisht909@gmail.com** · [LinkedIn](https://linkedin.com/in/kunalhere)

---

## 🔨 What I've Been Working On

### [TranscriptAI](https://github.com/Titankunal/Transcript-ai) — AI Meeting Intelligence
An end-to-end transcript analysis app built with FastAPI and Streamlit. It takes audio, transcribes it, and runs NLP pipelines to extract intents, anonymize PII, and summarize key points.

- Dual-provider LLM setup (Groq → Ollama → fallback) so it doesn't break when one goes down
- Position-based NER for PII anonymization before anything hits the LLM
- Rule-based hallucination guard — compares claims against source text without asking the model to judge itself
- Soft intent detector across 16 patterns; took 4 fix cycles to get from ~22% to ~75–85% accuracy
- `Python` · `FastAPI` · `Streamlit` · `spaCy`

### [RAG-Wikipedia](https://github.com/Titankunal/rag-wikipedia) — Open-Book QA over 241k Articles
A retrieval-augmented QA system built on top of a large Wikipedia index. The main goal was to reduce hallucination by grounding every answer in retrieved source text.

- Indexed 241k articles into ~39k semantic chunks with FAISS
- Benchmarked faithfulness using DeepEval — 100% on the test set
- Sub-50ms vector search on CPU
- `Python` · `LangChain` · `FAISS` · `FastAPI`

### TransitIntel — Transport Delay Predictor
An ML pipeline for predicting bus/transit delays, from raw CSV ingestion to a deployed prediction API with dashboards.

- XGBoost model with feature engineering on historical delay data
- 4 Plotly dashboards for exploring predictions interactively
- Deployed with Gunicorn + Nginx
- `Python` · `XGBoost` · `Flask` · `Bootstrap`

### Backend Engineering (Freelance / Contract)
Worked on production backends for a few small platforms — mainly Node.js + MongoDB.

- Reduced API response time from ~300ms to ~85ms through query profiling and indexing
- JWT-based RBAC for a platform with 5,000+ users
- Migrated a monolith to microservices; sped up deploys noticeably
- `Node.js` · `MongoDB` · `Docker` · `GitHub Actions`

---

## 🛠️ Skills

**Languages:** Python, TypeScript, JavaScript  
**AI/ML:** LangChain, FAISS, DeepEval, spaCy, scikit-learn, TensorFlow, PyTorch  
**Backend:** FastAPI, Flask, Node.js, Express  
**Frontend:** React, Next.js, Tailwind CSS  
**Databases:** MongoDB, PostgreSQL, Redis  
**Tools:** Docker, GitHub Actions, Nginx, AWS, GCP  

---

## 📚 Currently Learning

- Hybrid dense/sparse retrieval for better RAG performance
- RAGAS and other LLM evaluation frameworks
- Agentic AI patterns and multi-step reasoning

---

## 📊 GitHub Stats

![Kunal's GitHub Stats](https://github-readme-stats.vercel.app/api?username=Titankunal&show_icons=true&theme=tokyonight&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Titankunal&layout=compact&theme=tokyonight&hide_border=true)

---

Open to **AI Engineer / GenAI Developer** roles. Feel free to reach out!
