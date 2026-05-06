# Day-118-LangChain

###  Overview

**LangChain** is a framework used to build applications powered by **Large Language Models (LLMs)**.

It helps developers connect LLMs with:

* Data sources
* APIs
* Tools
* Memory

Making AI systems more **powerful, context-aware, and interactive**.

---

##  What is LangChain?

LangChain provides building blocks to create:

* Chatbots
* Question-answering systems
* AI agents
* Retrieval-based applications

---

##  Key Components

### 1️ LLMs

Core models that generate responses.

---

### 2️ Prompts

Structured inputs given to LLMs.

---

### 3️ Chains

Sequence of operations combining multiple steps.

Example:

```text id="lc1"
Input → Prompt → LLM → Output
```

---

### 4️ Memory

Stores conversation history for context.

---

### 5️ Agents

Autonomous systems that decide what actions to take.

---

### 6️ Tools

External integrations (APIs, databases, search)

---

##  Basic Example (Python)

```python id="lc2"
from langchain.llms import OpenAI

llm = OpenAI(api_key="your_api_key")

response = llm("Explain machine learning in simple terms")
print(response)
```

---

##  Use Cases

* Chatbots with memory
* Document Q&A systems
* AI assistants
* Automated workflows

---

##  Advantages

- Easy integration with LLMs
- Supports chaining and memory
- Flexible and modular

---

##  Limitations

* Requires API access
* Can be complex for beginners

---

##  Key Takeaways

- Framework for building LLM apps
- Combines prompts, memory, and tools
- Enables advanced AI applications

---

