# Pydantic AI Agent Learning Project

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![Pydantic AI](https://img.shields.io/badge/Pydantic--AI-Agent-green.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

This project is a comprehensive learning resource for building AI agents using **Pydantic AI**. It demonstrates various agent implementations, from basic agents to advanced ones with tools, streaming capabilities, and observability features.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Module Descriptions](#module-descriptions)
  - [Module 1: Basic AI Agents](#module-1-basic-ai-agents)
  - [Module 2: Agents with Tools](#module-2-agents-with-tools)
  - [Module 3: Observability with Logfire](#module-3-observability-with-logfire)
- [Usage Examples](#usage-examples)
- [Environment Variables](#environment-variables)
- [Running Jupyter Notebooks in PyCharm](#running-jupyter-notebooks-in-pycharm)
- [Dependencies](#dependencies)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project explores the capabilities of Pydantic AI by building various types of AI agents with different features:
- Basic conversational agents
- Agents with custom system prompts
- Agents with external tools (Wikipedia, Tavily Search)
- Streaming response agents
- Observable agents with Logfire integration

All implementations use **Groq's LLaMA 3.3 70B Versatile** model for fast and efficient inference.

## ✨ Features

- **Multiple Agent Types**: Basic, specialized, and tool-enabled agents
- **Streaming Responses**: Real-time text generation with streaming
- **External Tool Integration**: Wikipedia and Tavily web search
- **Observability**: Logfire integration for monitoring and debugging
- **Async/Sync Support**: Both synchronous and asynchronous implementations
- **Custom System Prompts**: Specialized agents for different tasks

## 📁 Project Structure

```
pydantic-ai-agent/
│
├── module_1/                          # Basic AI Agent implementations
│   ├── __init__.py
│   └── 1st_ai_agent.ipynb            # Introduction to Pydantic AI agents
│
├── module_2/                          # Agents with Tools
│   ├── __init__.py
│   ├── tools.ipynb                   # Wikipedia integration
│   └── common_tools.ipynb            # Tavily search integration
│
├── module_3/                          # Observability and Monitoring
│   ├── __init__.py
│   ├── 1_logfire_observer.ipynb      # Basic Logfire setup
│   └── 2_logfire_observer.ipynb      # Advanced Logfire with tools
│
├── .env                               # Environment variables (not in repo)
├── .gitignore                         # Git ignore file
├── requirements.txt                   # Project dependencies
├── LICENSE                            # Project license
└── README.md                          # This file
```

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- PyCharm (Professional Edition recommended for native Jupyter support)
- Groq API Key
- Tavily API Key (for Module 2)
- Logfire account (for Module 3)

### Setup Steps

1. **Clone the repository**
   ```powershell
   git clone <repository-url>
   cd pydantic-ai-agent
   ```

2. **Create a virtual environment**
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

3. **Install dependencies**
   ```powershell
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   LOGFIRE_TOKEN=your_logfire_token_here
   ```

5. **Configure PyCharm**
   - Open the project in PyCharm
   - Set the Python interpreter to `.venv`
   - Install Jupyter support (if using PyCharm Professional)

## 📚 Module Descriptions

### Module 1: Basic AI Agents

**File**: `module_1/1st_ai_agent.ipynb`

This module introduces the fundamentals of Pydantic AI agents:

1. **Basic Agent**: Simple question-answering agent
2. **Role-Based Agent**: System designer agent with specialized knowledge
3. **Boolean Response Agent**: Agent that provides Yes/No answers
4. **Translation Agent**: Translates text to Hindi
5. **Streaming Agent**: Real-time response streaming with time delays

**Key Concepts**:
- Creating agents with `Agent()` class
- Using `run_sync()` for synchronous execution
- Using `run()` for asynchronous execution
- Implementing streaming with `run_stream()`
- Custom system prompts and descriptions

**Example**:
```python
basic_agent = Agent("groq:llama-3.3-70b-versatile")
response = basic_agent.run_sync("Your question here")
print(response.output)
```

### Module 2: Agents with Tools

This module demonstrates how to integrate external tools with AI agents.

#### 2.1 Wikipedia Tool Integration

**File**: `module_2/tools.ipynb`

Implements a research agent that uses Wikipedia to find information:

- Uses LangChain's Wikipedia tool
- Custom tool decorator `@agent.tool_plain`
- Retrieves accurate information with citations

**Features**:
- Top 1 result from Wikipedia
- Max 5000 characters per response
- Clear citation requirements

**Example**:
```python
@research_agent.tool_plain
def search_from_wikipedia(query_search: str):
    """Search Wikipedia for information"""
    return langchain_wiki_query_tool.invoke(query_search)
```

#### 2.2 Tavily Search Tool Integration

**File**: `module_2/common_tools.ipynb`

Implements a web search agent using Tavily:

- Real-time web search capabilities
- Latest news and information retrieval
- Movie collections, AI advancements, and more

**Features**:
- Uses Pydantic AI's built-in `tavily_search_tool`
- Provides current, up-to-date information
- Cites sources from search results

### Module 3: Observability with Logfire

This module adds monitoring and debugging capabilities using Logfire.

#### 3.1 Basic Logfire Setup

**File**: `module_3/1_logfire_observer.ipynb`

Introduces Logfire for observability:

- Logfire configuration
- Pydantic AI instrumentation
- Basic logging and monitoring

**Features**:
```python
logfire.configure()
logfire.instrument_pydantic_ai()
logfire.info("Your log message")
```

#### 3.2 Advanced Logfire with Tools

**File**: `module_3/2_logfire_observer.ipynb`

Demonstrates tool monitoring with Logfire:

- Custom tool implementation (flight status checker)
- Log analysis for decision making
- Complete observability of agent actions

**Example Use Case**: Flight status checking agent that logs all operations

## 💡 Usage Examples

### Running a Basic Agent

```python
from pydantic_ai import Agent
from dotenv import load_dotenv

load_dotenv()

agent = Agent(
    "groq:llama-3.3-70b-versatile",
    system_prompt="You are a helpful assistant"
)

response = agent.run_sync("What is AI?")
print(response.output)
```

### Using Tools

```python
@agent.tool_plain
def custom_tool(input: str):
    """Your custom tool logic"""
    return result

response = agent.run_sync("Use the tool to find information")
```

### Streaming Responses

```python
async with agent.run_stream("Your query") as stream:
    async for chunk in stream.stream_text():
        print(chunk, end="", flush=True)
```

## 🔐 Environment Variables

Create a `.env` file with the following variables:

```env
# Required for all modules
GROQ_API_KEY=your_groq_api_key_here

# Required for Module 2 - Tavily Search
TAVILY_API_KEY=your_tavily_api_key_here

# Required for Module 3 - Logfire
LOGFIRE_TOKEN=your_logfire_token_here
```

**How to get API keys**:
- **Groq API**: Visit [console.groq.com](https://console.groq.com)
- **Tavily API**: Visit [tavily.com](https://tavily.com)
- **Logfire**: Visit [logfire.pydantic.dev](https://logfire.pydantic.dev)

## 🖥️ Running Jupyter Notebooks in PyCharm

### PyCharm Professional

1. Open any `.ipynb` file
2. PyCharm will automatically detect it as a Jupyter notebook
3. Run cells using the play button next to each cell
4. Ensure your virtual environment is selected as the interpreter

### PyCharm Community Edition

PyCharm Community doesn't have native Jupyter support. Use the terminal:

```powershell
# Activate virtual environment
.venv\Scripts\Activate.ps1

# Start Jupyter Notebook
jupyter notebook
```

This will open Jupyter in your browser where you can run the notebooks.

### Alternative: VS Code

You can also use Visual Studio Code with the Jupyter extension for a great notebook experience.

## 📦 Dependencies

Main dependencies (see `requirements.txt` for complete list):

```
jupyter                 # Jupyter notebook support
notebook               # Notebook interface
ipykernel             # Jupyter kernel
nest_asyncio          # Async support in notebooks
python-dotenv         # Environment variable management
pydantic-ai           # Main AI agent framework
langchain-community   # LangChain tools
wikipedia             # Wikipedia API wrapper
tavily                # Tavily search API
logfire               # Observability and monitoring
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Pydantic AI](https://ai.pydantic.dev/) - The AI agent framework
- [Groq](https://groq.com/) - Fast LLM inference
- [LangChain](https://langchain.com/) - Tool integrations
- [Logfire](https://logfire.pydantic.dev/) - Observability platform
- [Tavily](https://tavily.com/) - Web search API

## 📞 Support

If you have any questions or issues, please open an issue in the repository.

---

**Happy Learning! 🚀**

Built with ❤️ using Pydantic AI
