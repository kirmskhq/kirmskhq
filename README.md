# Kirill Maskaev

AI Product Lead | LLM Agents · RAG · Evals · Product Discovery | Fintech · Enterprise AI

AI product manager. I build AI products hands-on, paired with AI agents, and I measure their quality before anyone relies on them: golden sets, regression checks, LLM-as-a-Judge calibrated against experts, humans in the loop for borderline cases. I take new products from hypothesis to a shipped pilot and make the scale-or-kill call on evidence. Background: fintech (CEO of a platform for tech and business ventures), telecom, media.

## Projects

**[claude-skill-evals](https://github.com/kirmskhq/claude-skill-evals)** · `Python` `LLM-as-a-Judge` `GitHub Actions` · Claude or any OpenAI-compatible model<br>
Regression tests for AI skills and system prompts. It runs a skill on saved example requests, checks each answer against your rules with code, adds an LLM judge for the rest, and keeps a history, so a bad edit shows up the day you make it. In the live run in the README, the judge scored both versions perfectly and the rule check caught the broken rule.

**[ai-agent-launch-platform](https://github.com/kirmskhq/ai-agent-launch-platform)** · `Python` `LangGraph` `FastAPI` `MCP`<br>
A platform for launching AI agents in a company under strict goals, limits and evals. Each agent starts from a process with a known cost, must pass an exam on real past cases before going live, and then runs under staff review with its savings measured. Two example agents (payment reconciliation, refunds) passed their exams with zero wrong answers.

**[agentic-research-pipeline](https://github.com/kirmskhq/agentic-research-pipeline)** · `Python` `LLM` `Docker`<br>
Turns a one-line business idea into a market research report grounded in live web search, with sources. An AI critic checks each section and sends weak ones back for new searches and a rewrite; a final check tells the human editor which reports need a close read. Generalized from a paid product that ran in production.

**[job-role-evaluator](https://github.com/kirmskhq/job-role-evaluator)** · `Next.js` `TypeScript` `LLM` `Vercel` · [Try it live](https://job-role-evaluator.vercel.app)<br>
Paste a job ad and get a one-screen read: what the role really is, must-have and nice-to-have requirements, likely gaps, a salary range and questions to ask the employer. Add your CV to see your own gaps. No sign-up needed.

**[ai-accelerator-idea-validation-demo](https://github.com/kirmskhq/ai-accelerator-idea-validation-demo)** · `Langflow` `Python` `DeepSeek` `YandexGPT`<br>
An AI interviewer that screens startup applications for a bank's accelerator before experts spend time on them. The model only asks the questions; code runs the interview and computes the pass/fail verdict. About $0.15 per application.

LinkedIn: [linkedin.com/in/kirill-maskaev](https://linkedin.com/in/kirill-maskaev)
