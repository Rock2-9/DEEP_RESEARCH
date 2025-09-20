# 🧠 Deep Research AI Agent

An **AI-powered agentic system** for **deep research report writing**.  
This project coordinates multiple specialized agents to plan, search, write, and deliver complete research reports in a fully automated workflow.

🚀 Live Demo: [Deep Research App on Hugging Face](https://huggingface.co/spaces/deepak3571/Deep_Research)

---

## 🔹 Agents in the System

- **Planner Agent** → Plans the structure and flow of the research report.  
- **Search Agent** → Uses a `WebSearch` tool to gather relevant content from multiple sources.  
- **Writer Agent** → Writes the complete report using structured inputs from the Planner and Search agents.  
- **Email Agent** → Sends the final report to a specified email address (via SendGrid).  
- **Research Manager** → Manages and orchestrates all the agents to collaborate seamlessly.  

---

## 🔹 Tech Stack

- [**OpenAI SDK**](https://github.com/openai/openai-python) → Core AI capabilities.  
- [**SendGrid**](https://sendgrid.com/) → For sending reports via email.  
- [**Hugging Face Spaces**](https://huggingface.co/spaces) → Deployment platform.  
- [**Gradio**](https://www.gradio.app/) → Interactive user interface.  
- [**uv**](https://github.com/astral-sh/uv) → Fast Python package/environment manager.  

---

## 🔹 Deployment & Usage

### 1. Clone the repository
```bash
git clone https://github.com/your-username/deep-research.git
cd deep-research
