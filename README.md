# 💱 Currency Conversion Tool

An **LLM-powered currency conversion tool** built with **Python, LangChain, Groq, and ExchangeRate-API**.

The project demonstrates **LLM tool calling**, where the Llama 3.3 70B model dynamically uses custom tools to fetch exchange rates and calculate currency conversions.

### 🛠️ Tech Stack

* Python
* LangChain
* Groq (Llama 3.3 70B)
* ExchangeRate-API
* Requests

### ⚙️ Workflow

```text
User Query → LLM → Fetch Exchange Rate → Convert Amount → Final Response
```

### 🔑 Setup

Set your Groq API key as an environment variable:

```bash
export GROQ_API_KEY="your_api_key"
```

Then install the dependencies:

```bash
pip install langchain-core langchain-groq requests
```

### 📌 Key Concepts

* LangChain custom tools with `@tool`
* LLM tool calling with `bind_tools()`
* External API integration
* `InjectedToolArg`
* Multi-tool execution
* Automated currency conversion

> Built as a hands-on project to understand **LLM tool calling and agent-style workflows with LangChain**.
