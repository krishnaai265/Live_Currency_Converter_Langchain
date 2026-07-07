# Currency Converter with LangChain

This project demonstrates how to build a flexible, tool-using conversational agent using **LangChain** and **OpenAI**. It leverages external APIs to fetch real-time currency conversion rates and performs calculations dynamically based on user prompts.

## Features

* **Tool Binding**: Uses LangChain's `bind_tools` to expose custom Python functions to the LLM.
* **API Integration**: Fetches real-time exchange rates via the ExchangeRate-API.
* **Agentic Workflow**: The agent autonomously determines which tools to call, parses the output, and executes chained operations (e.g., first fetching the rate, then performing the conversion).
* **Dynamic Argument Injection**: Demonstrates how to inject tool outputs into subsequent tool arguments programmatically.

## Prerequisites

* Python 3.13+
* An [OpenAI API Key](https://platform.openai.com/)
* An [ExchangeRate-API Key](https://www.exchangerate-api.com/)

## Installation

1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   
2. **Install dependencies**:

```bash
pip install langchain-openai langchain-core requests
```

3. **Configuration**:
Set your environment variables in the script or your environment:

4. **Python**
```bash
import os
os.environ["OPENAI_API_KEY"] = "your_openai_api_key_here"
```
**Note:** Update the API URL in get_conversion_factor with your own valid key from ExchangeRate-API.

**How It Works**
**Tool Creation:** Defined two tools: get_conversion_factor (API fetch) and convert (math operation).

**Model Binding:** The ChatOpenAI model is bound to these tools, allowing it to output tool_calls when a user asks for conversion.

**Execution Loop:**

The model analyzes the prompt and returns necessary tool calls.

The script executes the API call, extracts the rate, and injects it into the conversion function's arguments.

The final result is passed back to the LLM to generate a natural language response.

**Usage**
You can invoke the agent by providing a list of messages to the model:

**Python**
```bash
from langchain_core.messages import HumanMessage

messages = [HumanMessage('What is the conversion factor between INR and USD, and based on that can you convert 10 inr to usd')]
# ... execute the agentic loop as shown in the notebook
```
