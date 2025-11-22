🔷 High-Level System Flow

  User interacts through Streamlit UI

  UI sends events → LAURA Orchestrator

  Orchestrator coordinates between:

    * LLM Agent

    * ML Predictive Agent

    * Evaluation Agent

    * Planning/Concierge Agent

  These agents produce:

    * Predictions

    * Recommendations

    * Chat responses

    * Study analyses

  Results are logged to SQLite database

  UI displays dashboard, metrics, insights

🔷 Core Components
1. Frontend Layer – Streamlit UI

  * Dashboard

  * Scheduler

  * Study Mate

  * Buddy

  * Settings

  * Advanced Analytics

2. Multi-Agent Layer

LLM Agent

  * Reasoning

  * Chat

  * Study assistance

ML Predictive Agent

  * Productivity estimation

  * Task success prediction

Planning/Concierge Agent

  * Schedules

  * Optimized routines

  * Recommendations

Evaluation Agent

  * Checks quality of outputs

  * Verifies agent loop results

🔷 Data Layer
SQLite Database (laura.db)

Stores:

  * Tasks

  * Metrics

  * Productivity logs

  * Chat history

  * Agent logs

ML Models

  * productivity_model.pkl

  * task_success_model.pkl

  * Standard scalers

  * Metadata JSON