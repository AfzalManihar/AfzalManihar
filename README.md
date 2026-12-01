<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=280&section=header&text=Afzal%20Manihar&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Agentic%20AI%20%7C%20GenAI%20Application%20Developer&descAlignY=55&descSize=20" width="100%"/>

<br/>

<a href="https://git.io/typing-svg">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=750&lines=Building+AI+Agents+and+GenAI+Applications;LangGraph+%7C+LangChain+%7C+LLMs;RAG+%7C+Hybrid+Search+%7C+Evaluation;Python+%7C+FastAPI+%7C+Qdrant;Turning+AI+Ideas+Into+Working+Applications" alt="Typing SVG"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Agentic%20AI-Developer-6D28D9?style=flat-square"/>
<img src="https://img.shields.io/badge/Generative%20AI-Applications-7C3AED?style=flat-square"/>
<img src="https://img.shields.io/badge/Python-Developer-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Mumbai-India-8B5CF6?style=flat-square"/>

<br/><br/>

<a href="https://github.com/AfzalManihar/Priorly-AI-Patent-Search">
<img src="https://img.shields.io/badge/Featured%20Project-Priorly%20Patent%20Search-8B5CF6?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://priorly-ai-patent-search.vercel.app/wake.html">
<img src="https://img.shields.io/badge/Live%20Demo-Try%20Priorly-16A34A?style=for-the-badge&logo=vercel&logoColor=white"/>
</a>

<br/>

<a href="https://github.com/AfzalManihar/lumina-ai-tutor">
<img src="https://img.shields.io/badge/Featured%20Project-Lumina%20AI%20Tutor-8B5CF6?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://lumina-ai-tutor-b5229.containers.snapdeploy.app/">
<img src="https://img.shields.io/badge/Live%20Demo-Try%20Lumina%20Tutor-16A34A?style=for-the-badge&logo=react&logoColor=white"/>
</a>

<br/><br/>

<a href="https://afzalmanihar.github.io">
<img src="https://img.shields.io/badge/Portfolio-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white"/>
</a>
<a href="https://linkedin.com/in/afzal-manihar-bb0183308/">
<img src="https://img.shields.io/badge/LinkedIn-6D28D9?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:afzalmanihar429@gmail.com">
<img src="https://img.shields.io/badge/Email-5B21B6?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://github.com/AfzalManihar">
<img src="https://img.shields.io/badge/GitHub-4C1D95?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=AfzalManihar&label=Profile%20Views&color=8b5cf6&style=flat-square"/>
<img src="https://img.shields.io/github/followers/AfzalManihar?label=Followers&style=flat-square&color=7c3aed"/>

</div>

---

## 🟣 About Me

Hi, I'm **Afzal Manihar**, a developer interested in building practical AI applications using Generative AI, Large Language Models, and Agentic AI.

I enjoy turning AI concepts into working applications, from adaptive tutoring systems and multi-agent workflows to retrieval systems that are measured honestly instead of just demoed.

My focus is on developing systems that go beyond generating text by incorporating tool usage, structured workflows, evaluation, guardrails, and human oversight.

### 🔭 Areas of Interest

- 🤖 Agentic AI and multi-agent systems
- 🧠 Large Language Models and GenAI applications
- 🔗 LangChain and LangGraph
- 📚 Retrieval-Augmented Generation (RAG) and hybrid search
- 📏 Retrieval evaluation and LLM observability
- 🔌 Model Context Protocol (MCP)
- 🎓 Adaptive AI tutoring and instructional design
- 🚀 AI application development and deployment

### 🎯 Open To

- Agentic AI Developer opportunities
- Generative AI Developer opportunities
- AI/ML and Data Science roles
- Open-source AI projects and collaboration

---

## 🟣 Featured Projects

<details>
<summary><b>🔬 Priorly: AI Patent Prior-Art Search · Hybrid Retrieval · Honest Evaluation</b></summary>

<br/>

An explainable patent search engine that breaks a patent claim into technical elements, searches with both keywords and semantic meaning, fuses and reranks the candidates, and shows matching passages with claim-element coverage.

