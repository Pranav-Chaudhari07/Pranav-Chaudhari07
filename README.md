<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:1e3a5f&height=240&section=header&text=Pranav%20Chaudhari&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Applied%20ML%20%C2%B7%20AI%20Systems%20%C2%B7%20Full-Stack%20Development&descAlignY=60&descSize=16" />
</p>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pranavchaudhari07)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:chaudharipranav057@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Pranav-Chaudhari07)

</div>

---

B.Tech CSE (Data Science), R.C. Patel Institute of Technology, Shirpur — graduating **May 2028**, CGPA **7.96/10**.
Focus: applied ML and AI systems — pipelines that work under real-world constraints, LLMs connected to actual data, inference APIs that hold up.

**Seeking paid Data / AI / SDE internships — mandatory internship semester Jul–Dec 2027; Summer 2027 also open. India / remote.**

---

## 📌 Pinned Projects

### 🛡️ [DocSecure — AI Document Fraud Detection](https://github.com/Pranav-Chaudhari07/AI-Document-Fraud-Detection) · [Live Demo](https://huggingface.co/spaces/PranavChaudhari/ai-document-fraud-detection)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)

Document authenticity verification — upload a document image, get **REAL / FAKE verdict with confidence score and risk level**. **84.1% test accuracy** (F1 0.8403) on 150+ document images.
- **Architecture:** EfficientNetB0 transfer learning, fine-tuned top layers; OpenCV preprocessing (noise removal, adaptive thresholding, augmentation); Flask REST API + Hugging Face live demo
- **Key decision:** preprocessing as first-class — low-quality scans caused high variance; adaptive thresholding stabilised predictions as much as model choice
- **Key decision:** fine-tune depth vs overfitting on a small dataset — dropout + minority-class augmentation

### 📊 [Groq AI Data Analyst](https://github.com/Pranav-Chaudhari07/groq-data-analyst) · [Live Demo](https://groq-ai-data-analyst.onrender.com)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Groq](https://img.shields.io/badge/Groq_API-F55036?style=flat-square&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

Ask questions in plain English over CSV/Excel — get **SQL results and charts, no SQL knowledge needed**.
- **Architecture:** Groq Llama 3.3 70B as English-to-SQL compiler → DuckDB in-process analytics on the uploaded file → Streamlit upload/chat/chart UI
- **Key decision:** LLM as query layer, not chatbot — every answer traces to an inspectable SQL query
- **Safety:** read-only single-SELECT enforcement, write/file functions blocked, row limits, BYOK API key

### 🧭 [Pathfinder — Course Recommendation System](https://github.com/Pranav-Chaudhari07/Pathfinder--Course-Recommendation-System) · [Live Demo](https://pathfinder-course-recommendation.onrender.com)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Personalised learning paths — skill quiz → **career-aligned course sequence with bookmarks**.
- **Architecture:** Node/Express REST API, MongoDB user profiles/bookmarks, vanilla JS frontend, hashed-password auth
- **Key decision:** quiz-first profiling handles cold-start — recommendations from declared skills/interests, no history needed
- **Engineering:** validation, duplicate handling, health endpoint, demo-mode fallback storage

### 🛡️ [CustomerGuard — Retention Risk Analytics](https://github.com/Pranav-Chaudhari07/Retention-Risk-Analytics) · [Live Demo](https://customerguard-retention-risk.onrender.com)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![SHAP](https://img.shields.io/badge/SHAP-Explainability-blue?style=flat-square)

Churn prediction with **explainable risk scores** — single + batch CSV prediction, dashboard. IBM Telco 7,043 records, **ROC-AUC 0.8412**, recall 78.07%.
- **Architecture:** ML pipeline + FastAPI serving, SHAP feature attribution per prediction, schema/row validation, upload caps
- **Key decision:** recall-first thresholding — missing a churner costs more than a false alarm in retention campaigns
- **Key decision:** SHAP explanations, not just scores — business users see *why* a customer is at risk

## 🤖 GenAI / AI Agents

