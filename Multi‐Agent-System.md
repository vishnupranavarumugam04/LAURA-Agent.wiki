LAURA – Multi-Agent Orchestration

LAURA uses a lightweight multi-agent system inspired by industrial agent design patterns.

🧩 Agents in LAURA
1. LLM Agent

  * Uses Gemini API

  * Handles conversations

  * Provides reasoning

  * Summaries & explanations

  * PDF processing (via Study Mate)

2. ML Predictive Agent

  * Loads ML models

  * Predicts productivity

  * Forecasts task success

  * Sends results to UI and logs

3. Planning/Concierge Agent

  * Generates optimized schedules

  * Creates study plans

  * Suggests habits

  * Supports daily decision-making

4. Evaluation Agent

  * Validates responses

  * Ensures coherence

  * Acts as quality controller

🔁 Agent Loop Overview

  * User action triggers orchestrator

  * Orchestrator delegates tasks to agents

  * Agents return results

  * Evaluation Agent filters outputs

  * Final output returned to frontend