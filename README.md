<div align="center">
  <a href="https://rizfie.github.io/portfolio/">
    <img src="./banner.svg" alt="Mohamad Hariz Rafie — AI & Machine Learning Engineer | Explore Portfolio" width="100%" />
  </a>

  <br />
  <br />

  <a href="https://rizfie.github.io/portfolio/">
    <img src="https://img.shields.io/badge/VISIT_INTERACTIVE_PORTFOLIO-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit Interactive Portfolio" />
  </a>
  <a href="https://huggingface.co/RizFie">
    <img src="https://img.shields.io/badge/Hugging_Face-10151f?style=for-the-badge&logo=huggingface&logoColor=FFD21E" alt="Hugging Face" />
  </a>
  <a href="https://www.linkedin.com/in/hariz-rafie">
    <img src="https://img.shields.io/badge/LinkedIn-10151f?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" />
  </a>
  <a href="mailto:harizrafie86@gmail.com">
    <img src="https://img.shields.io/badge/Email_Me-10151f?style=for-the-badge&logo=gmail&logoColor=f87171" alt="Email Me" />
  </a>
</div>

<br />

> [!IMPORTANT]
> **For Recruiters & Hiring Managers:** I am actively seeking an **AI / ML Engineering Internship** (**15 March 2027 – 18 June 2027**, 14 weeks; extendable until **10 September 2027** — open to Kuala Lumpur / Selangor on-site, hybrid, or remote).
>
> - **Degree:** B.Sc. (Hons.) Intelligent Systems Engineering, UiTM Kedah — **CGPA 3.86 / 4.00** *(Continuous Dean's List)*
> - **Prior Qualification:** Diploma in Computer Science, UiTM Raub — **CGPA 3.74 / 4.00** *(Vice Chancellor's Awardee)*
> - **Best Starting Point:** Visit **[rizfie.github.io/portfolio](https://rizfie.github.io/portfolio/)** for interactive project previews, system architecture breakdowns, verified benchmarks, and direct recruiter contact.

---

## Flagship Project — Eleuthia-v3

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://rizfie.github.io/portfolio/#projects">
        <img src="https://rizfie.github.io/portfolio/eleuthia.png" alt="Eleuthia-v3 Clinical Web Interface" width="100%" />
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>Amino Acid Mutation Pathogenicity Prediction</h3>
      <p>
        Fine-tuned <strong>Meta ESM-2 35M</strong> (<code>facebook/esm2_t12_35M_UR50D</code>) with PyTorch FP16 and Focal Loss to classify cancer missense variants from protein sequences.
      </p>
      <ul>
        <li><strong>Architecture Breakthrough:</strong> Engineered an explicit substitution inductive bias (<code>&lt;cls&gt; [wt_aa] [mut_aa] &lt;eos&gt; [500-residue window] &lt;eos&gt;</code>), solving RoPE cross-window matching limits in earlier iterations.</li>
        <li><strong>Verified Benchmark (2,107 clean test variants):</strong> <strong>0.931 ROC-AUC</strong> (vs. 0.783 v1 / 0.744 v2), <strong>86.6% accuracy</strong>, <strong>0.857 Macro F1</strong>, and <strong>0.715 MCC</strong>.</li>
        <li><strong>Context Generalization:</strong> Outperformed pure substitution-memorization baselines by <strong>+10.4%</strong> on non-extreme variants.</li>
      </ul>
      <p>
        <a href="https://huggingface.co/RizFie/Eleuthia-v3">
          <img src="https://img.shields.io/badge/Model-RizFie%2FEleuthia--v3-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face Model" />
        </a>
        <a href="https://rizfie.github.io/portfolio/#projects">
          <img src="https://img.shields.io/badge/Case_Study-Portfolio-0284c7?style=flat-square" alt="Portfolio Case Study" />
        </a>
      </p>
    </td>
  </tr>
</table>

---

## Selected Engineering Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/RizFie/ATHENA">ATHENA — Local-First Autonomous Agent</a></h3>
      <a href="https://github.com/RizFie/ATHENA">
        <img src="https://rizfie.github.io/portfolio/athena.png" alt="Athena Local-First Autonomous Research Agent CLI" width="100%" />
      </a>
      <p>
        Offline autonomous research agent running <strong>Qwen3 4B (GGUF)</strong> via Ollama on a CPU-only 16GB RAM laptop with <strong>$0.00</strong> API cost. Features dynamic JSON schema tool routing, <code>curl_cffi</code> scraping, SQLite memory, and keyword-window RAG context trimming (~78–94% prompt reduction).
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/RizFie/NyahMuk">NyahMuk — CV & Spatial Risk Forecasting</a></h3>
      <a href="https://github.com/RizFie/NyahMuk">
        <img src="https://rizfie.github.io/portfolio/NyahMuk.png" alt="NyahMuk Mosquito Breeding Risk Dashboard" width="100%" />
      </a>
      <p>
        Built for the <em>Sime Darby Property Township of Tomorrow Hackathon 2026</em>. Combines <strong>YOLO</strong> stagnant-water detection, an asynchronous <strong>FastAPI</strong> inference pipeline, and a <strong>Next.js</strong> interactive GIS heatmap with a 7-day predictive risk slider.
      </p>
    </td>
  </tr>
</table>

| System | Architecture & Engineering Highlights | Core Stack | Link |
| :--- | :--- | :--- | :---: |
| **Smart Aeration System** | Edge predictive aquaculture telemetry using onboard rolling-window linear regression (`dT/dt`) on **ESP32** (`DS18B20`) to actuate cooling/aeration relays before critical thresholds breach. | `ESP32` `C++` `PlatformIO` `Firebase` `Next.js 16` | [Repo](https://github.com/RizFie/Smart_Aeration_System) |
| **AetherHR** *(Hackathon)* | Multi-agent HR legal RAG platform (*Deriv AI Hackathon 2026*) using a cyclic **LangGraph** state machine for MY / SG / HK statutory contract drafting and grounded policy Q&A. | `LangGraph` `Gemini 2.5 Flash` `BGE` `ChromaDB` `PostgreSQL` | [Case Study](https://rizfie.github.io/portfolio/#projects) |
| **WhatsApp Enterprise RAG** | Automated PDF SOP ingestion from Google Drive, chunk sanitization, semantic vector storage, and instant field-staff Q&A delivered over WhatsApp Business API. | `n8n` `OpenAI Embeddings` `Airtable` `WhatsApp API` | [Repo](https://github.com/RizFie/n8n-WhatsApp-Enterprise-RAG-AI-Agent) |
| **GA Optimization & NLP** | From-scratch Python Genetic Algorithm for non-convex parameter tuning alongside 10-fold CV sentiment benchmarking (Naive Bayes, Linear SVM, Random Forest) on 1,200 Play Store reviews. | `Python` `Scikit-learn` `RapidMiner` `TF-IDF` | [GA](https://github.com/RizFie/genetic_algorithm) · [NLP](https://github.com/RizFie/Grab-App-Sentiment-Analysis) |

---

## Technical Stack

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **AI & Machine Learning** | ![PyTorch](https://img.shields.io/badge/PyTorch-10151f?style=flat-square&logo=pytorch&logoColor=EE4C2C) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-10151f?style=flat-square&logo=huggingface&logoColor=FFD21E) ![Meta ESM-2](https://img.shields.io/badge/Meta_ESM--2-10151f?style=flat-square&logo=meta&logoColor=0467DF) ![LangChain](https://img.shields.io/badge/LangChain-10151f?style=flat-square&logo=langchain&logoColor=1C3C3C) ![LangGraph](https://img.shields.io/badge/LangGraph-10151f?style=flat-square&logo=langchain&logoColor=38bdf8) ![Ollama](https://img.shields.io/badge/Ollama_GGUF-10151f?style=flat-square&logo=ollama&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-10151f?style=flat-square&logo=scikitlearn&logoColor=F7931E) ![RapidMiner](https://img.shields.io/badge/RapidMiner-10151f?style=flat-square&logoColor=white) |
| **Full-Stack & Automation** | ![Python](https://img.shields.io/badge/Python-10151f?style=flat-square&logo=python&logoColor=3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-10151f?style=flat-square&logo=fastapi&logoColor=009688) ![TypeScript](https://img.shields.io/badge/TypeScript-10151f?style=flat-square&logo=typescript&logoColor=3178C6) ![Next.js](https://img.shields.io/badge/Next.js-10151f?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-10151f?style=flat-square&logo=react&logoColor=61DAFB) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-10151f?style=flat-square&logo=tailwindcss&logoColor=06B6D4) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-10151f?style=flat-square&logo=postgresql&logoColor=4169E1) ![Prisma](https://img.shields.io/badge/Prisma-10151f?style=flat-square&logo=prisma&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-10151f?style=flat-square&logo=n8n&logoColor=EA4B71) |
| **Embedded & Edge IoT** | ![ESP32](https://img.shields.io/badge/ESP32-10151f?style=flat-square&logo=espressif&logoColor=E7352C) ![C++](https://img.shields.io/badge/C%2FC%2B%2B-10151f?style=flat-square&logo=cplusplus&logoColor=00599C) ![PlatformIO](https://img.shields.io/badge/PlatformIO-10151f?style=flat-square&logo=platformio&logoColor=FF7F00) ![Firebase](https://img.shields.io/badge/Firebase_RTDB-10151f?style=flat-square&logo=firebase&logoColor=FFCA28) ![Edge Regression](https://img.shields.io/badge/Edge_Regression-10151f?style=flat-square&logoColor=fbbf24) ![DS18B20](https://img.shields.io/badge/OneWire_%2F_DS18B20-10151f?style=flat-square&logoColor=34d399) |
| **Data & Tooling** | ![Pandas](https://img.shields.io/badge/Pandas-10151f?style=flat-square&logo=pandas&logoColor=150458) ![NumPy](https://img.shields.io/badge/NumPy-10151f?style=flat-square&logo=numpy&logoColor=013243) ![SQLite](https://img.shields.io/badge/SQLite-10151f?style=flat-square&logo=sqlite&logoColor=003B57) ![Jupyter](https://img.shields.io/badge/Jupyter-10151f?style=flat-square&logo=jupyter&logoColor=F37626) ![Git](https://img.shields.io/badge/Git-10151f?style=flat-square&logo=git&logoColor=F05032) ![Linux](https://img.shields.io/badge/Linux_%2F_Bash-10151f?style=flat-square&logo=linux&logoColor=FCC624) |

---

## Experience, Leadership & Academics

- **Information Technology Intern — Majlis Daerah Raub** *(Sep 2024 – Feb 2025)*: Engineered and deployed a production **Next.js / TypeScript** Room Booking System across municipal departments, automated staff approval PDF pipelines via Google Workspace/Autocrat, and co-facilitated a 2-day generative AI staff upskilling workshop.
- **Leadership & Hackathons**: Project Leader for **SULAM: MAIN 2.0 Kedah Digital Festival 2026** (UiTM Kedah × Penang Science Cluster), Vice President of **COSMIC Club** (2025/2026), and active competitor at **Deriv AI Hackathon 2026**, **Sime Darby Property Hackathon 2026**, and **ProSolve National 2025**.
- **Academic Standing**: **3.86 / 4.00 CGPA** in B.Sc. (Hons.) Intelligent Systems Engineering (UiTM Kedah, expected Jul 2027) · **3.74 / 4.00 CGPA** in Diploma in Computer Science (UiTM Raub, Vice Chancellor's Awardee).

---

<div align="center">
  <h3>Want the full interactive walkthrough, benchmarks, and case studies?</h3>
  <p>
    <a href="https://rizfie.github.io/portfolio/">
      <img src="https://img.shields.io/badge/EXPLORE_FULL_PORTFOLIO_AT_RIZFIE.GITHUB.IO%2FPORTFOLIO-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Explore Full Portfolio" />
    </a>
  </p>
  <p>
    <a href="mailto:harizrafie86@gmail.com">harizrafie86@gmail.com</a> ·
    <a href="https://wa.me/601125743013">WhatsApp (+60 11-2574 3013)</a> ·
    <a href="https://www.linkedin.com/in/hariz-rafie">LinkedIn</a> ·
    <a href="https://huggingface.co/RizFie">Hugging Face</a>
  </p>
</div>
