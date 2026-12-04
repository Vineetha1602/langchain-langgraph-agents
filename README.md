# langchain-langgraph-agents

My notes and code from learning to build AI agents with LangChain.

This project is based on the Udemy course **[LangChain &amp; LangGraph AI Engineer: Agents, Agentic RAG &amp; MCP](https://www.udemy.com/course/langchain)** by **Eden Marco**.

## What's inside

| File / folder                                        | Description                                                                                  |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [langchain_basics_1.ipynb](langchain_basics_1.ipynb) | LangChain agents from the basics: tools, tool calling, the agent loop, and structured output |
| [Agents_build/](Agents_build/)                       | Agent projects (in progress)                                                                 |

### `langchain_basics_1.ipynb`

1. **Turn a Python function into a tool.** Use the `@tool` decorator to create `add` and `multiply` tools, then call them directly.
2. **Let the model choose a tool.** Build a calculator agent with `create_agent` and Gemini, then trace which tools the model requests and in what order.
3. **Chain two tools together.** Combine Tavily web search with `multiply`, so the search result becomes an input to the next tool call.
4. **Mini-project: research assistant.** Return a typed answer with source URLs using a Pydantic `response_format`, then generate a multiple-choice quiz with `ToolStrategy`.

## Tech stack

- [LangChain](https://python.langchain.com/) (`create_agent`, `@tool`)
- Google Gemini via `langchain-google-genai`
- [Tavily](https://tavily.com/) web search via `langchain-tavily`
- Pydantic for structured output
- `python-dotenv` for loading API keys

## Setup

1. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate        # Windows
   source .venv/bin/activate     # macOS / Linux
   ```

2. Install the dependencies:

   ```bash
   pip install langchain langchain-google-genai langchain-tavily python-dotenv
   ```

3. Create a `.env` file in the project root:

   ```env
   GOOGLE_API_KEY=your-google-api-key
   TAVILY_API_KEY=your-tavily-api-key
   # Optional: defaults to gemini-3.5-flash-lite
   GEMINI_MODEL=gemini-3.5-flash-lite
   ```

   Do not commit `.env`. Add it to `.gitignore`.

4. Open the notebook, select the `.venv` interpreter as the kernel, and run the cells in order.

## Acknowledgements

All credit for the course material goes to Eden Marco and the course **LangChain & LangGraph AI Engineer: Agents, Agentic RAG & MCP** on Udemy. This repository contains my own practice code written while following the course.
