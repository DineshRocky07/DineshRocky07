<a href="https://dineshrocky07.github.io/"><img width="100%" src="art/studio.svg" alt="Dinesh T. Applied AI engineering and product development in Chennai, India."></a>

<p align="center"><a href="https://dineshrocky07.github.io/"><strong>Portfolio ↗</strong></a>　 · 　<a href="https://dineshrocky07.github.io/#work">Live applications</a>　 · 　<a href="https://dineshrocky07.github.io/#services">Work with me</a>　 · 　<a href="https://www.linkedin.com/in/dineshofficial07/">LinkedIn</a></p>

I’m **Dinesh**, also known as **Rocky**. I build tools for people who spend too much time searching documents and rebuilding reports. I want a user to be able to check the source of an answer, inspect the SQL behind a number or reproduce a chart.

## Shipped applications

<a href="https://auto-analysis-log.streamlit.app/"><img width="49%" src="art/oneclick.svg" alt="Launch OneClick AI Dashboard. Illustration with sample weekly orders."></a> <a href="https://ragchatbot-5a3epxszo4g5bqut8d87cn.streamlit.app/"><img width="49%" src="art/law.svg" alt="Launch Law Bot V1. Example BNS document search."></a>

| Product | What you can try | Implementation |
| --- | --- | --- |
| **[OneClick AI Dashboard ↗](https://auto-analysis-log.streamlit.app/)** | Upload a sample CSV, choose suggested charts and explore the results. | [Python · Plotly · Streamlit](https://github.com/DineshRocky07/Auto-Analysis-Log) |
| **[Law Bot V1 ↗](https://ragchatbot-5a3epxszo4g5bqut8d87cn.streamlit.app/)** | Search the BNS 2023 text and check the passages behind an answer. | [Gemini · Pinecone · LangChain](https://github.com/DineshRocky07/Rag_CHATBOT) |

[Try the local CSV explorer](https://dineshrocky07.github.io/#oneclick) · [View the Law Bot walkthrough](https://dineshrocky07.github.io/#law) · [Open Focus OS](https://dineshrocky07.github.io/focus-os/)

## Building now

**[VOID AI Assistant](https://github.com/DineshRocky07/void-ai-assistant)** — One chat for different tools. Local chat runs on Ollama. The next milestone is to route reporting questions to BigQuery and legal searches to Law Bot, with a test that checks which tool received each request.

**[TokenGuard AI](https://github.com/DineshRocky07/DineshRocky07/blob/main/AI_PROJECTS_AND_ROLES.md)** — A proposed pull request check for repeated model calls. The first test will compare two versions of a summarizer and check that reducing calls preserves every required result.

## Engineering notes

<details>
<summary><strong>Data and automation · BigQuery, SmartPDF and browser tools</strong></summary>

- [BigQuery AI Assistant](https://github.com/DineshRocky07/bigquery-mcp-chatbot) runs locally. Ask a question and inspect the SQL, results and scan usage.
- [SmartPDF-MCP](https://github.com/DineshRocky07/SmartPDF-MCP) explores extracting PDF data and validating JSON with Pydantic.
- [Multi-tool AI Assistant](https://github.com/DineshRocky07/ai-engineering-labs/tree/main/02-multi-tool) passes weather data to a calculator. [Browse the labs](https://github.com/DineshRocky07/ai-engineering-labs).
- [Cursor Agent Lab](https://github.com/DineshRocky07/cursor-agent-lab/blob/main/LEARNING.md) uses a practice form to test browser automation.
- [Affiliate automation test report](https://github.com/DineshRocky07/affiliate-automation-public/blob/main/VERIFICATION.md) documents 55 offline checks and their limits.

</details>

<details>
<summary><strong>Model experiments · RockyLM and VoidLaw V2</strong></summary>

[RockyLM](https://github.com/DineshRocky07/rockylm) is a small character-level Transformer I trained from scratch. It learned to answer “what is an epoch” but failed on “explain epoch”. [Compare the responses](https://github.com/DineshRocky07/rockylm/tree/main/v5).

[VoidLaw V2](https://github.com/DineshRocky07/VoidLaw-V2) is a design project. I’m exploring how a retrieval system should respond when its sources don’t support an answer.

</details>

<details>
<summary><strong>30-minute revision · Three hands-on guides</strong></summary>

1. [LangChain — tool calls and retrieval](https://github.com/DineshRocky07/LangChain--Agentic-AI/blob/Rag/RECALL.md)
2. [LangGraph — state, routing and agent loops](https://github.com/DineshRocky07/langgraph-learning/blob/main/RECALL.md)
3. [RockyLM — from a neuron to a conversation](https://github.com/DineshRocky07/rockylm/blob/main/RECALL.md)

</details>

<details>
<summary><strong>AI engineering roadmap · Labs 02–11</strong></summary>

| Project | Skill to practice | How I’ll test it |
| --- | --- | --- |
| [Multi-tool AI Assistant](https://github.com/DineshRocky07/ai-engineering-labs/tree/main/02-multi-tool) · Completed | LangChain and tool calling | Check whether each request reaches the right tool. |
| Stateful AI Assistant | LangGraph and memory | Resume a conversation after a restart. |
| Self-correcting Research Agent | ReAct and reflection | Catch a claim its source fails to support. |
| Document Intelligence Bot | RAG, embeddings and vector search | Trace an answer to the correct PDF page. |
| Advanced Knowledge Assistant | Agentic RAG, hybrid search and reranking | Compare retrieval methods on the same questions. |
| AI Research Team | Multi-agent workflows | Follow a claim from researcher to reviewer. |
| Autonomous Task Agent | Planning and subagents | Pause before an action that requires approval. |
| AI Quality Monitoring System | Evaluation, observability and guardrails | Detect a drop in answer quality after a change. |
| AI Application Deployment | Docker, CI/CD and Kubernetes | Deploy a service and rehearse a rollback. |
| Production capstone | System design and agent architecture | Publish a demo with failure cases and measured results. |

</details>

<details>
<summary><strong>How I work and what I use</strong></summary>

I choose the problem, trace the data flow and test failure cases. AI helps write much of the implementation on larger builds. I use smaller exercises to practise coding and debugging independently. My goal for 2027 is to design, debug and ship AI applications independently.

**Tools I use** · Python, SQL, FastAPI, LangChain, LangGraph, Gemini, Pinecone, BigQuery and Docker

</details>

<details>
<summary>Browse the repository directory</summary>

| Source files | About |
| --- | --- |
| [Portfolio](https://github.com/DineshRocky07/dineshrocky07.github.io) | Live applications and browser demos. |
| [AI engineering labs](https://github.com/DineshRocky07/ai-engineering-labs) | Multi-tool projects. |
| [rockylm](https://github.com/DineshRocky07/rockylm) | Tiny Transformer and local model comparisons. |
| [VoidLaw-V2](https://github.com/DineshRocky07/VoidLaw-V2) | Legal research assistant design and retrieval exercises. |
| [cursor-agent-lab](https://github.com/DineshRocky07/cursor-agent-lab) | Browser automation and a local job application tracker. |
| [first-web-memoriesfirst-web-memories](https://github.com/DineshRocky07/first-web-memoriesfirst-web-memories) | My first hand-coded HTML and CSS website. |
| [affiliate-automation-public](https://github.com/DineshRocky07/affiliate-automation-public) | Affiliate eligibility checks, Telegram previews and offline tests. |
| [reflexion-agent](https://github.com/DineshRocky07/reflexion-agent) | Agent reflection exercises in LangGraph. |
| [focus-os](https://github.com/DineshRocky07/focus-os) | Personal productivity tracker. |
| [litellm-learning](https://github.com/DineshRocky07/litellm-learning) | Model provider experiments.  |
| [DineshRocky07](https://github.com/DineshRocky07/DineshRocky07) | Source files |
| [photograph_prd](https://github.com/DineshRocky07/photograph_prd) | TypeScript |
| [langgraph-learning](https://github.com/DineshRocky07/langgraph-learning) | Simple guides, tutorials, and code examples for learning LangGraph |
| [Rag_CHATBOT](https://github.com/DineshRocky07/Rag_CHATBOT) | Python |
| [Auto-Analysis-Log](https://github.com/DineshRocky07/Auto-Analysis-Log) |  OneClick AI Dashboard for CSV analysis. |
| [apps-script-devops-lab](https://github.com/DineshRocky07/apps-script-devops-lab) | CI/CD practice for Google Apps Script. |
| [new-](https://github.com/DineshRocky07/new-) | Scratch repository |
| [ai-playground](https://github.com/DineshRocky07/ai-playground) | Short coding exercises. |
| [Crypto-Market-Tracker-agent](https://github.com/DineshRocky07/Crypto-Market-Tracker-agent) | Market tracking experiment with LangChain. |
| [SmartPDF-MCP](https://github.com/DineshRocky07/SmartPDF-MCP) | MDX |
| [LangChain--Agentic-AI](https://github.com/DineshRocky07/LangChain--Agentic-AI) | LangChain and retrieval course exercises. |
| [ML_Learning](https://github.com/DineshRocky07/ML_Learning) | Machine learning practice. |
| [Langchain_Learn](https://github.com/DineshRocky07/Langchain_Learn) | LangChain exercises from DeepLearning.AI. |
| [docs](https://github.com/DineshRocky07/docs) | MDX |
| [MCP-pizza-Website](https://github.com/DineshRocky07/MCP-pizza-Website) | Python |
| [BalaPhoto](https://github.com/DineshRocky07/BalaPhoto) | HTML |
| [Git-GitHub-Learning](https://github.com/DineshRocky07/Git-GitHub-Learning) | Source files |
| [my-ai-servant-contract](https://github.com/DineshRocky07/my-ai-servant-contract) | Personal assistant API design using OpenAPI 3.0.  |
| [Titanic_EDA_Analysis](https://github.com/DineshRocky07/Titanic_EDA_Analysis) | Jupyter Notebook |

</details>

**Open to freelance projects** · [Discuss a workflow](https://dineshrocky07.github.io/#contact) · [Browse all repositories](https://github.com/DineshRocky07?tab=repositories)
