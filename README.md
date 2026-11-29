# 🤖 Smart LLM Agents

An extension of [mpaepper/llm_agents](https://github.com/mpaepper/llm_agents) by Marc Päpper (MIT License), a small framework for building agents that are controlled by LLMs and use tools. The original ReAct-style agent loop, the `ChatLLM` wrapper and the Python REPL, Hacker News and search tools come from that project. This repository adds an asynchronous agent with memory and goal tracking, and a more capable tool layer (see [What I added](#-what-i-added)).

## 🔧 What I added

On top of the upstream code, I added and changed:
- `llm_agents/advanced_agent.py`: an async `AdvancedAgent` with short-term and long-term memory, goal and sub-goal tracking, and a confidence estimate for each step
- `llm_agents/tools/advanced_tool.py`: a tool base class with metadata, parameter validation, timeouts, execution logging and pre/post-processing hooks
- `llm_agents/tools/enhanced_tool_manager.py`: tool chains and per-tool usage statistics
- Changes to the agent loop, LLM wrapper and several tools (`agent.py`, `llm.py`, Python REPL, Hacker News, search)

## 🎯 What Can It Do?

Imagine having a smart assistant that can:
- Remember past conversations and learn from them
- Break down big tasks into smaller, manageable steps
- Make decisions based on how confident it is
- Run multiple tasks at the same time
- Learn and improve as it goes

## 🛠️ The Tools It Uses

I've built in several useful tools that the AI can use:
- A Python code executor (so it can write and run code)
- Web search capabilities (to find information online)
- Hacker News search (to stay updated with tech news)
- General web search tools
- Alternative search engines

## 🚀 Getting Started

Want to try it out? Here's how to get it running:

```bash
# First, get the code
git clone https://github.com/owaisasghar/smart-llm-agents.git
cd smart-llm-agents

# Set up your Python environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install what you need
pip install -r requirements.txt
```

## 📋 What You'll Need

- Python 3.8 or newer
- An OpenAI API key (for the AI brain)
- (Optional) A SerpAPI key if you want web search features

## 💡 Quick Example

Here's a simple example of how to use it:

```python
from llm_agents import AdvancedAgent, ChatLLM
from llm_agents.tools import PythonREPLTool, SerpAPITool

# Create your AI agent
agent = AdvancedAgent(
    llm=ChatLLM(),
    tools=[PythonREPLTool(), SerpAPITool()]
)

# Give it a task
result = await agent.run("Your task here")
```

## 🧠 Cool Features

### Memory That Makes Sense
The AI can remember past conversations and find relevant information when needed:
```python
relevant_memories = agent.memory.get_relevant_memory("your query", top_k=5)
```

### Smart Goal Management
It can break down big tasks and track progress:
```python
agent.set_goal("complex task")
print(f"Progress: {agent.current_goal.progress}")
```

### Tool Combinations
You can create custom workflows by combining different tools:
```python
tool_manager.define_tool_chain(
    "search_and_analyze",
    ["SerpAPITool", "PythonREPLTool"]
)
```

## 📊 Keeping Track

You can monitor how well the AI is doing:
```python
stats = agent.tool_stats
print(f"Success rate: {stats['PythonREPLTool']['success'] / stats['PythonREPLTool']['total']}")
```

## 🤝 Want to Help?

I'd love your help in making this project even better! Here's how you can contribute:

1. Fork the project
2. Create your feature branch
3. Make your changes
4. Submit a pull request

## 📝 License

This project is open source under the MIT License. The upstream code is copyright Marc Päpper; my additions are copyright Awais Asghar. Both notices are kept in [LICENSE](LICENSE).

## 👋 About Me

Hi! I'm Awais Asghar. I adapted and extended the upstream project above to learn how tool-using agents work and to experiment with memory, goal tracking and tool management.

You can find me on:
- GitHub: [@owaisasghar](https://github.com/owaisasghar)
- Email: awaisasghar900@gmail.com
- LinkedIn: [Awais Asghar](https://www.linkedin.com/in/awais-asghar-9b9b27175/)

## 🙏 Special Thanks

This project wouldn't be possible without:
- [mpaepper/llm_agents](https://github.com/mpaepper/llm_agents) by Marc Päpper, the project this one is built on
- The inspiration from [LangChain](https://github.com/hwchase17/langchain)
- [Sentence Transformers](https://github.com/UKPLab/sentence-transformers) for making semantic search possible
- [Pydantic](https://github.com/pydantic/pydantic) for keeping everything organized

Feel free to reach out if you have any questions or ideas! 😊
