# ✈️ TripMate AI — Multi-Agent Travel Planner

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_AI-1C3C3C?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-LLM_Framework-green?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-LLM_Inference-F55036?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

An AI-powered multi-agent travel planning system that transforms
natural language travel requests into personalized itineraries,
flight suggestions, and hotel recommendations using LangGraph,
LangChain, Groq, and FastAPI.

## 🚀 Live Demo

[![Live Demo](https://img.shields.io/badge/Live_Demo-Try_TripMate_AI-2EA44F?style=for-the-badge&logo=render&logoColor=white)](https://tripmate-ai-multi-agent-travel-planner-7u9s.onrender.com)

🌐 **Live Application:** [Launch TripMate AI](https://tripmate-ai-multi-agent-travel-planner-7u9s.onrender.com)

### Interface redesign

The new TripMate interface features a cinematic mountain hero, editorial typography, a destination gallery, a structured travel planning form, and a dedicated itinerary workspace.

[View the redesigned frontend branch](https://github.com/Rahullkr4/TripMate-AI-Multi-Agent-Travel-Planner/tree/editorial-redesign)

The redesign is maintained separately until deployment is verified.

![TripMate homepage design preview](docs/Screenshot_9-12-2026_211242_tripmate-itinerary--3lkf9fju.preview.emergentagent.com.jpeg)

![TripMate travel planning and destination gallery design preview](docs/Screenshot_9-12-2026_211246_tripmate-itinerary--3lkf9fju.preview.emergentagent.com.jpeg)

## 📌 Project Overview

Travel planning often involves searching across multiple websites,
comparing flights, exploring accommodation options, and manually
organizing itineraries.

TripMate AI explores an intelligent multi-agent architecture
that brings these activities into a unified conversational
experience.

The system coordinates specialized AI agents to retrieve
travel-related information, generate personalized recommendations,
and create structured travel plans based on user requirements.

The project demonstrates Agentic AI, multi-agent orchestration,
external API integration, conversational state persistence,
and intelligent workflow automation.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User Travel Request] --> B[FastAPI Backend]
    B --> C[LangGraph Workflow]
    C --> D[Flight Agent]
    D --> E[Hotel Agent]
    E --> F[Itinerary Agent]
    F --> G[Final Response Agent]
    G --> H[Personalized Travel Plan]

    D -.-> I[AviationStack API]
    E -.-> J[Tavily Search API]
    C -.-> K[Groq LLM]
    C <--> L[PostgreSQL State Persistence]
```

---

## 🧠 Multi-Agent Workflow

| Agent | Responsibility |
|---|---|
| ✈️ Flight Agent | Retrieves flight-related information using AviationStack |
| 🏨 Hotel Agent | Searches for accommodation suggestions using Tavily |
| 🗺️ Itinerary Agent | Generates personalized day-by-day travel plans |
| 📝 Final Response Agent | Combines agent outputs into a structured travel response |

Each agent performs a specialized task within the LangGraph
workflow, contributing to a unified travel planning experience.

---

## ✨ Key Features

- AI-powered personalized travel planning
- Multi-agent collaboration and orchestration
- Natural language travel request processing
- Flight information retrieval using AviationStack
- Hotel research using Tavily Search
- Structured day-by-day itinerary generation
- LLM-powered recommendations using Groq
- Conversational state persistence with PostgreSQL
- LangGraph-based workflow coordination
- LangChain integration
- FastAPI backend and REST API support
- Interactive browser-based interface

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Generative AI | Large Language Models (LLMs) |
| Agentic AI Framework | LangGraph |
| LLM Framework | LangChain |
| LLM Inference | Groq |
| Backend Framework | FastAPI |
| Database | PostgreSQL |
| Flight Information | AviationStack API |
| Web Search | Tavily API |
| API Integration | REST APIs |
| Frontend | Jinja2, HTML, CSS, JavaScript |
| Version Control | Git, GitHub |

---

## 🔄 How It Works

### 1. User Input

The user submits a natural language travel request containing
information such as destination, budget, travel duration,
and personal preferences.

### 2. Flight Research

The Flight Agent retrieves flight-related information using
the AviationStack API.

### 3. Hotel Research

The Hotel Agent uses Tavily Search to explore accommodation
options and relevant travel information.

### 4. Itinerary Generation

The Itinerary Agent organizes the available information
into a personalized day-by-day travel plan.

### 5. Response Generation

The Final Response Agent combines the collected information
and generates a structured travel recommendation.

### 6. Conversation Persistence

PostgreSQL supports conversation state persistence,
allowing the application to maintain conversational context.

---

## 📂 Project Structure

```text
TripMate-AI-Multi-Agent-Travel-Planner/
│
├── app.py                  # FastAPI application
├── backend.py              # LangGraph travel workflow
├── requirements.txt        # Python dependencies
├── README.md               # Project documentation
├── LICENSE                 # MIT License
│
├── static/                 # Frontend assets
├── templates/              # HTML templates
└── tools/                  # Flight and web search integrations
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.10 or higher
- Git
- PostgreSQL
- Groq API Key
- Tavily API Key
- AviationStack API Key
- Internet connection

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Rahullkr4/TripMate-AI-Multi-Agent-Travel-Planner.git

cd TripMate-AI-Multi-Agent-Travel-Planner
```

### 2️⃣ Create a Virtual Environment

```bash
python -m venv .venv
```

For Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

For macOS/Linux:

```bash
source .venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Configure PostgreSQL

Ensure PostgreSQL is installed and running.

Create a database for the application:

```sql
CREATE DATABASE travel_db;
```

Configure the database connection using your PostgreSQL
username, password, host, and port.

### 5️⃣ Configure Environment Variables

Create a `.env` file in the project root directory.

```env
DATABASE_URL=postgresql://user:password@localhost:5432/travel_db
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
DEFAULT_ORIGIN_IATA=DAC
```

The default origin airport can be configured according
to your preferred departure location.

Never expose or commit API credentials to GitHub.

### 6️⃣ Run the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Application health check |
| POST | `/api/travel` | Processes a travel planning request |

### Example API Request

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message":"Plan a 3-day trip to Tokyo with a budget of $1200"}'
```

### Request Body

```json
{
  "message": "Plan a 3-day trip to Tokyo with a budget of $1200"
}
```

The workflow processes the request through specialized
AI agents and generates a structured travel response.

---

## 🌍 Example Travel Queries

- Plan a 5-day trip to Dubai within my budget.
- Suggest a 3-day vacation in Singapore.
- Find flight and hotel suggestions for a trip to Bangkok.
- Create a 7-day travel itinerary for Japan.
- Plan a budget-friendly trip to Goa.
- Suggest a weekend getaway from Delhi.

Travel information depends on external API availability
and may require independent verification.

---

## 💾 Database & Conversation Persistence

PostgreSQL is used to support conversational state persistence
within the travel planning workflow.

This demonstrates how relational databases can be integrated
with Agentic AI applications to maintain conversational context
and support multi-step interactions.

### Key Concepts

- PostgreSQL database integration
- Conversation state management
- Persistent workflow state
- Database connectivity
- Context-aware interactions

---

## 💡 Potential Applications

- AI-powered travel assistants
- Personalized itinerary generation
- Travel research automation
- Conversational tourism platforms
- Intelligent recommendation systems
- Multi-agent planning applications
- AI-powered customer assistance
- Automated information retrieval

---

## 📚 Learning Objectives

This portfolio project focuses on understanding:

- Generative AI and Large Language Models
- Agentic AI and Multi-Agent Systems
- LangChain and LangGraph
- Agent orchestration
- Prompt Engineering
- External API integration
- PostgreSQL database connectivity
- Conversation state persistence
- REST APIs and FastAPI
- Intelligent workflow automation
- Personalized recommendation systems

---

## 🚀 Future Enhancements

- Retrieval-Augmented Generation (RAG) integration
- Interactive maps and route visualization
- Weather API integration
- Improved budget optimization
- Currency conversion support
- Personalized destination recommendations
- User authentication and profile management
- Downloadable travel itineraries
- Support for additional LLM providers
- Cloud deployment and monitoring

These are proposed enhancements rather than existing features.

---

## 🔐 Security & Privacy

- Store API credentials in environment variables.
- Never commit the `.env` file to GitHub.
- Protect PostgreSQL database credentials.
- Rotate accidentally exposed API keys.
- Avoid submitting sensitive personal information.
- Implement authentication and rate limiting before
  public deployment.
- Verify external travel information before making
  reservations or payments.

---

## ⚠️ Limitations

TripMate AI is an educational portfolio project designed
to explore multi-agent AI architectures and travel planning
workflows.

Flight availability, hotel information, prices, and travel
recommendations may change and depend on external APIs.

The application does not guarantee real-time availability
or complete travel accuracy and does not directly book
flights or hotels.

Users should independently verify travel information
before making booking decisions.

---

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Commit your changes.
5. Open a pull request.

---

## 📖 Project Attribution

This is a tutorial-based portfolio learning project adapted from
[Bappy Ahmed's original repository](https://github.com/entbappy/TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph).

The application code is reproduced under the MIT License,
with documentation customized for this learning portfolio.

Local execution and deployment have not yet been verified.

---

## 📄 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for more information.

---

## 👨‍💻 About Me

Hi there! I'm **Rahul Kumar Lohra**, a Production Engineering
undergraduate at the **National Institute of Technology, Agartala**,
and an aspiring AI Engineer, Data Analyst, and Data Engineer.

I am passionate about Artificial Intelligence, Generative AI,
Agentic AI, intelligent automation, and data-driven technologies.

### 💻 Technical Interests

- Artificial Intelligence & Generative AI
- Agentic AI & Multi-Agent Systems
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- LangChain & LangGraph
- Python & SQL
- Data Analytics & Data Engineering
- PostgreSQL & Database Management
- Intelligent Automation

I am currently focused on strengthening my technical skills,
exploring modern AI technologies, and building practical
portfolio projects.

### 🔗 Connect With Me

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rahullkr4)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rahul-kumar-103bb62a7/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/rahul_kr_3/)

---

<div align="center">

### ⭐ Support This Project

If you find this project interesting or useful, consider giving
it a star on GitHub!

**Keep Learning | Keep Building | Keep Innovating**

</div>
