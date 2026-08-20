WeenAIthDev

<div align="center">
■ ■ ■ ■   ■       ■   ■ ■ ■ ■   ■   ■       ■ ■ ■ ■
■         ■       ■   ■         ■   ■       ■
■ ■ ■     ■   ■   ■   ■ ■ ■     ■   ■       ■ ■ ■
■         ■ ■   ■ ■   ■         ■   ■       ■
■ ■ ■ ■   ■       ■   ■ ■ ■ ■   ■ ■ ■       ■ ■ ■ ■

W E E N A I T H D E V

Backend Engineering · AI/ML · DevOps · Automation

</div>

⸻

👋 About Me

I build backend systems, APIs, machine learning applications, AI-powered tools, and automation workflows.

My focus is on understanding software end-to-end — from Python and API design to databases, machine learning, AI systems, Docker, CI/CD, and deployment.

Product Idea
     ↓
   Python
     ↓
  FastAPI
     ↓
PostgreSQL
     ↓
  AI / ML
     ↓
Automation
     ↓
 Docker
     ↓
  CI / CD
     ↓
Deployment

Build it. Understand it. Improve it.

⸻

🚀 What I’m Building

┌──────────────────────────────────────────────────────┐
│                  ENGINEERING LAB                     │
├──────────────────────────────────────────────────────┤
│                                                      │
│  🐍  Python backend systems                          │
│  ⚡  FastAPI REST APIs                               │
│  🐘  PostgreSQL databases                            │
│  🤖  AI-powered applications                         │
│  🧠  Machine learning systems                        │
│  ⚙️  Automation workflows                            │
│  🐳  Dockerized applications                         │
│  🔄  CI/CD pipelines                                 │
│  🌐  Deployment & infrastructure                     │
│  🌱  Open-source contributions                       │
│                                                      │
└──────────────────────────────────────────────────────┘

⸻

🧠 Currently Learning

🐍 Backend Engineering

* Python
* FastAPI
* REST API design
* Pydantic
* SQLAlchemy
* PostgreSQL
* Database design
* Authentication
* API testing
* Error handling
* Async programming

🤖 AI & Machine Learning

Machine Learning

* Data preprocessing
* Feature engineering
* Model training
* Model evaluation
* Scikit-learn pipelines
* Model persistence
* Model serving
* Prediction APIs

AI

* LLM APIs
* Prompt engineering
* Structured outputs
* RAG
* Embeddings
* Vector search
* AI + backend integration
* AI-powered automation

🐳 DevOps

Linux
  ↓
Docker
  ↓
Docker Compose
  ↓
GitHub Actions
  ↓
CI/CD
  ↓
Deployment
  ↓
Logging
  ↓
Monitoring

⚙️ Automation

* Background jobs
* Scheduled tasks
* Webhooks
* External APIs
* Workers
* AI workflows
* Automated pipelines

⸻

🧪 Featured Projects

📊 Doughnut Chart API

FastAPI · Python · Matplotlib · Cloudinary · REST API

A backend API that converts structured data into dynamically generated doughnut-chart visualizations.

This project explores the complete path from data input → backend processing → visualization generation → hosted output → API response.

🔗 Project

Doughnut Chart API
FastAPI backend for programmatic data visualization

🏗️ Architecture

                     CLIENT
                        │
                        ▼
                 ┌────────────┐
                 │  FastAPI   │
                 │   API      │
                 └─────┬──────┘
                       │
                       ▼
                ┌─────────────┐
                │   Request   │
                │ Validation  │
                └──────┬──────┘
                       │
                       ▼
                ┌─────────────┐
                │    Data     │
                │  Analysis   │
                └──────┬──────┘
                       │
                       ▼
                ┌─────────────┐
                │ Matplotlib  │
                │  Doughnut   │
                │    Chart    │
                └──────┬──────┘
                       │
                       ▼
                ┌─────────────┐
                │ Cloudinary  │
                │ Image Host  │
                └──────┬──────┘
                       │
                       ▼
                   IMAGE URL
                       │
                       ▼
                    CLIENT

✨ What it does

The API accepts structured data, analyzes/aggregates the values, generates a doughnut chart using Matplotlib, uploads the generated image to Cloudinary, and returns the resulting image information through the API.

🔧 Key Features

* FastAPI REST endpoints
* Pydantic request validation
* Structured input handling
* Data aggregation
* Programmatic chart generation
* Matplotlib doughnut charts
* Generated image management
* Cloudinary integration
* OpenAPI / Swagger documentation
* Deployed API
* Backend-driven visualization

📊 Example Dataset

The project was tested using the Superstore dataset.

Regional sales were aggregated into:

┌─────────────┬───────────────┐
│ Region      │ Sales         │
├─────────────┼───────────────┤
│ Central     │ 492,646.91    │
│ East        │ 669,518.73    │
│ South       │ 389,151.46    │
│ West        │ 710,219.68    │
└─────────────┴───────────────┘

These values are then transformed into a visual doughnut chart.

🧠 Engineering Concepts

HTTP Request
     ↓
Pydantic Validation
     ↓
Data Processing
     ↓
Aggregation
     ↓
Visualization Logic
     ↓
Image Generation
     ↓
Cloudinary Upload
     ↓
API Response

📚 What I Practiced

