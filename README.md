<!-- Header banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Vighnesh%20Pai&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Software%20Development%20Engineer%20%20%7C%20%20Bengaluru&descAlignY=58&descSize=18&animation=fadeIn" alt="Vighnesh Pai banner" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=36BCF7&center=true&vCenter=true&width=680&lines=Coffee.+Code.+Evals.+Repeat.+%E2%98%95;Building+production+LLM+systems;RAG+%C2%B7+AI+Agents+%C2%B7+MCP+%C2%B7+Evals+%C2%B7+vLLM;Turning+caffeine+into+tokens+and+tokens+into+systems" alt="Typing animation" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vighneshpai/"><img src="https://img.shields.io/badge/LinkedIn-vighneshpai-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:vighneshkartik26@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Vighnesh Pai" /></a>
</p>

---

### 👋 Hey, I'm Vighnesh

I'm a **Software Development Engineer at Bosch Global Software Technologies** in Bengaluru, building **production-grade LLM systems**. I like systems that are **measured, evaluated, and secured**, not just demos.

```python
class VighneshPai:
    role       = "Software Development Engineer @ Bosch Global Software Technologies"
    location   = "Bengaluru, India"
    focus      = ["RAG", "AI Agents & MCP", "LLM Evals", "AI System Design", "LLM Security", "Model Serving"]
    principles = ["Measure everything", "Evals before vibes", "Simple > clever"]
    fuel       = "☕ filter coffee"

    def say_hi(self) -> str:
        return "Thanks for stopping by. Let's build AI that actually works in production."
```

---

### 🔨 What I'm building

```mermaid
flowchart LR
    U([User]) --> API[FastAPI<br/>SSE streaming]
    API --> GW[LLM Gateway<br/>routing · semantic cache · fallback]
    API --> AG[Agent<br/>LangGraph · MCP · human approval]
    AG --> RAG[Hybrid RAG<br/>BM25 + pgvector + reranker]
    AG --> GW
    GW --> M1[(API models)]
    GW --> M2[(Self-hosted vLLM)]
    EV{{Evals in CI · Tracing · Red-team}} -.-> AG
    EV -.-> RAG
```

| Project | What it does | Status |
|---|---|:---:|
| `llm-cli-chat` | Streaming LLM chatbot with a live token and cost counter across multiple providers | 🟡 building |
| `docs-rag-citations` | Chat with your PDFs: hybrid search, reranking, cited answers, evals in CI | 🔜 |
| `calendar-agent-mcp` | AI agent on my own MCP server that books meetings, with human approval | 🔜 |
| `mini-llm-gateway` | OpenAI-compatible gateway: rate limits, model routing, semantic cache, fallback | 🔜 |

---

### 🛠️ Toolbox

<table>
  <tr>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=py" width="48" height="48" alt="Python" /><br /><sub>Python</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=c" width="48" height="48" alt="C" /><br /><sub>C</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=cpp" width="48" height="48" alt="C++" /><br /><sub>C++</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=fastapi" width="48" height="48" alt="FastAPI" /><br /><sub>FastAPI</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=postgres" width="48" height="48" alt="PostgreSQL" /><br /><sub>PostgreSQL</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=redis" width="48" height="48" alt="Redis" /><br /><sub>Redis</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=docker" width="48" height="48" alt="Docker" /><br /><sub>Docker</sub></td>
  </tr>
  <tr>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=kubernetes" width="48" height="48" alt="Kubernetes" /><br /><sub>Kubernetes</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=githubactions" width="48" height="48" alt="GitHub Actions" /><br /><sub>GitHub Actions</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=linux" width="48" height="48" alt="Linux" /><br /><sub>Linux</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=git" width="48" height="48" alt="Git" /><br /><sub>Git</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=azure" width="48" height="48" alt="Azure" /><br /><sub>Azure</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=pytorch" width="48" height="48" alt="PyTorch" /><br /><sub>PyTorch</sub></td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=vscode" width="48" height="48" alt="VS Code" /><br /><sub>VS Code</sub></td>
  </tr>
</table>

**AI / LLM engineering**

