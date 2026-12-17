![Dinesh T — animated sunset name banner](profile-sunset.svg)

**Anime fan · AI engineer · Python developer**<br>
Chennai, India

I build systems that turn documents and operational data into answers people can check. Pick a project below to follow one input through the code.

| Explore | Try this first |
| :--- | :--- |
| **[Legal retrieval](https://github.com/DineshRocky07/Rag_CHATBOT)** | Choose a question, inspect the retrieved passage, and decide whether it supports the answer. |
| **[Agent workflows](https://github.com/DineshRocky07/LangChain--Agentic-AI)** | Track one tool call from the model's request to the result returned to the workflow. |
| **[Document extraction](https://github.com/DineshRocky07/SmartPDF-MCP)** | Pick one PDF field and compare the structured value with the source page. |

**Mini project · BigQuery MCP Chatbot — In progress**

I am building a Python chatbot with LiteLLM and MCP to answer questions like "Which columns are in this table?" and fetch sample rows from BigQuery using read-only tools.

| # | Mini challenge | What I’m learning |
| ---: | --- | --- |
| 1 | Build a basic LiteLLM chatbot | LLM requests, messages, tokens, and temperature |
| 2 | Implement tool calling manually | How a model requests a function and Python runs it |
| 3 | Build an MCP server | Tools, resources, prompts, and the MCP protocol |
| 4 | Build an MCP client | Connecting to a server, discovering tools, and calling them |
| 5 | Connect LiteLLM to MCP | How the agent returns tool results to the model and gets a final answer |
| 6 | Connect Python to BigQuery | Authentication, datasets, and tables |
| 7 | Expose BigQuery through MCP | Retrieving metadata and inspecting table schemas |
| 8 | Translate natural language into SQL | Using the actual table schema to generate SQL |
| 9 | Add safeguards and error handling | Read-only access, query validation, and cost limits |
| 10 | Complete and demonstrate the chatbot | Architecture, testing, and debugging |

[LinkedIn](https://www.linkedin.com/in/dineshofficial07/) · [Email](mailto:dineshofficialkd@gmail.com) · [Engineering experience](#-engineering-experience--impact)

---

## Repository directory

[Browse all repositories on GitHub](https://github.com/DineshRocky07?tab=repositories). This index lists the public repositories visible when the profile was updated.

<details>
<summary>Explore all 24 public repositories</summary>

| Repository | About |
| --- | --- |
| [first-web-memoriesfirst-web-memories](https://github.com/DineshRocky07/first-web-memoriesfirst-web-memories) | My first website — built from scratch with HTML & CSS (no AI), preserving my early web dev memories.     A personal memories project and my very first hand-coded website using HTML and CSS.     My first website built without AI — a nostalgic HTML & CSS project. |
| [affiliate-automation-public](https://github.com/DineshRocky07/affiliate-automation-public) | Python |
| [reflexion-agent](https://github.com/DineshRocky07/reflexion-agent) | reflexional-agent use Lang graph |
| [focus-os](https://github.com/DineshRocky07/focus-os) | own monitoring website for my own task |
| [litellm-learning](https://github.com/DineshRocky07/litellm-learning) | litellm-learning for prod  |
| [DineshRocky07](https://github.com/DineshRocky07/DineshRocky07) | Repository |
| [photograph_prd](https://github.com/DineshRocky07/photograph_prd) | TypeScript |
| [langgraph-learning](https://github.com/DineshRocky07/langgraph-learning) | Simple guides, tutorials, and code examples for learning LangGraph |
| [Rag_CHATBOT](https://github.com/DineshRocky07/Rag_CHATBOT) | Python |
| [Auto-Analysis-Log](https://github.com/DineshRocky07/Auto-Analysis-Log) |  An automated, one-click dashboard that leverages Generative AI to instantly visualize and analyze CSV datasets with interactive Plotly charts |
| [apps-script-devops-lab](https://github.com/DineshRocky07/apps-script-devops-lab) | Learning DevOps and CI/CD by building, versioning, testing, and deploying a Google Apps Script web application using Git, GitHub, GitHub Actions, and professional development workflows. |
| [new-](https://github.com/DineshRocky07/new-) | Repository |
| [ai-playground](https://github.com/DineshRocky07/ai-playground) | Do small task for brushup |
| [Crypto-Market-Tracker-agent](https://github.com/DineshRocky07/Crypto-Market-Tracker-agent) | pure langchain agent |
| [SmartPDF-MCP](https://github.com/DineshRocky07/SmartPDF-MCP) | MDX |
| [LangChain--Agentic-AI](https://github.com/DineshRocky07/LangChain--Agentic-AI) | Langchain_RAG_Beginner Instructor: Eden Marco |
| [ML_Learning](https://github.com/DineshRocky07/ML_Learning) | Learing ML for LMS |
| [Langchain_Learn](https://github.com/DineshRocky07/Langchain_Learn) | Langchain_RAG_Beginner use DeepLearning.AI course  |
| [docs](https://github.com/DineshRocky07/docs) | MDX |
| [MCP-pizza-Website](https://github.com/DineshRocky07/MCP-pizza-Website) | Python |
| [BalaPhoto](https://github.com/DineshRocky07/BalaPhoto) | HTML |
| [Git-GitHub-Learning](https://github.com/DineshRocky07/Git-GitHub-Learning) | Repository |
| [my-ai-servant-contract](https://github.com/DineshRocky07/my-ai-servant-contract) | My personal servant API design using OpenAPI 3.0.  |
| [Titanic_EDA_Analysis](https://github.com/DineshRocky07/Titanic_EDA_Analysis) | Jupyter Notebook |

</details>

### 👨‍💻 Executive Summary

Automation-focused **AI & GenAI Engineer** with **1.7+ years of production experience** delivering high-reliability Python automation, cloud data pipelines, real-time monitoring platforms, and intelligent developer tooling.

- 🏢 **Current Role**: **Graduate Trainee at VALEO**, scaling production automation, failure detection engines, and AI internal tools.
- ⚡ **Proven Impact**: Automated multi-hour weekly workflows into zero-touch pipelines, cutting execution times by up to **50%**.
- 🧠 **GenAI Specialization**: End-to-end **RAG pipelines**, **Agentic workflows** (LangChain, LangGraph, Model Context Protocol), vector databases (**Pinecone**), and **Google Gemini / Ollama** orchestration.
- 🌐 **Backend & Cloud**: High-performance **FastAPI** microservices, **GCP (BigQuery)** data pipelines, and responsive **Streamlit** applications.

---

### 🏗️ Production RAG & AI Agent Architecture

Here is the design blueprint I employ to build scalable, low-latency, and grounded Retrieval-Augmented Generation systems:

```mermaid
flowchart LR
    subgraph INGEST["📥 Document Ingestion & Parsing"]
        A["📄 Raw Unstructured Data<br/>(BNS 2023 / PDFs / Logs)"] --> B["⚙️ PyMuPDF Extraction & Cleaning"]
        B --> C["✂️ Semantic Chunking Engine"]
    end

    subgraph VECTOR["🧠 Embedding & Vector Store"]
        C --> D["⚡ Gemini Embeddings / Ollama"]
        D --> E[("🗄️ Pinecone Vector Database<br/>(HNSW Indexing)")]
    end

    subgraph RETRIEVAL["🔍 Grounded Retrieval Pipeline"]
        Q["👤 User Query"] --> R["🔎 Hybrid Semantic Search"]
        E -.-> R
        R --> S["📋 Context Reranker & Source Citations"]
    end

    subgraph SERVING["🚀 Orchestration & Serving"]
        S --> T["🧩 LangChain / LangGraph / MCP"]
        T --> LLM["✨ Google Gemini 2.5 Flash / Local LLM"]
        LLM --> API["⚡ FastAPI Microservice"]
        API --> UI["💻 Streamlit Frontend & Telemetry"]
    end

    classDef stage fill:#1e1e2e,stroke:#89b4fa,stroke-width:2px,color:#cdd6f4;
    classDef nodeStyle fill:#313244,stroke:#cba6f7,stroke-width:1px,color:#f5e0dc;
    class INGEST,VECTOR,RETRIEVAL,SERVING stage;
```

---

<details>
<summary>Try a retrieval experiment</summary>

Write two questions about the same document. Make the first answerable from a specific passage and the second depend on a detail the document omits. For each, record the retrieved passage and whether it supports the response. This separates retrieval failures from unsupported generation.

</details>

### 🌟 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏛️ <a href="https://github.com/DineshRocky07/Rag_CHATBOT">Rag_CHATBOT — Legal AI Assistant</a></h3>
      <p>A production-ready Retrieval-Augmented Generation pipeline answering questions on the <strong>Bharatiya Nyaya Sanhita (BNS) 2023</strong> using verified legal passages as grounding context.</p>
      <ul>
        <li>Chunked & embedded legal corpus using <strong>Gemini Embeddings</strong>.</li>
        <li>Indexed vectors in <strong>Pinecone</strong> with semantic similarity search.</li>
        <li>Served via <strong>FastAPI</strong> with interactive <strong>Streamlit</strong> frontend & cited legal sources to eliminate hallucinations.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/Gemini%202.5%20Flash-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
        <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square" />
        <img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
        <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>📄 <a href="https://github.com/DineshRocky07/SmartPDF-MCP">SmartPDF-MCP — Document AI Extraction</a></h3>
      <p>Enterprise-oriented document intelligence tool converting unstructured PDFs into structured, schema-validated JSON data.</p>
      <ul>
        <li>High-throughput extraction via <strong>PyMuPDF</strong> and <strong>Google GenAI SDK</strong>.</li>
        <li>Integrates <strong>Model Context Protocol (MCP)</strong> for seamless tool invocation across AI agents.</li>
        <li>Supports local and cloud model orchestration with <strong>Ollama</strong> and <strong>LangChain</strong>.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/MCP-4B5563?style=flat-square" />
        <img src="https://img.shields.io/badge/Google%20GenAI-4285F4?style=flat-square&logo=google&logoColor=white" />
        <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
        <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 <a href="https://github.com/DineshRocky07/LangChain--Agentic-AI">LangChain — Agentic AI Workflows</a></h3>
      <p>Autonomous AI agent experiments focusing on goal-directed multi-step reasoning, dynamic tool binding, and memory management.</p>
      <ul>
        <li>Implemented autonomous decision graphs using <strong>LangChain</strong> & <strong>LangGraph</strong>.</li>
        <li>Integrated self-correcting prompt chains and structured response parsers.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square" />
        <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" />
        <img src="https://img.shields.io/badge/Agentic%20AI-6E56CF?style=flat-square" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>📊 <a href="https://github.com/DineshRocky07/Auto-Analysis-Log">Auto-Analysis-Log — GenAI Analytics</a></h3>
      <p>Automated data visualization and exploratory analysis engine generating instant interactive dashboards from raw CSV datasets.</p>
      <ul>
        <li>Powered by Generative AI for automated trend synthesis and anomaly spotting.</li>
        <li>Generates dynamic, interactive <strong>Plotly</strong> visual reports in a single click.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
        <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" />
        <img src="https://img.shields.io/badge/GenAI-8E75B2?style=flat-square" />
      </p>
    </td>
  </tr>
</table>

---

### 🛠️ Technical Arsenal

| Category | Technologies & Tools |
| :--- | :--- |
| **Generative AI & LLMs** | `LangChain` `LangGraph` `Model Context Protocol (MCP)` `Google GenAI SDK` `Gemini 2.5 Flash` `Ollama` `Pinecone` `Vector Embeddings` `Semantic Search` `RAG Pipelines` |
| **Programming Languages** | `Python` `Java` `Scala` `SQL` `Bash` `PowerShell` |
| **Backend & Web Services**| `FastAPI` `REST APIs` `OpenAPI / Swagger` `Streamlit` `Spring Boot` `MySQL` |
| **Cloud & Data Pipelines** | `Google Cloud Platform (GCP)` `BigQuery` `Looker Studio` `Google Apps Script` `Pandas` |
| **DevOps & Infrastructure**| `Linux (Debian/Ubuntu)` `Git & GitHub` `CI/CD Fundamentals` `DOORS` |

<br/>

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logoColor=white" alt="Pinecone" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="GCP" />
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white" alt="BigQuery" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</div>

---

### 💼 Engineering Experience & Impact

#### 🔹 **Graduate Trainee** — [VALEO](https://www.valeo.com) *(Oct 2025 – Present)*
- ⚡ **Process Optimization**: Converted repetitive manual reporting workflows into Python automated pipelines, slashing execution time by **up to 50%**.
- 🔄 **End-to-End Automation**: Re-engineered a multi-hour weekly manual workflow into an automated data pipeline covering capture, filtering, cryptographic hashing, and cloud routing with **zero human intervention**.
- 🛡️ **Automated Validation**: Built an automated daily validation engine that proactively detects discrepancies and broadcasts real-time chat alerts with impacted context.
- 📊 **Monitoring Platform**: Architected an internal monitoring portal delivering live observability across **200+ entities**, complete with historical trend tracking and failure telemetry.
- 🤖 **AI Tooling**: Prototyped internal developer portal tools leveraging LLM orchestration and RAG concepts to boost engineering velocity.

#### 🔹 **R&D Intern** — [VALEO](https://www.valeo.com) *(Mar 2025 – Oct 2025)*
- 💻 Automated repetitive operating system workflows utilizing PowerShell and Linux shell scripting.
- 📈 Created interactive analytical dashboards using Looker Studio, BigQuery, and Google Apps Script to extract real-time project metrics.

---

### 📊 GitHub Activity & Metrics

<div align="center">
  <table border="0">
    <tr>
      <td>
        <img height="180em" src="https://github-readme-stats-fast.vercel.app/api?username=DineshRocky07&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Dinesh's GitHub Stats" />
      </td>
      <td>
        <img height="180em" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=DineshRocky07&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
      </td>
    </tr>
  </table>

  <br/>

  <img src="https://streak-stats.demolab.com?user=DineshRocky07&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</div>

---

### 🤝 Let's Connect & Collaborate!

I'm always eager to collaborate on cutting-edge **Generative AI applications**, **autonomous agent systems**, and **scalable backend/cloud pipelines**.

<div align="center">
  <a href="https://www.linkedin.com/in/dineshofficial07/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect_with_Dinesh-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  &nbsp;&nbsp;
  <a href="mailto:dineshofficialkd@gmail.com">
    <img src="https://img.shields.io/badge/Email-Send_a_Message-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/DineshRocky07">
    <img src="https://img.shields.io/badge/GitHub-Follow_@DineshRocky07-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</div>