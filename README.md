End-to-End GenAI Agent Platform with Docker Containerization

🚀 Project Overview

This project implements a production-ready, full-stack AI Agent platform. The core functionality is driven by a sophisticated LangGraph-based agent capable of real-time, grounded conversations using Retrieval-Augmented Generation (RAG). The application is containerized using Docker to ensure seamless, portable deployment across any environment.

Key Technologies: Python, LangChain/LangGraph, FastAPI, Streamlit, Docker.

🧱 Architecture

The platform follows a three-tier architecture, all orchestrated within a single Docker container:

Agent Core (LangGraph/LLM):

Utilizes LangGraph to define complex, stateful multi-step conversational workflows.

Implements RAG functionality by integrating the Tavily Search tool, ensuring all responses are grounded in current, real-time data.

Backend Layer (FastAPI):

A high-performance asynchronous API server responsible for receiving user payloads and invoking the LangGraph agent.

Runs on Container Port 8000.

Frontend Layer (Streamlit):

The user interface where users define the agent's persona (system prompt), select the LLM, and input queries.

Runs on Container Port 8501.

⚙️ Prerequisites

Docker installed on your system.

Required API Keys (e.g., Groq API Key, Tavily Search API Key) for the agent services.

🐳 Deployment via Docker (Recommended)

The entire application is containerized for instant deployment.

1. Build the Docker Image

Navigate to the project root directory (where the Dockerfile resides) and run the build command. Replace [your-dockerhub-username] with your actual Docker Hub username.

docker build -t [your-dockerhub-username]/langgraph-agent-app:latest .


2. Run the Container

The container runs both the FastAPI and Streamlit services simultaneously. You must map both container ports (8000 and 8501) to your host machine, and pass your API keys as environment variables.

docker run -d \
    -p 8000:8000 \
    -p 8501:8501 \
    -e GROQ_API_KEY="your_groq_key" \
    -e TAVILY_API_KEY="your_tavily_key" \
    --name langgraph-agent-container \
    [your-dockerhub-username]/langgraph-agent-app:latest


3. Access the Application

Once the container is running, the Streamlit UI (the frontend) will be accessible on your local machine:

Frontend UI: http://localhost:8501

FastAPI Documentation (Swagger UI): http://localhost:8000/docs

💻 Local Development Setup

If you wish to run the application outside of Docker:

Clone the repository:

git clone [your-repo-link]
cd [repo-name]


Install dependencies:

pip install -r requirements.txt


Set environment variables:

export GROQ_API_KEY="your_groq_key"
export TAVILY_API_KEY="your_tavily_key"


Run the application (both Streamlit and FastAPI servers must be started):

# Terminal 1 (Start FastAPI Backend)
python app.py

# Terminal 2 (Start Streamlit Frontend)
streamlit run ui.py
