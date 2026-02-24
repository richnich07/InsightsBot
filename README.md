# InsightsBot
AI-powered chatbot that converts natural language to SQL using Vanna.ai, LangChain &amp; Ollama, executes queries on live databases, and visualizes results with interactive Plotly charts.

Users can ask questions in plain English, and the system automatically:

Generates optimized SQL queries
Fetches live data
Converts results into charts
Displays insights through a conversational interface

Built for modern, AI-powered data exploration.

To run the frontend: npm install
                     npm run dev

To run the backend: venv\Scripts\activate
                    python -m uvicorn src.main:app --reload
