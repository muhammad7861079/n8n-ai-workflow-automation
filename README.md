# AI Workflow Automation with n8n & Airtable

## 📌 Project Overview
This repository contains a collection of enterprise-grade agentic workflows engineered using **n8n** and **Airtable** to automate complex business logic and LLM orchestration pipelines. 

The implementations demonstrate robust event-driven design using automated webhooks, data transformation logic, and deterministic system schemas.

---

## 🛠️ Included Workflows
1. **Meeting Summary Assistant (`meeting-summary-workflow.json`)**
   * Processes raw meeting minutes dynamically ingested from Airtable.
   * Orchestrates a Groq-hosted Llama-3.3-70b model with target schemas.
   * Extracts core decisions, milestones, and task assignments into structured outputs.
2. **Automated Content Generation Frameworks**
   * **`groq-article-generation-workflow.json`**: Implements a modular filtering system with high-throughput logic blocks.
   * **`gemini-article-generation-workflow.json`**: Built using native native Gemini integration parameters for stable, low-latency execution.

---

## 🔒 Security & Compliance
All blueprint JSON configurations have been sanitized according to production compliance best practices:
* Internal node metadata and localized API connection strings are stripped.
* Workspace IDs and base URLs have been parameterized (`YOUR_AIRTABLE_BASE_ID`).
* Secrets and authentication paths are handled exclusively via isolated user environments.

---

## 🚀 How to Import and Deploy
1. Clone this repository or download the target workflow `.json` file.
2. Open your local or cloud-hosted **n8n** dashboard.
3. Click on **Workflow** in the top navigation -> Select **Import from File...**
4. Upload the JSON file.
5. Bind your personal Airtable Personal Access Token (PAT) and Gemini/Groq API keys to the credential fields to begin execution.
