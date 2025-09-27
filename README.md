Q. What is Data Commons — Data Commons is an open knowledge repository that provides a unified view across multiple public data sets and statistics.

Google’s Data Commons platform collects data from sources like government surveys and the United Nations. The new MCP server enables integration with AI tools through simple prompts. The open MCP standard allows compatibility with any large language model, and Google provides starter kits and sample code through:

Colab
PyPI
GitHub
This move offers training, fine-tuning, and grounding datasets rooted in verified, real-world data, which helps developers fine-tune systems for specific use cases and avoid hallucinations. The MCP Server and associated tools are available to the public at no cost.


mcp
Data Commons MCP Tools with a Custom Agent
Run an agent using Google’s Agent Development Kit (ADK). Build and run an agent using Google’s Agent Development Kit (ADK). The agent you’ll build communicates over HTTP with a separate process running the Data Commons MCP tools.

Q: What is Agent Development Kit?
Agent Development Kit (ADK) is a flexible and modular framework for developing and deploying AI agents. ADK provides a powerful, open foundation (model-agnostic, deployment-agnostic, interoperable) that makes agent development feel like software development, complete with native multi-modal streaming and easy local debugging via a built-in UI.

pip install google-adk
Prerequisites
1. Get Data Commons API key
2. Install uv

Connect with MCP-enabled agent or client to connect to your running server

Option 1: Google Gemini CLI
Option 2: Google ADK natively
Option 3: Google ADK in Colab

**Steps for Google ADK in Colab (i.e. Option 3)**
**# 1. Add your Data Commons and Gemini API keys to the notebook’s secrets:
**# 2. Import required libraries and initialize secrets.
**# 3. Start the Data Commons MCP server in a subprocess.
****# 4.a. Set up your agent.****
**# 4.b. Define the agent’s core instructions (system prompt).
**# 4.c. Create the agent and initialize a session********
#🚀5. Take your agent for a spin!**