* Designing FastAPI endpoints
* Request/response validation
* Separating application logic
* Data processing inside APIs
* Programmatic visualization
* File/image handling
* External service integration
* API debugging
* Deployment
* OpenAPI documentation

Main lesson: turning a notebook-style data visualization into a reusable backend service.

⸻

🚢 Titanic Survival Prediction

Python · Pandas · NumPy · Scikit-learn · Jupyter

A machine-learning classification project that predicts whether a passenger survived the Titanic disaster.

ML Pipeline

Raw Dataset
     ↓
Exploration
     ↓
Data Cleaning
     ↓
Missing Values
     ↓
Feature Engineering
     ↓
Preprocessing
     ↓
Model Training
     ↓
Evaluation
     ↓
Prediction

Focus Areas

* Exploratory data analysis
* Missing-value handling
* Feature engineering
* Categorical preprocessing
* Train/test splitting
* Model training
* Model evaluation
* Scikit-learn pipelines
* Model persistence
* Prediction workflow

The project provides a foundation for moving from notebook-based ML experimentation toward production ML and FastAPI model-serving APIs.

⸻

💰 Expense Management API

Python · FastAPI · PostgreSQL · Pydantic · SQLAlchemy

A backend API for managing expense records while practicing real backend and database patterns.

Features

* Create expenses
* Retrieve expenses
* Update expenses
* Delete expenses
* Request validation
* PostgreSQL persistence
* Error handling
* HTTP status codes
* Partial updates

Architecture

Client
  ↓
FastAPI Router
  ↓
Pydantic Schema
  ↓
Business Logic
  ↓
SQLAlchemy
  ↓
PostgreSQL

Concepts Practiced

* CRUD APIs
* Database sessions
* Pydantic models
* SQLAlchemy
* PostgreSQL
* HTTP exceptions
* Partial-update schemas
* API design
* Database interaction

⸻

🗄️ Retail Database & SQL Analysis

PostgreSQL · SQL · Data Analysis

A relational database project focused on querying and analyzing retail data.

SQL Concepts

SELECT
WHERE
JOIN
GROUP BY
HAVING
ORDER BY
LIMIT
OFFSET
Subqueries
Aggregations

This project strengthened the SQL and relational-database fundamentals used in backend engineering.

⸻

📈 Data Analysis & Visualization

Python · Pandas · NumPy · Matplotlib

Practical data-analysis and visualization work covering:

* Data cleaning
* Missing-value analysis
* GroupBy
* MultiIndex
* Aggregation
* Exploratory data analysis
* Scatter plots
* Pie charts
* Categorical visualization
* Business-data analysis

These projects provide the analytical foundation for machine learning and data-driven backend systems.

⸻

🧩 Engineering Mindset

I approach projects as connected systems, rather than isolated technologies.

       DATA
        │
        ▼
    DATABASE
        │
        ▼
      API
        │
        ▼
 BUSINESS LOGIC
        │
     ┌──┴──┐
     ↓     ↓
    AI     ML
     │     │
     └──┬──┘
        ↓
   AUTOMATION
        │
        ▼
     DOCKER
        │
        ▼
      CI/CD
        │
        ▼
    DEPLOYMENT
        │
        ▼
 MONITORING / LOGS

⸻

🌱 Open Source

I’m developing the ability to work inside existing production codebases.

My contribution workflow:

EXPLORE
   ↓
UNDERSTAND
   ↓
FIND A USEFUL CHANGE
   ↓
IMPLEMENT
   ↓
TEST
   ↓
OPEN PR
   ↓
REVIEW
   ↓
IMPROVE
   ↓
MERGE

I focus on meaningful contributions and understanding the codebase, rather than simply increasing contribution counts.

⸻

🎯 Long-Term Direction

             BACKEND
                │
        ┌───────┴───────┐
        ↓               ↓
      AI / ML         DEVOPS
        │               │
        └───────┬───────┘
                ↓
           AUTOMATION
                ↓
       PRODUCTION SYSTEMS

My goal is to become capable of taking an idea through the complete engineering lifecycle:

Prototype → Backend → Database → AI/ML → Automation → Deployment

⸻

🤝 Collaboration

Interested in:

* Backend engineering
* AI / ML applications
* Developer tools
* API development
* Automation
* Data-driven applications
* Open-source projects
* Practical product engineering

⸻

📡 System Status

Python        ████████████████████
Backend       █████████████████░░░
SQL           █████████████████░░░
ML            ██████████████░░░░░░
AI            █████████████░░░░░░░
DevOps        ████████████░░░░░░░░
Automation    ███████████░░░░░░░░░
Open Source   ██████████░░░░░░░░░░

⸻

<div align="center">

WEENAIThDEV

■ ■ ■ ■   ■       ■   ■ ■ ■ ■   ■   ■       ■ ■ ■ ■
■         ■       ■   ■         ■   ■       ■
■ ■ ■     ■   ■   ■   ■ ■ ■     ■   ■       ■ ■ ■
■         ■ ■   ■ ■   ■         ■   ■       ■
■ ■ ■ ■   ■       ■   ■ ■ ■ ■   ■ ■ ■       ■ ■ ■ ■

Backend · AI/ML · DevOps · Automation

Build small. Understand deeply. Improve continuously.

</div>

<!--
**WeenAIthDev/WeenAIthDev** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
