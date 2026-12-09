# Juan Camilo Martínez

**AI Automation Engineer · Forward Deployed Engineer · BIM automation**
I work directly with each client, from the first call to a system running in production, and I stay with it when it breaks.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-camilo-mart%C3%ADnez-9131a7379/) [![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:juan.kzz.mail@gmail.com) ![Location](https://img.shields.io/badge/Pereira,_Colombia_(UTC--5)-555?style=flat) ![Open to remote](https://img.shields.io/badge/Open_to_remote_roles-2EA44F?style=flat)

---

### What I build

- **AI agents that act safely**: a Telegram agent on OpenClaw that reads a platform over MCP and acts only through signed, single-use tool calls; a five-profile Claude deployment where a router picks Haiku, Sonnet or Opus per message and every outbound action waits for a human click.
- **n8n automations and the backend behind them**: Python, FastAPI, PostgreSQL + pgvector and Docker, with tests that block any failing deploy.
- **BIM automation**: an AI agent driving Revit in batch through custom C# add-ins, PDF plans converted to scaled CAD, and reconstruction proposals generated from sourced parameters into Excel, Word, Revit and Blender.
- **LLM systems that hold up**: a three-tier provider cascade, probes that catch retired models, and evidence checks before any AI output is stored.

### Architecture write-ups

| Repository | What's inside |
|:--|:--|
| [ai-systems-case-studies](https://github.com/juan-camilo-martinez/ai-systems-case-studies) | Eight systems I designed, built and ran: diagrams, decisions, verified numbers and the incidents I fixed. |
| [bim-automation-workflows](https://github.com/juan-camilo-martinez/bim-automation-workflows) | BIM and construction workflows: Revit automation, PDF to CAD, IFC, field damage assessment, reconstruction proposals. |
| [evidence-kpi-engine](https://github.com/juan-camilo-martinez/evidence-kpi-engine) | Open demo: KPIs extracted from documents, where every value must be backed by a verbatim quote. |
| [n8n-automation-workflows](https://github.com/juan-camilo-martinez/n8n-automation-workflows) | Sanitized production n8n workflows: case pipeline with Trello and Zoho, batched LLM classifier, ESP32 quality control, Bitrix24 booking. |

### Selected work

| Project | What it does | Verified result |
|:--|:--|:--|
| **Strategic management platform + Telegram agent** (La Falla D.F.) | Turns a CEO's plan documents into 7 strategic axes with goals, risks, cash flow and tasks. Gentil, the agent, reads it over MCP and acts through HMAC-signed tool calls. | Ran in production April to December 2026. 4,783 passing tests gate every deploy; cold search from 11.9 s to 69 ms with pgvector. |
| **Hermes: team agents** | Five personal assistants for a reconstruction committee, with per-message model routing and daily spend caps. | Built in two days (30 commits); no email, calendar or Drive action without confirmation. |
| **Self-filing Drive inbox** | n8n detects a file, a classifier files it (alone only at 0.90 confidence) and a model writes the wiki entry with citations. | 97% area accuracy on a 71-document test that cost about 0.02 USD. |
| **Project Lab (own tool)** | Claude Code sessions fill a project record over MCP; every AI write is a draft with a verified quote, approved by the owner. | 1,522 passing tests, 226 commits in 6 days. |
| **Case pipeline for a finance firm** (Profin) | Intake form to quote, legal documents, Zoho invoice and client email, with Trello as the state machine. | 4 workflows, 75 nodes. |

### Stack

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Claude](https://img.shields.io/badge/Claude_API_+_MCP-D97706?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_bots-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Revit](https://img.shields.io/badge/Revit_API_(C%23)-186BFF?style=flat-square&logo=autodesk&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)

### Background

Background in Mechatronic Engineering (Universidad Tecnológica de Pereira). Before my automation work I spent six months at Ultimate Technology on building management systems (Modbus, BACnet, P&ID diagrams), where Python scripts cut manual data processing by about 60%.

English C1 · Spanish native · German B1