<p>
  <img src="https://img.shields.io/badge/LangGraph-agents-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/MCP-tools_protocol-6E56CF?style=flat-square" alt="MCP" />
  <img src="https://img.shields.io/badge/vLLM-serving-30A2FF?style=flat-square" alt="vLLM" />
  <img src="https://img.shields.io/badge/Ollama-local_models-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Hugging_Face-models-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/pgvector-vector_search-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
  <img src="https://img.shields.io/badge/Ragas_%C2%B7_promptfoo-evals-F05032?style=flat-square" alt="Ragas and promptfoo" />
  <img src="https://img.shields.io/badge/Langfuse-tracing-0A0A0A?style=flat-square" alt="Langfuse" />
</p>

---

### 🎓 Certifications

| | Certification | Issuer | Issued | Credential |
|:---:|---|---|---|---|
| <img src="assets/ibm.svg" width="22" height="22" alt="IBM logo" /> | Artificial Intelligence Fundamentals | IBM | Jan 2027 | [Verify](https://www.credly.com/badges/e70fcea8-5465-48cf-a1a8-1e1b964754c1) |
| <img src="https://www.google.com/s2/favicons?domain=google.com&sz=64" width="22" height="22" alt="Google logo" /> | Generative AI | Google | Dec 2026 | [Verify](https://www.skills.google/public_profiles/5a6e2e7c-eafc-420f-950d-a452d1c70a05/badges/30715971) |
| <img src="https://www.google.com/s2/favicons?domain=openai.com&sz=64" width="22" height="22" alt="OpenAI logo" /> | AI Foundations | OpenAI | Dec 2026 | [Verify](https://oaiacademy.credential.net/3fc7f0c9-66c7-44eb-9972-326184c2865b) |
| <img src="https://www.google.com/s2/favicons?domain=anthropic.com&sz=64" width="22" height="22" alt="Anthropic logo" /> | AI Fluency: Framework and Foundations | Anthropic | Dec 2026 | [Verify](https://academy.claude.com/verify/13034290b1e60745d98ea5b689fa1ea8) |
| <img src="https://www.google.com/s2/favicons?domain=bosch.com&sz=64" width="22" height="22" alt="Bosch logo" /> | Certified in DevOps | Bosch Global Software Technologies | Sep 2023 | Internal certification |
| <img src="https://icon.horse/icon/nptel.ac.in" width="22" height="22" alt="NPTEL logo" /> | Natural Language Processing | NPTEL | Nov 2022 | [View](https://drive.google.com/file/d/1KciWnlRJWxdj3H6uaPYZpE622P8-iHPx/view) |
| <img src="https://www.google.com/s2/favicons?domain=aws.amazon.com&sz=64" width="22" height="22" alt="AWS logo" /> | AWS Academy Graduate: AWS Academy Cloud Foundations | Amazon Web Services (AWS) | Jun 2022 | [Verify](https://www.credly.com/badges/6ec25825-e473-4c19-bc39-6edeeecbbd24) |

---

### ⚡ Fun facts

- 🧊 Some of my code is preserved in the **GitHub Arctic Code Vault**, 250 m deep in the permafrost of Svalbard. Future archaeologists, I'm sorry about the variable names.
- 🧪 My favourite engineering question: *"How do you know it works?"*
- ☕ Coffee-to-commit ratio: classified.

---

### 🐍 Contribution activity

<!-- Generated daily by .github/workflows/snake.yml. It appears after the first workflow run on GitHub. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/whoopsy-pai/whoopsy-pai/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/whoopsy-pai/whoopsy-pai/output/github-snake.svg" />
  <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/whoopsy-pai/whoopsy-pai/output/github-snake.svg" />
</picture>

<details>
<summary>📦 Earlier work</summary>

- [Code-Along-Editor](https://github.com/whoopsy-pai/Code-Along-Editor): a secure editor with a shared space for simultaneous use
- [Airline-reservation-and-Management](https://github.com/whoopsy-pai/Airline-reservation-and-Management): C++ reservation system
- [Banking-Database-SQL](https://github.com/whoopsy-pai/Banking-Database-SQL): relational banking schema and queries

</details>

---

### 📫 Contact

For engineering and collaboration conversations: [LinkedIn](https://www.linkedin.com/in/vighneshpai/) · [Email](mailto:vighneshkartik26@gmail.com) · [GitHub](https://github.com/whoopsy-pai)

<!-- Footer -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" alt="footer wave" />
