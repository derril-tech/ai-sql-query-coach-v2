# 🤖 AI SQL Query Coach
**with AutoGen Multi-Agent Framework**

🌐 **See the Live Application**: [https://ai-sql-query-coach.vercel.app/](https://ai-sql-query-coach.vercel.app/)

> **Learn SQL with an AI coach that shows every step. Describe your goal in English. The AI SQL Query Coach plans, critiques and executes SQL against a Supabase sandbox — while explaining exactly what's happening at every step.** ⚡

---

## ✨ Features

### 🎯 **Core Functionality**
- 🤖 **Natural Language to SQL** - Describe what you want in plain English — the AI converts it to SQL automatically
- 📚 **Query Explanation** - Paste SQL or describe what you want — the tutor breaks it down in clear English with step-by-step reasoning
- 🔄 **Multi-Agent Collaboration** - AutoGen multi-agent loop drafts SQL, critiques it, then returns the safest version for your schema
- 💾 **Live Query Execution** - Connect to a Supabase database sandbox and watch the results stream back into the UI instantly
- 📊 **Query Results Preview** - View results in a structured table with export options (CSV/JSON)

### 🎨 **Beautiful UI/UX**
- ✨ **Modern 2025 Design** - Glassmorphism, gradients, micro-animations
- 🌙 **Dark Mode** - Full theme support with smooth transitions
- 📱 **Fully Responsive** - Optimized for desktop, tablet, and mobile (93% mobile-ready)
- ♿ **Accessible** - WCAG AA compliant with keyboard navigation
- 🎯 **Intuitive Interface** - Clean, user-friendly design with real-time status updates

### 📊 **Dashboard Features**
- 📈 **Query History** - View all your recent SQL queries and explanations
- 🔍 **Replay Queries** - Click any history item to replay and modify queries
- 📝 **Conversation View** - See the full multi-agent conversation transcript
- 💬 **Dual Mode** - Switch between SQL Tutor (AutoGen) and Chat (OpenAI Direct)

### 🚀 **Advanced Features**
- 🎯 **Query Breakdown** - Interactive breakdown of SQL clauses with explanations
- 📋 **Schema Explorer** - Browse database tables and columns
- 📥 **Export Results** - Download query results as CSV or JSON
- 🔄 **Real-Time Status** - Live updates on query processing (queued, running, done)
- 💾 **Persistent History** - All queries and conversations saved to database
- 🎨 **SQL Syntax Highlighting** - Beautiful code highlighting for generated SQL
- 📋 **Copy to Clipboard** - One-click copy with toast notifications

---

## 🏗️ Tech Stack

### **Backend** 🐍
- **FastAPI** - Modern Python web framework
- **AutoGen** - Multi-agent AI framework (Student ↔ Tutor ↔ Critic)
- **OpenAI API** - GPT-4.1-mini for agent conversations
- **Python 3.11+** - Latest features and performance

### **Frontend** ⚛️
- **Next.js 15** - React 19 with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - Beautiful component library
- **Lucide Icons** - Modern icon set

### **Database & Cache** 💾
- **Supabase** - PostgreSQL with real-time capabilities (schema: `sqlcoach`)
- **Upstash Redis** - Serverless job queue & caching (prefix: `sqlcoach`)

### **Deployment** 🚀
- **Vercel** - Frontend deployment (Next.js)
- **Railway** - Backend deployment (FastAPI)
- **Alternative** - Full-stack deployment on Railway

---

### 🏠 Landing Page
*Beautiful landing page with feature highlights and clear value proposition*

### 🎮 Playground
*Interactive SQL learning interface with conversation panel, SQL panel, and query results*

### 📊 Dashboard
*Comprehensive dashboard with query history and replay functionality*

---

## 📖 User Guide

### 🎮 Using the Playground

1. **Choose Mode**
   - 🤖 **SQL Tutor** - AutoGen multi-agent system for SQL learning
   - 💬 **Chat** - Direct OpenAI chat for general questions

2. **Enter Your Query**
   - Type in plain English: *"Show me all users ordered by creation date"*
   - Or paste existing SQL: *"SELECT * FROM users WHERE active = true"*

3. **Watch the Magic**
   - See the Student and Tutor agents collaborate
   - Watch SQL being generated step-by-step
   - Get real-time status updates

4. **View Results**
   - **Query Tab** - See the generated SQL with syntax highlighting
   - **Plan Tab** - Interactive breakdown of SQL clauses
   - **Schema Tab** - Explore available database tables
   - **Results Tab** - View query results in a structured table

5. **Export & Share**
   - Copy SQL to clipboard
   - Export results as CSV or JSON
   - View full conversation history

### 📊 Using the Dashboard

1. **View Query History**
   - See all your recent SQL queries
   - View execution metadata (time, row count)
   - Check which tables were used

2. **Replay Queries**
   - Click any history card
   - Query is pre-filled in playground
   - Modify and re-run as needed

3. **Explore Schema**
   - Browse available tables
   - See column types and constraints
   - Understand your database structure

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** - Clean, bright interface
- 🌙 **Dark Mode** - Easy on the eyes
- 🖥️ **System** - Follows OS preference

### Query Templates
- Pre-built query templates for common scenarios
- Sample prompts to get started quickly
- Customizable query examples

---



## 🔒 Security & Safety

- **Read-only queries**: Only `SELECT` queries are allowed on the sample database
- **Query validation**: Destructive operations (DROP, DELETE, etc.) are blocked by Critic agent
- **Rate limiting**: 10 requests per minute per IP/project
- **Parameterized queries**: SQL injection protection
- **Environment variables**: No hard-coded secrets
- **CORS**: Configured for production security
- **Input sanitization**: User inputs are validated and sanitized

---

## 📝 Notes & Limitations

- **Sample database only**: Queries run against a read-only sample schema
- **Rate limiting**: Applied to prevent abuse (10 req/min)
- **Query limits**: Results are limited to 200 rows for safety
- **Caching**: Query results are cached for 60-300 seconds
- **AutoGen rounds**: Limited to 4 rounds per conversation for cost control
- **Model**: Uses GPT-4.1-mini for cost-effective operation

---


## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Creator

**Created by Derril Filemon**

---

## 🙏 Acknowledgments

- **AutoGen** - Multi-agent AI framework by Microsoft
- **OpenAI** - For GPT-4.1-mini API
- **Supabase** - For database & real-time capabilities
- **Upstash** - For Redis caching
- **Railway** - For deployment
- **Vercel** - For Next.js hosting
- **shadcn/ui** - For beautiful components
- **Next.js** - React framework
- **FastAPI** - Modern Python web framework

---

## 📞 Support

- 🐛 **Issues**: [GitHub Issues](https://github.com/derril-tech/ai-sql-query-coach/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/derril-tech/ai-sql-query-coach/discussions)

---

<div align="center">

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
