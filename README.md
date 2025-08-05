# Notion MCP Flask Application

## 🤖 What is this Application?

This is an intelligent **AI-powered Notion workspace assistant** built as a Flask web service. It bridges the gap between your Notion workspace and AI agents, allowing you to perform complex Notion operations through simple HTTP requests powered by artificial intelligence.

### 🧠 How it Works

The application leverages the **Model Context Protocol (MCP)** - a standardized way for AI models to securely connect and interact with external tools and data sources. Here's the magic behind it:

1. **MCP Integration**: Uses Notion's official MCP server to establish a secure, standardized connection to your Notion workspace
2. **AutoGen Agents**: Employs Microsoft's AutoGen framework to create intelligent agents that can understand natural language tasks
3. **AI-Powered Execution**: The agent uses OpenAI's language models to interpret your requests and execute appropriate Notion operations
4. **RESTful Interface**: Wraps everything in a simple HTTP API that you can call from any application or service

### 🎯 What Can It Do?

- **Smart Page Creation**: Create Notion pages with intelligent content based on natural language descriptions
- **Intelligent Search**: Search through your Notion workspace using natural language queries
- **Content Summarization**: Analyze and summarize existing Notion content
- **Automated Organization**: Help organize and structure your Notion workspace
- **Dynamic Updates**: Modify existing pages and databases based on contextual understanding
- **Cross-Platform Access**: Access your Notion workspace from any device or application via HTTP API

### 🌟 Why This Matters

Traditional Notion integrations require you to learn specific APIs and write custom code for each operation. This application transforms that experience by:

- **Natural Language Interface**: Just describe what you want to do in plain English
- **AI Understanding**: The agent interprets context and intent, not just keywords
- **Automated Workflows**: Chain multiple Notion operations together intelligently
- **Public Accessibility**: Share your Notion AI assistant with team members or integrate it into other services

A Flask-based web application that integrates Notion workspace with AutoGen agents using the Model Context Protocol (MCP). This application allows you to interact with your Notion workspace through AI agents via HTTP API endpoints.

## 🚀 Features

- **Notion Integration**: Connect and interact with your Notion workspace
- **AutoGen Agents**: Leverage Microsoft AutoGen framework for AI agent capabilities
- **MCP Protocol**: Uses Model Context Protocol for seamless tool integration
- **REST API**: Simple HTTP endpoints for task execution
- **Public Access**: Ngrok integration for public URL access
- **CORS Support**: Cross-origin resource sharing enabled

## 📋 Prerequisites

### 🛠️ Technical Requirements
- **Python 3.8+**: Programming language runtime
- **Node.js and npm**: Required for MCP Notion server execution

### 🔑 API Keys and Services

#### 📝 Notion
**What is Notion?**
Notion is an all-in-one workspace platform that combines note-taking, project management, databases, and collaboration tools. It allows you to create pages, databases, wikis, and complex workflows in a single, interconnected workspace.

