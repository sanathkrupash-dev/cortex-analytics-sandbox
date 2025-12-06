🚀 Cortex Analytics Sandbox

A conversational analytics engine combining SQL metrics, RAG, and LLM reasoning.

This project demonstrates your ability to build an end-to-end AI/Analytics product similar to:

Snowflake Cortex / Snowflake Agent

Microsoft Teams conversational analytics

Slack AI “Ask your data”

ServiceNow Now Assist–style data agent

It connects:

DuckDB → fast analytical SQL engine

LanceDB → vector search for RAG

Groq Llama 3.3 model → natural language insight generation

FastAPI → production-ready service layer

It allows users to ask questions like:

“What is the average order value and what patterns do you see in status?”

The system automatically:

Interprets the intent

Runs SQL

Pulls relevant context via embeddings

Generates a final human-like answer
