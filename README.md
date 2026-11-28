# Single-Agent Calculator (Learning Project)

A hands-on learning project exploring how a **single AI agent** can solve math expressions using **tool calling** and **conversational memory**, built with LangChain, LangGraph, and Groq.

Instead of letting the LLM do arithmetic in its head (where models often make mistakes), the agent is restricted to calling Python arithmetic tools step by step while respecting operator precedence.

---

## What's Inside

- [`Calculator.ipynb`](Calculator.ipynb) — Notebook containing the full implementation and an interactive chat loop.
- [`requirements.txt`](requirements.txt) — Python dependencies.
- [`.env.example`](.env.example) — Example environment variables (no real secrets).
- [`LICENSE`](LICENSE) — MIT License.

---

## How It Works

1. **LLM Setup (`ChatGroq`)**
   Uses `openai/gpt-oss-120b` via `langchain-groq` with `temperature=0` for deterministic tool selection.

2. **Arithmetic Tools (`@tool`)**
   Four basic operations exposed to the agent:
   - `add(a, b)`
   - `subtract(a, b)`
   - `multiply(a, b)`
   - `divide(a, b)` (guards against division by zero)

3. **Single ReAct Agent + Memory**
   Built with LangGraph's `create_react_agent` and `MemorySaver` (`thread_id="math_agents"`).
   - The system prompt instructs the agent to never calculate manually, handle parentheses and precedence properly, and chain tool outputs into the next step.
   - Because of `MemorySaver`, the agent remembers context across turns—for example, defining a value like `sahal = 10000` in one message and referencing `sahal * 10000 / .9999` in the next.

4. **Interactive Loop**
   A simple `while True` input loop in the notebook lets you chat with the agent until you type `exit` or `quit`.

---

## Setup

### 1) Install dependencies

```bash
pip install -r requirements.txt
```

### 2) Set your Groq API key

Create a `.env` file (optional) based on `.env.example`, or export the variable in your shell:

```bash
export GROQ_API_KEY="your_api_key_here"
```

You can get an API key from [Groq Console](https://console.groq.com/).

---

## Running

### Google Colab

1. Open `Calculator.ipynb` in Google Colab.
2. Add your Groq API key to Colab Secrets under the name `Groq` (the notebook currently reads it via `google.colab.userdata`).
3. Run the cells in order.

### Run locally (outside Colab)

The notebook is written for Colab (`google.colab.userdata`). To run locally, replace that cell logic with:

```python
import os
from langchain_groq import ChatGroq

api_key = os.environ.get("GROQ_API_KEY")
llm = ChatGroq(model="openai/gpt-oss-120b", api_key=api_key, temperature=0)
```

Then run the notebook in Jupyter, VS Code, or convert/adapt the cells into a Python script.

---

## What I Learned

- **Tool grounding:** Giving an LLM explicit tools and a strict prompt prevents mental-math hallucinations on multi-step expressions.
- **Single-agent loop (ReAct):** One agent is enough to plan, call tools sequentially, observe results, and combine them into a final answer.
- **Short-term memory:** Adding a LangGraph checkpointer (`MemorySaver`) makes multi-turn interactions and variable reuse work naturally.

---

## License

This project is licensed under the MIT License — see [`LICENSE`](LICENSE).
