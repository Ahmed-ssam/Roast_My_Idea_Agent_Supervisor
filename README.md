<div align="center">

<img src="assets/banner.svg" alt="Roast My Idea. Four AI specialists critique a startup idea and a supervisor gives the verdict." width="100%">

<br>

![Platform](https://img.shields.io/badge/Platform-Google%20Colab-FF7A1A?style=flat-square&labelColor=22120D)
![Framework](https://img.shields.io/badge/Framework-LangGraph%20Supervisor-FFC93C?style=flat-square&labelColor=22120D)
![Model](https://img.shields.io/badge/Model-llama3.2-FF7A1A?style=flat-square&labelColor=22120D)
![Specialists](https://img.shields.io/badge/Specialists-4-FF3D2E?style=flat-square&labelColor=22120D)
![API key](https://img.shields.io/badge/API%20key-None-FFC93C?style=flat-square&labelColor=22120D)

<a href="https://colab.research.google.com/github/Ahmed-ssam/Roast_My_Idea/blob/main/Roast_My_Idea_Agent_Supervisor_FIXED.ipynb"><img src="assets/btn-colab.svg" alt="Open in Colab" height="56"></a>
<a href="Roast_My_Idea_Agent_Supervisor_FIXED.ipynb"><img src="assets/btn-notebook.svg" alt="View notebook" height="56"></a>

</div>

<br>

**Roast My Idea** puts your startup or project idea in front of a panel of AI specialists. A supervisor agent sends the idea to a market analyst, a critic, a feasibility expert and a customer advocate. Each one reviews it from their own angle. The supervisor then combines the four reports into one honest verdict, with a score out of 10, the biggest risks and three improvements in priority order.

It runs `llama3.2` locally through Ollama inside Google Colab, so you don't need an API key.

<div align="center">
<img src="assets/features.svg" alt="Candid roast, four specialists, supervisor pattern, scored verdict, no invented facts, no API key" width="100%">
</div>

## How a roast works

```mermaid
flowchart LR
    I["Your idea"] --> S{"Supervisor"}
    S -- "1" --> M["Market analyst"]
    S -- "2" --> C["Idea critic"]
    S -- "3" --> F["Feasibility expert"]
    S -- "4" --> U["Customer expert"]
    M --> S
    C --> S
    F --> S
    U --> S
    S --> V["Verdict<br/>score · risks · 3 fixes"]
```

## The supervisor and its team

This project uses the **Supervisor architecture**. One agent stays in charge the whole time. It decides who to consult, passes the idea to one specialist at a time, collects each report and writes the final answer. The specialists never talk to each other directly.

<div align="center">
<img src="assets/architecture.svg" alt="Supervisor architecture diagram with animated routing to four specialists" width="100%">
</div>

| Agent | Looks at | Rule it follows |
|---|---|---|
| 🧭 **Supervisor** | Routing and the final synthesis | Consults all four specialists, then gives a verdict, a 1–10 score, the biggest risks and 3 prioritized improvements |
| 📈 **Market analyst** | Target market, likely users, alternatives, differentiation | Labels assumptions and never invents market statistics |
| 🔥 **Idea critic** | Weak spots, unrealistic assumptions, failure modes | Candid but constructive, no generic criticism |
| 🛠️ **Feasibility expert** | MVP scope, technical risks, dependencies, build approach | Assumes a small team unless told otherwise |
| 🙋 **Customer expert** | Core pain point, who cares most, objections, expectations | Never pretends to have interviewed real customers |

## What the verdict looks like

| Part | Contents |
|---|---|
| Specialist views | Market, criticism, feasibility and customer findings in short bullets |
| Verdict | A candid one-paragraph judgment |
| Score | A number from 1 to 10 |
| Biggest risks | The issues most likely to sink the idea |
| Improvements | Three changes, in priority order |

## Quick start

| Step | What to do |
|---|---|
| 1. Open | Click **Open in Colab** above. A GPU is optional |
| 2. Install | Run the install cell for LangChain, LangGraph and `langgraph-supervisor` |
| 3. Load the model | Run the Ollama cell. It installs Ollama, starts the server and pulls `llama3.2` |
| 4. Build the team | Run the model, specialist and supervisor cells in order |
| 5. Roast | Edit `idea` and run the **Try it out** cell |

## Usage

```python
idea = "An app that lets people upload long videos and automatically creates short clips for TikTok and Instagram."

result = app.invoke({"messages": [{"role": "user", "content": f"Roast this idea thoroughly but constructively:\n\n{idea}"}]})
print(result["messages"][-1].content)
```

Or use the reusable helper:

```python
print(roast_idea("A marketplace for renting tools from neighbors."))
```

The last cell prints the full message trace, so you can watch the supervisor hand work to each specialist and get their reports back.

### Ideas to roast

| Idea | What the panel tends to argue about |
|---|---|
| Long videos → auto-generated short clips | A crowded market and how to stand out |
| Renting tools from neighbors | Trust, insurance and getting enough users on both sides |
| An AI tutor for one school subject | Accuracy, parents' trust and who pays |
| A subscription box for houseplants | Shipping costs and keeping subscribers |

## Tech stack

| Layer | Tool |
|---|---|
| Runtime | Google Colab |
| Local LLM | [Ollama](https://ollama.com) with `llama3.2` (temperature 0.3) |
| Specialist agents | `langchain.agents.create_agent` with focused system prompts and no tools |
| Multi-agent pattern | [`langgraph-supervisor`](https://github.com/langchain-ai/langgraph-supervisor-py) `create_supervisor` with inline agent names |
| LLM wrapper | `langchain-ollama` `ChatOllama` |

## Limitations

- The review comes from what the model already knows. It is **not live market research** or fact-checking.
- Results vary between runs. A larger model or tighter prompts give more consistent verdicts.
- Small local models sometimes skip a specialist. Check the message trace if a perspective is missing.
- Possible extensions: a web-search specialist, exporting the report, or a simple Streamlit UI.

## Project structure

```
.
├── Roast_My_Idea_Agent_Supervisor_FIXED.ipynb   # the notebook
├── README.md
└── assets/                                      # animated SVGs for this README
    ├── banner.svg
    ├── features.svg
    ├── architecture.svg
    ├── btn-colab.svg
    └── btn-notebook.svg
```

## Credits

Built by **Ahmed Elmasry** ([@Ahmed-ssam](https://github.com/Ahmed-ssam)) as an agent supervisor lab, using LangGraph Supervisor and Ollama.