**Why we need it:**
- **Notion API Key**: Required to authenticate and access your Notion workspace
- **How to get it**:
  1. Go to [Notion Developers](https://developers.notion.com/)
  2. Create a new integration
  3. Copy the "Internal Integration Token"
  4. Share your Notion pages/databases with the integration

#### 🤖 OpenAI
**What is OpenAI?**
OpenAI provides advanced AI language models (like GPT-4) that power the intelligent understanding and response generation in this application.

**Why we need it:**
- **OpenAI API Key**: Enables the AI agent to understand natural language and generate intelligent responses
- **How to get it**:
  1. Sign up at [OpenAI Platform](https://platform.openai.com/)
  2. Navigate to API Keys section
  3. Create a new API key
  4. Add billing information (pay-per-use model)

#### 🌐 Ngrok
**What is Ngrok?**
Ngrok is a tunneling service that creates secure public URLs for your local development servers. It allows external services and users to access your locally running application through the internet.

**Why we need it:**
- **Public Access**: Makes your local Flask app accessible from anywhere on the internet
- **Webhook Testing**: Perfect for testing integrations that require public endpoints
- **Secure Tunneling**: Provides HTTPS endpoints even for local HTTP servers
- **No Port Forwarding**: Bypasses firewall and NAT restrictions

**How to get Ngrok Auth Token:**
1. Sign up at [Ngrok](https://ngrok.com/)
2. Go to "Your Authtoken" in the dashboard
3. Copy the authentication token
4. Free tier provides basic tunneling capabilities

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <project-directory>
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv mcp
   # On Windows
   mcp\Scripts\activate
   # On macOS/Linux
   source mcp/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## ⚙️ Configuration

1. **Update API Keys in `final.py`**:
   - Replace `notion_secret` with your Notion API key
   - Replace the OpenAI API key in the model configuration
   - Replace `NGROK_AUTH_TOKEN` with your Ngrok auth token

2. **Environment Variables** (Optional):
   You can also set these as environment variables:
   ```bash
   export NOTION_API_KEY="your_notion_api_key"
   export OPENAI_API_KEY="your_openai_api_key"
   export NGROK_AUTH_TOKEN="your_ngrok_token"
   ```

## 🚀 Usage

1. **Start the application**
   ```bash
   python final.py
   ```

2. **The application will**:
   - Start a Flask server on port 7001
   - Create a public URL via Ngrok
   - Display the public URL in the console

3. **API Endpoints**:

   - **Health Check**
     ```bash
     GET /health
     ```
     Returns application status

   - **Root Endpoint**
     ```bash
     GET /
     ```
     Returns welcome message

   - **Task Execution**
     ```bash
     POST /run
     Content-Type: application/json

     {
       "task": "create a page 'final'"
     }
     ```

## 📝 Example Usage

### 🌐 Local Development
```bash
# Health check
curl -X GET http://localhost:7001/health

# Create a Notion page
curl -X POST http://localhost:7001/run \
  -H "Content-Type: application/json" \
  -d '{"task": "create a page final"}'

# Search Notion workspace
curl -X POST http://localhost:7001/run \
  -H "Content-Type: application/json" \
  -d '{"task": "search for pages about project planning"}'
```

### 🌍 Public Access via Ngrok
When you run the application, Ngrok creates a public URL like `https://abc123.ngrok.io`. You can then access your Notion AI from anywhere:

```bash
# From any device/location
curl -X POST https://abc123.ngrok.io/run \
  -H "Content-Type: application/json" \
  -d '{"task": "create a meeting notes page for today"}'

# From a web application
fetch('https://abc123.ngrok.io/run', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ task: 'summarize all pages tagged with project-alpha' })
})
```

### 🎯 Real-World Notion Operations

#### 📄 Page Management
```bash
# Create structured pages
curl -X POST https://your-ngrok-url.ngrok.io/run \
  -d '{"task": "create a project planning page with sections for goals, timeline, and resources"}'

# Update existing content
curl -X POST https://your-ngrok-url.ngrok.io/run \
  -d '{"task": "add a new task to my todo database: Review quarterly reports"}'
```

#### 🔍 Smart Search & Analysis
```bash
# Intelligent search
curl -X POST https://your-ngrok-url.ngrok.io/run \
  -d '{"task": "find all pages related to budget planning from last quarter"}'

# Content summarization
curl -X POST https://your-ngrok-url.ngrok.io/run \
  -d '{"task": "summarize the key points from all meeting notes this week"}'
```

#### 🗂️ Database Operations
```bash
# Database queries
curl -X POST https://your-ngrok-url.ngrok.io/run \
  -d '{"task": "show me all incomplete tasks assigned to John from the project database"}'

# Bulk operations
curl -X POST https://your-ngrok-url.ngrok.io/run \
  -d '{"task": "mark all tasks with deadline before today as overdue in the task database"}'
```

## 🏗️ Architecture & Component Details

### 🔄 Application Flow
```
User Request → Flask API → AutoGen Agent → MCP Server → Notion API → Notion Workspace
                    ↓
Public Internet ← Ngrok Tunnel ← Flask Response ← AI Processing ← Notion Response
```

### 🧩 Component Breakdown

#### 🌐 **Flask App**
- **Role**: Web server handling HTTP requests and responses
- **Functionality**: Provides REST API endpoints (`/health`, `/run`)
- **CORS**: Enables cross-origin requests for web applications

#### 🤖 **AutoGen Agent**
- **Role**: AI agent with Notion MCP tools integration
- **Capabilities**: Natural language understanding, task planning, tool execution
- **Model**: Uses OpenAI's o4-mini for intelligent decision making

#### 🔗 **MCP Server (Model Context Protocol)**
- **Role**: Standardized bridge between AI and Notion
- **Implementation**: Uses Notion's official MCP server (`mcp-remote`)
- **Security**: Handles authentication and secure API communication
- **Tools**: Provides structured methods for Notion operations

#### 📝 **Notion Integration**
- **Workspace Access**: Connects to your personal/team Notion workspace
- **Operations**: Create, read, update, search pages and databases
- **Permissions**: Respects Notion's sharing and permission settings
- **Real-time**: Direct API communication for immediate updates

#### 🌍 **Ngrok Tunneling**
- **Local to Public**: Converts `localhost:7001` to `https://xyz.ngrok.io`
- **HTTPS**: Provides secure SSL endpoints automatically
- **Dynamic URLs**: Generates new URLs each time (unless using paid plans)
- **Use Cases**:
  - Remote team access
  - Webhook endpoints
  - Mobile app integration
  - Third-party service connections

#### 🧠 **OpenAI Model (o4-mini)**
- **Purpose**: Powers the AI agent's understanding and reasoning
- **Capabilities**: Natural language processing, task interpretation, response generation
- **Integration**: Seamlessly works with AutoGen framework
- **Cost-Effective**: o4-mini provides good performance at lower costs

## 📦 Dependencies

Key dependencies include:
- `autogen-agentchat`: AutoGen agent framework
- `autogen-ext`: Extensions for MCP and tools
- `flask`: Web framework
- `pyngrok`: Ngrok Python wrapper
- `openai`: OpenAI API client
- `flask-cors`: CORS support

## 🔧 Customization

- **System Message**: Modify `SYSTEM_MESSAGE` to change agent behavior
- **Model**: Change the OpenAI model in the `setup_team()` function
- **Max Turns**: Adjust `max_turns` in RoundRobinGroupChat
- **Port**: Change the `port` variable for different port

## 🐛 Troubleshooting

1. **MCP Connection Issues**: Ensure Node.js is installed and accessible
2. **API Key Errors**: Verify all API keys are correctly set
3. **Port Conflicts**: Change the port if 7001 is already in use
4. **Ngrok Issues**: Check your Ngrok auth token and account limits

## 📚 References

- [Notion MCP Documentation](https://developers.notion.com/docs/get-started-with-mcp)
- [Notion MCP Server](https://github.com/makenotion/notion-mcp-server)
- [AutoGen Documentation](https://microsoft.github.io/autogen/)

## 📄 License

[Add your license information here]

## 🎨 Alternative Project Names

Here are some creative title suggestions for this project:

### 🤖 AI-Focused Names
- **NotionBot AI** - Simple and direct
- **Notion Agent Hub** - Emphasizes the agent-based approach
- **AI Notion Bridge** - Highlights the connection aspect
- **Notion Intelligence API** - Professional and descriptive
- **SmartNotion Gateway** - Suggests intelligent access

### 🌉 Bridge/Connection Names
- **Notion MCP Bridge** - Technical and accurate
- **Notion Connector AI** - Clear functionality
- **Notion API Assistant** - Helper-focused
- **Notion Workflow Engine** - Process-oriented
- **Notion Command Center** - Control-focused

### 🚀 Modern/Tech Names
- **NotionFlow** - Smooth and modern
- **Notion Nexus** - Connection hub concept
- **Notion Catalyst** - Enables transformation
- **Notion Autopilot** - Automated assistance
- **Notion Orchestrator** - Manages complex operations

### 💡 Creative Names
- **Notion Whisperer** - Understands your needs
- **Notion Genie** - Grants your workspace wishes
- **Notion Sage** - Wise workspace assistant
- **Notion Navigator** - Guides through your workspace
- **Notion Alchemist** - Transforms ideas into pages

### 🏢 Professional Names
- **Enterprise Notion Gateway** - Business-focused
- **Notion Workspace Manager** - Management-oriented
- **Notion Integration Platform** - Platform approach
- **Notion Service Layer** - Technical architecture
- **Notion API Orchestration** - Enterprise-grade

**Recommended**: `NotionFlow` or `Notion Agent Hub` for a good balance of clarity and modern appeal.

## 🤝 Contributing

[Add contribution guidelines here]