What makes it different: **every stage is measured against examiner citations, with leakage controls and confidence intervals.** The honest finding is that adding a cross-encoder reranker did not measurably improve retrieval, and the project reports that instead of hiding it.

<div align="center">

| Aspect | Details |
|---|---|
| **Stack** | Python, FastAPI, Qdrant, BGE embeddings and reranker, BM25, Groq, SQLite, Pydantic, Docker, Pytest, GitHub Actions |
| **Retrieval Pipeline** | Claim decomposition → HyDE → BM25 + dense retrieval → Reciprocal Rank Fusion → cross-encoder reranking |
| **Explainability** | Passage highlighting, claim-element coverage, ranking trace, AI explanations |
| **Evaluation** | Recall@10, Precision@10, MRR, bootstrap 95% CIs on DEV and TEST splits; leakage controls |
| **Corpus** | 5,803 patents, about 124,000 chunks |
| **Guardrails** | Prompt-injection screening, output checks, token accounting, daily token limit |
| **Exports** | PDF reports and CSV |
| **Mentor** | Built under the guidance of Kartik Gupta Sir |
| **Repository** | [View on GitHub](https://github.com/AfzalManihar/Priorly-AI-Patent-Search) |
| **Live Demo** | [Try Priorly](https://priorly-ai-patent-search.vercel.app/wake.html) (first load can take 2 to 3 minutes) |

</div>

**Measured result:** Recall@10 landed around 0.10 to 0.15 across stages, and all confidence intervals overlap, so no stage is measurably better on this corpus.

**What I learned:** A pipeline that looks good in a demo can still fail a proper measurement. Building the evaluation harness mattered more than adding another model.

</details>

<details>
<summary><b>🎓 Lumina AI Tutor: Adaptive Teaching · Gagne × Merrill · LangGraph</b></summary>

<br/>

A full-stack adaptive AI tutor that changes its approach when a learner struggles, instead of repeating the same explanation.

It combines **Gagné's Nine Events of Instruction** and **Merrill's First Principles of Instruction** to guide lesson design and practice.

<div align="center">

| Aspect | Details |
|---|---|
| **Stack** | LangGraph, Groq, FastAPI, React + TypeScript, MongoDB, Pinecone, Pydantic, Docker |
| **Instructional Design** | Gagné × Merrill |
| **Adaptive Teaching** | 5-level ladder: hint, worked example, backward diagnosis, new representation, human handoff |
| **Mastery Rule** | Two correct answers on different variants; spaced revision at 1, 3, 7, 14, 30 days |
| **RAG** | Answers over your own PDFs with filename and page citations |
| **Guardrails** | Input guardrails, query router, response checks, account-scoped learner memory |
| **Human-in-the-Loop** | Structured teacher handoff packet when learners repeatedly struggle |
| **Mentor** | Built under the guidance of Kartik Gupta Sir |
| **Repository** | [View on GitHub](https://github.com/AfzalManihar/lumina-ai-tutor) |
| **Live Demo** | [Try Lumina Tutor](https://lumina-ai-tutor-b5229.containers.snapdeploy.app/) (hosted demo uses a built-in sample lesson) |

</div>

**How it works:** The lesson workflow builds and checks learning content, while the tutoring workflow tracks attempts and learner difficulties. When repeated attempts fail, the system generates a handoff packet with error patterns and suggested next steps.

**Key features:**

- Structured lesson and exercise design
- Adaptive teaching strategies
- Mastery tracking and spaced revision
- Teacher handoff and revisit scheduling
- Evaluation harness for retrieval, citations, groundedness, and prompt-injection handling

**What I learned:** Designing AI workflows that combine generation, evaluation, adaptive teaching, and human oversight.

</details>

<details>
<summary><b>📚 Agentic AI Learning: 17 Hands-On Notebooks</b></summary>

<br/>

A growing, topic-wise collection of Jupyter notebooks that I use to learn Agentic AI step by step, from tools and LangGraph to tracing, observability, and evaluation.

<div align="center">

| Aspect | Details |
|---|---|
| **Format** | 17 topic notebooks with a learning path, one-click Colab badges |
| **Topics** | Tools, LangGraph, RAG, memory, guardrails, tracing, observability, evals |
| **Repository** | [View on GitHub](https://github.com/AfzalManihar/Agentic-AI-Learning) |

</div>

</details>

<details>
<summary><b>✈️ TripMate AI: Multi-Agent Travel Planner</b></summary>

<br/>

A multi-agent travel planning application that coordinates specialized agents and external tools to help generate a trip plan.

<div align="center">

| Aspect | Details |
|---|---|
| **Stack** | Python, FastAPI, LangGraph, MCP, Groq, HTML/CSS/JavaScript |
| **Flight Integration** | AviationStack |
| **Destination Research** | Tavily |
| **Weather Integration** | Custom weather MCP server |
| **Human Review** | Human-in-the-Loop itinerary review |
| **Observability** | LangSmith tracing |
| **Repository** | [View on GitHub](https://github.com/AfzalManihar/TripMate-AI-Travel-Planner-Agent) |
| **Live Demo** | [Try TripMate AI](https://tripmate-ai-travel-planner-agent.onrender.com/) |

</div>

**Key features:**

- Multi-agent orchestration using LangGraph
- External tool integrations for travel research
- Weather information through MCP
- Human review before finalizing the itinerary
- PDF itinerary generation

**What I learned:** Connecting AI agents to external tools and coordinating multi-step workflows.

</details>

<details>
<summary><b>📄 ATS Resume Analyzer: Google Gemini</b></summary>

<br/>

An AI-powered resume analysis application that compares a resume with a job description and produces structured feedback.

<div align="center">

| Aspect | Details |
|---|---|
| **Stack** | Python, PyPDF2, Google Gemini API, JSON, Streamlit |
| **Analysis** | Resume and job-description matching |
| **Outputs** | ATS score, missing keywords, profile summary |
| **Deployment** | Streamlit Cloud |
| **Repository** | [View on GitHub](https://github.com/AfzalManihar/End-to-End-Resume-ATS-Tracking-with-AI-Gemini) |
| **Live Demo** | [Try the Application](https://end-to-end-resume-ats-tracking-with-ai-gemini-1.streamlit.app/) |

</div>

**Key features:**

- Resume text extraction using PyPDF2
- Job-description matching
- Missing keyword identification
- Structured JSON response handling
- Resume improvement suggestions
- API key management using Streamlit Secrets

</details>

<details>
<summary><b>📉 Telco Customer Churn Prediction System</b></summary>

<br/>

An end-to-end machine learning application that predicts customer churn using telecom customer data.

<div align="center">

| Aspect | Details |
|---|---|
| **Stack** | Python, Pandas, Scikit-learn, SMOTE, Streamlit |
| **Models** | Random Forest and SVM |
| **Preprocessing** | Missing-value handling, encoding, feature scaling |
| **Reported Performance** | 77% accuracy with Random Forest |
| **Repository** | [View on GitHub](https://github.com/AfzalManihar/telco_customer-churn-prediction) |
| **Live Demo** | [Try the Application](https://telcocustomer-churn-prediction-using-ml.streamlit.app/) |

</div>

**Key features:**

- Exploratory data analysis
- Class imbalance handling using SMOTE
- Model training and comparison
- Feature importance analysis
- Interactive prediction interface

</details>

<details>
<summary><b>📊 E-Commerce Sales Analysis</b></summary>

<br/>

A data analysis project exploring sales trends, top-performing products, and customer behavior to support data-driven decisions.

**Tech stack:** Python, Pandas, NumPy, Matplotlib, Seaborn

**Repository:** [View on GitHub](https://github.com/AfzalManihar/Python_E-Commerce_Sales_Analysis)

</details>

---

## 🟣 Tech Stack

### Languages and Databases

<p>
<img src="https://skillicons.dev/icons?i=python,mysql,mongodb,postgres,react,ts&theme=dark"/>
</p>

### AI, GenAI and Agent Development

<p>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-6D28D9?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/Groq%20API-F55036?style=for-the-badge"/>
<img src="https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge"/>
<img src="https://img.shields.io/badge/MCP-5B21B6?style=for-the-badge"/>
</p>

### Retrieval and Search

<p>
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Pinecone-1C1C1C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/BGE%20Embeddings-6C47A6?style=for-the-badge"/>
<img src="https://img.shields.io/badge/BM25%20%2B%20RRF-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Cross--Encoder%20Reranking-7C3AED?style=for-the-badge"/>
</p>

### Machine Learning and Data Analysis

<p>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"/>
<img src="https://img.shields.io/badge/Seaborn-4C1D95?style=flat-square"/>
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white"/>
</p>

### Application Development and Deployment

<p>
<img src="https://skillicons.dev/icons?i=fastapi,git,github,vscode,docker&theme=dark"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white"/>
<img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white"/>
<img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black"/>
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>
<img src="https://img.shields.io/badge/LangSmith-6D28D9?style=flat-square"/>
</p>

---

## 🟣 Education

**Bachelor of Information Technology**  
Shree Shankar Narayan College, Mumbai  
CGPA: 7.7/10 · 2022–2024

### Data Science with Generative AI

**Physics Wallah (PW)**  
*Pursuing · 2026–Present*

Current learning areas include Python, data analysis, SQL, machine learning, NLP, and Generative AI.

---

## 🟣 Courses and Certifications

- **Python for Data Science**, IBM
- **SQL**, HackerRank
- **GenAI for Data Analytics**, WsCubeTech
- **100 Days of Machine Learning**, CampusX
- **Python Programming Internship**, YBI Foundation

**Current Program:** Data Science with Generative AI, Physics Wallah (Pursuing)

---

## 🟣 Achievements

- 🏆 **Kaggle Titanic ML Competition:** Reported score of 0.77751 and global rank #4326.
- 🔬 **Honest Evaluation:** Built a patent search engine with leakage-controlled evaluation and reported results with confidence intervals, including the ones that did not favour my own reranker.
- 🤖 **AI Application Development:** Built projects covering patent retrieval, adaptive tutoring, multi-agent travel planning, and LLM-powered resume analysis.
- 🚀 **End-to-End Projects:** Worked on applications integrating Python, APIs, AI models, external tools, guardrails, and deployed interfaces.

---

## 🟣 GitHub Statistics

<div align="center">

<a href="https://github.com/AfzalManihar">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=AfzalManihar&theme=tokyonight" alt="GitHub Statistics"/>
</a>

<a href="https://github.com/AfzalManihar">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=AfzalManihar&theme=tokyonight" alt="Most Used Languages"/>
</a>

</div>

---

## 🐍 GitHub Contribution Snake

<div align="center">

<img src="https://raw.githubusercontent.com/AfzalManihar/AfzalManihar/output/github-contribution-grid-snake.svg" alt="GitHub Contribution Snake" width="100%"/>

</div>

---

## 🟣 Current Focus

```yaml
learning:
  - Agentic AI design patterns
  - LangGraph workflows and state management
  - RAG and retrieval evaluation
  - LLM evaluation, tracing and observability

building:
  - Adaptive AI tutoring systems
  - Explainable hybrid search and retrieval systems
  - Multi-agent applications with tool integrations
  - Reliable GenAI applications with guardrails and human oversight

exploring:
  - Model Context Protocol (MCP)
  - Better rerankers and retrieval quality on larger corpora
  - AI application deployment and monitoring

open_to:
  - Agentic AI Developer opportunities
  - Generative AI Developer opportunities
  - AI/ML and Data Science roles
  - Open-source AI collaboration
```

---

## 🟣 Connect With Me

<div align="center">

<a href="mailto:afzalmanihar429@gmail.com">
<img src="https://img.shields.io/badge/Email-6D28D9?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://linkedin.com/in/afzal-manihar-bb0183308/">
<img src="https://img.shields.io/badge/LinkedIn-5B21B6?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="https://github.com/AfzalManihar">
<img src="https://img.shields.io/badge/GitHub-4C1D95?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://afzalmanihar.github.io">
<img src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=vercel&logoColor=white"/>
</a>

<br/><br/>

*"Building AI systems that do more than answer. They reason, adapt, use tools, and get measured honestly."*

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=20,11,6&height=150&section=footer" width="100%"/>

</div>
