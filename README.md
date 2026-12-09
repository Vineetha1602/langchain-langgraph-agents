# langchain-langgraph-agents

My notes and code from learning to build AI agents with LangChain.

This project is based on the Udemy course **[LangChain &amp; LangGraph AI Engineer: Agents, Agentic RAG &amp; MCP](https://www.udemy.com/course/langchain)** by **Eden Marco**.

![A simple agent loop (ReAct-style)](images/agent_loop_react.png)

## What's inside

| File / folder | Description |
| ------------- | ----------- |
| [ch_1_langchain_basics.ipynb](ch_1_langchain_basics.ipynb) | LangChain agents from the basics: tools, tool calling, `create_agent`, and structured output |
| [ch_2_langchain_agent_loop.ipynb](ch_2_langchain_agent_loop.ipynb) | Notes on the agent loop, the ReAct pattern, function calling, and the four layers of abstraction |
| [ch_3_langchain_layer_1_tool_calling.ipynb](ch_3_langchain_layer_1_tool_calling.ipynb) | Layer 1: writing the agent loop by hand with LangChain primitives, traced in LangSmith |
| [ch_4_langchain_layer_2_raw_function_calling.ipynb](ch_4_langchain_layer_2_raw_function_calling.ipynb) | Layer 2: the same agent with no LangChain, using Ollama's native function calling |
| [ch_5_langchain_layer_3_raw_react_prompt.ipynb](ch_5_langchain_layer_3_raw_react_prompt.ipynb) | Layer 3: the same agent with no function calling, using a ReAct prompt, regex and a scratchpad |
| [images/](images/) | Diagrams used in the notebooks |
| [Agents_build/](Agents_build/) | Agent projects (in progress) |

### Chapter 1: `ch_1_langchain_basics.ipynb`

1. **Turn a Python function into a tool.** Use the `@tool` decorator to create `add` and `multiply` tools, then call them directly.
2. **Let the model choose a tool.** Build a calculator agent with `create_agent` and Gemini, then trace which tools the model requests and in what order.
3. **Chain two tools together.** Combine Tavily web search with `multiply`, so the search result becomes an input to the next tool call.
4. **Mini-project: research assistant.** Return a typed answer with source URLs using a Pydantic `response_format`, then generate a multiple-choice quiz with `ToolStrategy`.

### Chapter 2: `ch_2_langchain_agent_loop.ipynb`

1. **The agent loop.** An agent is an LLM in a loop: Think → Act → Observe, repeated until it can Answer.
2. **The ReAct pattern.** Where the loop comes from: *ReAct: Synergizing Reasoning and Acting in Language Models* (Yao et al., 2022).
3. **Function calling.** How a model returns a structured tool call, where it came from (OpenAI, 2023), and how it compares with ReAct prompting.
4. **Four layers of abstraction.**
   - Layer 0: `create_agent` runs the whole loop.
   - Layer 1: write the loop yourself with LangChain primitives.
   - Layer 2: no LangChain, just the provider's SDK and raw function calling.
   - Layer 3: no function calling, just a ReAct prompt, regex parsing and a scratchpad.

### Chapter 3: `ch_3_langchain_layer_1_tool_calling.ipynb`

A shopping assistant that looks up a product's price and applies a discount, with the agent loop written by hand (Layer 1).

0. **Chat message types.** `SystemMessage`, `HumanMessage`, `AIMessage` and `ToolMessage`, plus other ways to write messages (tuples, dictionaries, plain strings).
1. **Setup.** Install packages, load API keys, and check that the different message formats give the same messages.
2. **Define the tools.** `get_product_price` and `apply_discount` with `@tool`, and a look at the schema the model receives.
3. **Write the agent loop.** `init_chat_model`, `bind_tools`, `tool_calls` and `ToolMessage`, with a `MAX_ITERATIONS` safety limit and a Q&A on each part.
4. **Run the agent.** Trace each iteration, e.g. a laptop with a gold discount: 1299.99 → 1000.99.
5. **Trace with LangSmith.** `@traceable` records each run, with every model and tool call nested inside.

### Chapter 4: `ch_4_langchain_layer_2_raw_function_calling.ipynb`

The same shopping assistant with no LangChain at all (Layer 2). The model runs locally with Ollama and still uses native function calling.

0. **Running a model locally with Ollama.** The Ollama app and Python package, and downloading a model.
1. **Setup.** Install packages, load settings, and check that Ollama is running and the model is downloaded.
2. **Define the tools.** Plain functions with JSON schemas written by hand (what `@tool` generated in Chapter 3), and Ollama's shortcut that builds them from Google-style docstrings.
3. **Write the agent loop.** `ollama.chat`, plain-dict messages, `tool_call.function.name` and `arguments`, and `role: "tool"` results, with `@traceable` added by hand for LangSmith.
4. **Run the agent.** The same laptop question as Chapter 3, to compare the two layers.
5. **Summary.** Why provider-specific schemas and messages make switching models harder.

### Chapter 5: `ch_5_langchain_layer_3_raw_react_prompt.ipynb`

The same shopping assistant with no function calling (Layer 3). The model only writes text, and the code works out which tool it wants.

0. **How a ReAct agent works without function calling.** The ReAct prompt, regex parsing and the scratchpad, with an example of the full text after two tool calls.
1. **Setup.** Install packages and check Ollama, as in Chapter 4.
2. **Define the tools.** Describe the tools as text in the prompt using `inspect`, and convert the text arguments to the right types.
3. **Build the ReAct prompt.** The classic `hwchase17/react` prompt from the LangSmith Prompt Hub, plus the strict rules, and a test of the regex parsing without the model.
4. **Write the agent loop.** `ollama.chat` with no `tools`, a `"\nObservation"` stop sequence, and a scratchpad that grows each turn.
5. **Run the agent.** Read the model's `Thought:` before each tool call.
6. **Summary.** A comparison of all four layers.

## Tech stack

- [LangChain](https://python.langchain.com/) (`create_agent`, `@tool`, `init_chat_model`, `bind_tools`)
- Google Gemini via `langchain-google-genai`
- [Tavily](https://tavily.com/) web search via `langchain-tavily`
- [Ollama](https://ollama.com/) for running models locally (Chapters 4 and 5)
- [LangSmith](https://smith.langchain.com/) for tracing agent runs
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
   pip install langchain langchain-google-genai langchain-tavily langsmith python-dotenv ollama
   ```

3. For Chapters 4 and 5, install the [Ollama app](https://ollama.com/download), start it, and download the model:

   ```bash
   ollama pull qwen3:1.7b
   ```

4. Create a `.env` file in the project root:

   ```env
   GOOGLE_API_KEY=your-google-api-key
   TAVILY_API_KEY=your-tavily-api-key
   # Optional: defaults to gemini-3.5-flash-lite
   GEMINI_MODEL=gemini-3.5-flash-lite
   # Optional: Ollama model for Chapters 4 and 5, defaults to qwen3:1.7b
   OLLAMA_MODEL=qwen3:1.7b

   # Optional: LangSmith tracing (used in Chapters 3 to 5)
   LANGSMITH_TRACING=true
   LANGSMITH_API_KEY=your-langsmith-api-key
   LANGSMITH_PROJECT=agents-with-langchain
   # Only for EU-region LangSmith accounts
   LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com
   ```

   Do not commit `.env`. Add it to `.gitignore`.

5. Open a notebook, select your Python environment as the kernel, and run the cells in order.

### LangSmith tips

- If your LangSmith web address starts with `eu.smith.langchain.com`, you need the `LANGSMITH_ENDPOINT` line. Without it, traces go to the US servers, which reject an EU key with `403 Forbidden`, and nothing appears.
- After changing `.env`, **restart the kernel**. LangSmith reads its settings once, so running `load_dotenv()` again is not enough.
- Traces appear under **Tracing projects → agents-with-langchain**.

## Acknowledgements

All credit for the course material goes to Eden Marco and the course **LangChain & LangGraph AI Engineer: Agents, Agentic RAG & MCP** on Udemy. This repository contains my own practice code written while following the course.
