<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:1e3a5f&height=240&section=header&text=Pranav%20Chaudhari&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Applied%20ML%20·%20AI%20Systems%20·%20Full-Stack%20Development&descAlignY=60&descSize=16" />
</p>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pranavchaudhari07)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:chaudharipranav057@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Pranav-Chaudhari07)

</div>

---

Second-year B.Tech CSE (Data Science) student at R.C. Patel Institute of Technology, Shirpur. My focus is applied ML and AI systems — building pipelines that work under real-world constraints, not just on clean benchmarks. I want to understand where models fail, how to connect LLMs to actual data, and what it takes to ship inference APIs that hold up in production.

Interned at **Vault of Code** twice — first as a Software Development Intern building production web interfaces, then as an AI & Prompt Engineering Intern designing LLM pipelines that reduced generation latency by 15%.

---

## Projects

### [AI Document Fraud Detection](https://github.com/Pranav-Chaudhari07)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)

Document authenticity verification system using deep learning. Achieves **84%+ classification accuracy** on 150+ document images with a live Flask REST API serving real-time predictions.

**Architecture:**
- EfficientNetB0 transfer learning (fine-tuned from ImageNet weights) chosen after benchmarking against simpler CNN baselines on accuracy vs. inference speed tradeoff
- OpenCV preprocessing pipeline: noise removal, adaptive thresholding, and augmentation applied before model input to improve robustness across document quality variations
- Flask REST API with a responsive web interface — returns prediction label and confidence score on each request

**Three decisions I had to think through:**

**How deep to fine-tune** — Freezing all EfficientNetB0 layers gave lower accuracy; fine-tuning the top layers pushed it to 84%+. The risk was overfitting on a small dataset (150+ images), managed with dropout and data augmentation on the minority fraud class.

**Preprocessing as a first-class concern** — Early runs showed high variance on low-quality scans. Adding adaptive thresholding and noise reduction in OpenCV before inference stabilised predictions significantly. The preprocessing pipeline ended up being as important as the model architecture.

**API design for live inference** — Chose Flask over a heavier framework to keep the serving layer lightweight. The REST API accepts an image upload, runs the full preprocessing + inference pipeline, and returns structured JSON with label and confidence — usable directly from a frontend or another service.

---

### [Groq AI Data Analyst Dashboard](https://github.com/Pranav-Chaudhari07)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_API-F55036?style=flat-square&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

Natural language analytics platform — upload a CSV or Excel file, ask questions in plain English, get SQL results and visualisations back. No SQL knowledge required.

**Architecture:**
- Groq API (Llama 3.3 70B) translates NLP prompts into optimised SQL queries in real time — the LLM acts as a query compiler, not a chatbot
- DuckDB runs the generated SQL directly on the in-memory dataframe — no external database needed, low latency, works entirely on the uploaded file
- Streamlit frontend handles file upload, chat interface, and dynamic chart rendering in a single script

**What made this interesting:**

**LLM as a query layer** — The core design decision was treating the LLM as a SQL translator rather than a general assistant. This keeps outputs structured and auditable: every answer traces back to a SQL query the user can inspect.

**DuckDB for in-process analytics** — Using DuckDB meant I could run analytical SQL on Pandas DataFrames without spinning up a database server. It handles aggregations and joins on uploaded files in milliseconds, which matters for a demo-able interactive tool.

---

### [Pathfinder — Course Recommendation System](https://github.com/Pranav-Chaudhari07)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Personalised learning path recommender that generates career-aligned course sequences from a user's skill profile and interests.

**Architecture:**
- Collaborative and content-based filtering via Scikit-learn — hybrid approach handles cold-start (new users with no history) better than either method alone
- MongoDB stores user skill profiles, interaction history, and course metadata — document structure fits naturally since user profiles are heterogeneous
- Flask REST API exposes recommendation endpoints consumed by a JavaScript frontend; career roadmap generation is a separate endpoint that chains recommendations into a learning sequence

---

## Experience

**AI & Prompt Engineering Intern — Vault of Code** *(Jan 2025 – Mar 2025)*

Designed structured prompt engineering pipelines to automate content generation workflows using LLM APIs. Built reusable prompt templates that improved response accuracy and reduced generation latency by **15%**. Integrated AI models into internal tools, cutting manual effort in document processing and data extraction.

**Software Development Intern — Vault of Code** *(Jun 2024 – Aug 2024)*

Developed responsive UI components in HTML, CSS, and JavaScript for the **EDITKARO.IN** production platform. Optimised cross-device layout and visual consistency across **10+ web pages**. Collaborated via Git/GitHub for version control and iterative design improvements.

---

## Technical Focus

| Domain | Stack |
|--------|-------|
| Languages | Python · Java · C · PHP |
| ML & AI | TensorFlow/Keras · Scikit-learn · OpenCV · NumPy · Pandas |
| NLP & LLMs | Groq API (Llama 3.3 70B) · Prompt Engineering · LLM Pipelines |
| Backend | Flask · REST APIs |
| Frontend | HTML5 · CSS3 · JavaScript · Streamlit |
| Databases | MySQL · MongoDB · SQLite · DuckDB |
| Tools | Git · GitHub · Docker · Postman · VS Code |
| Concepts | Deep Learning · Transfer Learning · NLP · OOP · Data Structures |

---

## Currently

- Extending the document fraud detection system with broader document type support
- Exploring MLOps fundamentals — model versioning, monitoring, and CI/CD for ML pipelines
- Preparing for **Amazon ML Summer School 2026** — revisiting probability, optimisation, and deep learning fundamentals
- Contributing to **Data Polaris**, the AI & Data Science club at RCPIT
- Looking for **ML / Data Science / Data Analyst internship** roles (remote preferred)

---

## Achievements

- 🧩 **500+ problems** solved on CodeChef — consistent practice on Data Structures & Algorithms
- 🤖 **National Finalist** — IIT Indore Robo Soccer Competition
- ☁️ **Google Cloud Arcade Trooper** Milestone
- 🛠️ **AWS AI for Bharat Hackathon** participant — built a Government Schemes Chatbot

---

## Stats

<div align="center">

<sub>Stats reflect public repository activity.</sub><br/><br/>

<img src="https://github-readme-stats.vercel.app/api?username=Pranav-Chaudhari07&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&rank_icon=github" height="150"/>
&nbsp;&nbsp;
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Pranav-Chaudhari07&theme=tokyonight&hide_border=true&layout=compact&langs_count=5" height="150"/>

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=Pranav-Chaudhari07&theme=tokyonight&hide_border=true)](https://git.io/streak-stats)

</div>

---

<div align="center">

`chaudharipranav057@gmail.com` · [LinkedIn](https://www.linkedin.com/in/pranavchaudhari07) · [GitHub](https://github.com/Pranav-Chaudhari07)

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a5f,100:0f172a&height=120&section=footer" />
</p>
