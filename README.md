# Agent – LangChain Tool-Calling Assistant

A small **AI agent** built with LangChain. It chats in the terminal, remembers the conversation, and decides by itself when to use a **tool** to answer a question.

## How it works

1. The question is added to the conversation history (`HumanMessage`).
2. `create_agent` sends the history to the LLM (`openai/gpt-oss-20b` on Groq, via `ChatGroq`).
3. The LLM decides: answer directly, or call a tool first.
4. If it calls a tool, the agent runs it, sends the result back to the LLM, and repeats until there is a final answer.
5. The final answer (`AIMessage`) is printed and saved in the history, so the agent remembers earlier questions.

## Tools

| Tool | What it does |
|------|--------------|
| `get_weather(city)` | Returns the weather of a city. It is a demo tool and always returns `sunny, 22C`. |
| `TavilySearch` | Searches the web with Tavily and returns the top result. |

The agent knows what each tool does from its docstring, so a clear docstring helps it choose the right tool.

## Setup

You need Python 3.14 and pipenv.

```bash
py -m pipenv install
cp .env.example .env   # then put your keys in .env
```

`.env`:
```
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

- Groq key: https://console.groq.com/keys
- Tavily key: https://app.tavily.com

## Run

```bash
py -m pipenv run python agent.py
```

Type a question, or `q` to quit. Examples:

- `what is the weather in Prishtina?` uses `get_weather`
- `who won the last champions league?` uses `TavilySearch`
- `what is 2 + 2?` is answered directly, without tools