| Project | Stack | Highlight |
|---|---|---|
| [HR & IT Helpdesk AI Agent](https://github.com/Pranav-Chaudhari07/hr-it-helpdesk-ai-agent) | LangGraph · ChromaDB RAG · MCP Postgres | Guardrails, voice, 10/10 eval |
| [Voice Sahayak](https://github.com/Pranav-Chaudhari07/voice-sahayak-for-scaler) | Voice AI · Hindi/Marathi | Voice-first kirana shop app |
| AWS AI for Bharat | LLM Chatbot | Government-schemes assistant |

## 📊 Data Analytics

| Project | Tool | Highlight |
|---|---|---|
| [Power BI Analytics Portfolio](https://github.com/Pranav-Chaudhari07/PowerBI-Analytics-Portfolio) | Power BI | 4 dashboards — retail, student performance, course recommendation, sales |

## 💻 SDE / Full-Stack

| Project | Stack | Highlight |
|---|---|---|
| [Aurelle Heights](https://github.com/Pranav-Chaudhari07/aurelle-heights) | Next.js · Three.js | Interactive 3D real-estate site · [Live](https://aurelle-heights.vercel.app) |
| [Order-to-Audit](https://github.com/Pranav-Chaudhari07/order-to-audit-nit-trichy) | Flask · SQLite | Orders → GST → stock → audit, 8/8 tests |

## 🏆 Hackathons

| Event | Project |
|---|---|
| Razorpay Hackathon | AI Sentinel |
| AWS AI for Bharat | Government-schemes chatbot |
| Scaler × Wispr | Voice Sahayak |
| WinterHacks | HR & IT Helpdesk AI Agent |

---

## 💼 Experience

| Role | Company | Period | Highlight |
|---|---|---|---|
| ML Intern | Zidio | Apr–May 2026 | FORESIGHT demand/inventory platform |
| AI Model Evaluation | Crossing Hurdles | Jul–Aug 2026 | LLM output evaluation |
| AI Content Writing Intern | InAmigos Foundation | Jan–Mar 2026 | AI content workflows |
| AI & Prompt Engineering Intern | Vault of Code | Jan–Mar 2025 | LLM pipelines, 15% latency reduction |
| Software Development Intern | Vault of Code | Jun–Aug 2024 | Production web interfaces, EDITKARO.IN |

## 🛠️ Skillset

| Domain | Stack |
|---|---|
| Languages | Python · Java · SQL · JavaScript · HTML/CSS |
| ML & AI | TensorFlow/Keras · Scikit-learn · OpenCV · Pandas · NumPy · SHAP |
| GenAI / LLMs | LangGraph · RAG · MCP · Groq (Llama 3.3 70B) · Prompt Engineering · LLM Evaluation |
| Backend | Flask · FastAPI · Node.js/Express · REST APIs · Streamlit |
| Frontend | React/Next.js basics · Three.js · HTML5 · CSS3 · JavaScript |
| Databases | MongoDB · MySQL · DuckDB · SQLite · ChromaDB |
| Data / BI | Power BI · Excel · Dashboards · Airflow (self-taught) |
| Tools | Git/GitHub · Docker · Postman · VS Code · Jupyter Notebook · Jira/Slack |


<p align="center">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG_%2B_MCP-7C3AED?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Groq_Llama_3.3_70B-F55036?style=for-the-badge&logo=meta&logoColor=white" />
  <img src="https://img.shields.io/badge/SHAP_Explainability-0EA5E9?style=for-the-badge&logo=shap&logoColor=white" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/LLM_Evaluation-111827?style=for-the-badge&logo=googleanalytics&logoColor=white" />
</p>

---

## 🎓 Certifications
![IBM](https://img.shields.io/badge/IBM-Python_for_Data_Science-052FAD?style=flat-square) ![Google](https://img.shields.io/badge/Google-Data_Analytics-4285F4?style=flat-square) ![DeepLearning.AI](https://img.shields.io/badge/DeepLearning.AI-ML_in_Production-FF6F00?style=flat-square) ![Meta](https://img.shields.io/badge/Meta-Front--End-0082FB?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-Cloud_Technical_Essentials-FF9900?style=flat-square) ![Google](https://img.shields.io/badge/Google-Git_%26_GitHub-4285F4?style=flat-square)

---

## 🔭 Currently
- Technical team, **Data Polaris** (AI/ML and Data Science club, RCPIT)
- **Training & Placement Cell Coordinator** — Data team, RCPIT
- Preparing Microsoft Fabric Analytics Engineer Associate

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a5f,100:0f172a&height=100&section=footer" />
</p>
