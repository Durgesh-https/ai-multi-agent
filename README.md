🤖 AI Agent Builder – Visual AI Workflow Platform

Live Demo: [https://.com](https://ai-multi-agent-one.vercel.app)

A full-stack AI Agent Builder platform that enables users to create, configure, and execute intelligent AI agents through an interactive drag-and-drop workflow editor.

Built using Next.js, React, LangGraph, and PostgreSQL, the platform combines AI orchestration, external tool integrations, configurable agent memory, and real-time streaming to simplify AI workflow development.

🚀 Key Features
🔐 GitHub Authentication: Secure OAuth authentication using Better Auth.
🤖 Agent Management: Create, configure, manage, and delete AI agents.
🎨 Visual Workflow Builder: Drag-and-drop workflow editor using React Flow (Start → Agent → End).
⚡ AI Execution Engine: LangGraph-powered orchestration with Google Gemini.
🔧 Tool Integrations: Calculator, Weather, Web Search, GitHub tools, and custom HTTP APIs.
🧠 Agent Memory: Enable or disable memory for individual agents.
📚 Ready-Made Templates: Weather, Web Research, and PR Review agents.
💬 Interactive Playground: Test agents with real-time streaming responses and tool execution status.
🛡️ Execution Safety: Configurable runtime safety limits and input validation.
🧠 System Architecture
text
User
|
v
Next.js Application
|
v
GitHub Authentication
|
v
Agent Dashboard
|
v
Visual Workflow Builder
|
v
LangGraph Runtime
|
+--------+---------+
| | |
v v v
Gemini Web External
Search Tools
| | |
+--------+---------+
|
v
Agent Response
|
v
Streaming Chat

PostgreSQL + Prisma
Data Persistence

🛠️ Technology Stack
Category Technologies
Frontend Next.js 16, React 19, TypeScript
Styling Tailwind CSS v4, shadcn/ui
Workflow Builder React Flow (XYFlow)
State Management Zustand, TanStack Query
Authentication Better Auth, GitHub OAuth
Database PostgreSQL, Prisma 7
AI Orchestration LangChain, LangGraph
AI Model Google Gemini
Integrations Tavily, Open-Meteo, GitHub REST API
Validation Zod
Tools pnpm, ESLint
⚙️ Getting Started

1. Clone the Repository

bash
git clone https://github.com/Durgesh-https/ai-multi-agent.git
cd ai-multi-agent

2. Install Dependencies

bash
pnpm install

3. Configure Environment Variables

Create a .env file:

env
DATABASE_URL="your_postgresql_connection_string"

BETTER_AUTH_SECRET="your_auth_secret"
BETTER_AUTH_URL="http://localhost:3000"

GITHUB_CLIENT_ID="your_github_client_id"
GITHUB_CLIENT_SECRET="your_github_client_secret"

GOOGLE_API_KEY="your_google_gemini_api_key"
TAVILY_API_KEY="your_tavily_api_key"

4. Run Database Migrations

bash
pnpm prisma migrate deploy

5. Start the Application

bash
pnpm dev

Open: http://localhost:3000

📈 Future Enhancements
Multi-agent collaboration.
Advanced workflow branching.
Workflow versioning and sharing.
Execution history and monitoring.
Additional LLM and API integrations.
🧪 What This Project Demonstrates
Full-stack application development.
Visual workflow orchestration.
AI agent development using LangGraph.
LLM and external API integrations.
OAuth authentication and database management.
Real-time streaming and state management.
Modular and scalable application architecture.
👨‍💻 Developer

Durgesh | Full Stack Developer

GitHub: @Durgesh-https
Repository: AI Multi-Agent Builder
⭐ Project Vision

Making AI agent development accessible through a visual platform that combines intelligent automation, flexible tool integrations, and powerful workflow orchestration.

Build. Connect. Automate. Execute.

📄 License

No license has been specified yet.
