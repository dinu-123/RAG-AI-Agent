# RAG AI Agent

An AI-powered Retrieval-Augmented Generation (RAG) application that enables users to interact with information from documents using natural language queries.

## Overview

RAG AI Agent combines document processing, vector search, and Large Language Models (LLMs) to retrieve relevant information and generate context-aware responses. It aims to make document-based information retrieval faster and more convenient.

## Key Features

- **Document Processing:** Load and process documents for information retrieval.
- **Vector Search:** Retrieve relevant information using vector embeddings.
- **AI-Powered Responses:** Generate context-aware answers using an LLM.
- **Natural Language Interaction:** Ask questions in simple conversational language.
- **Streamlit Interface:** Provides a user-friendly interface for interacting with the application.

## Technology Stack

- **Programming Language:** Python
- **Frontend:** Streamlit
- **AI/LLM:** Large Language Models
- **Core Concepts:** Retrieval-Augmented Generation (RAG), Embeddings, Semantic Search
- **Database:** Vector Database

## Project Structure

```text
RAG-AI-Agent/
│
├── main.py
├── streamlit_app.py
├── data_loader.py
├── vector_db.py
├── custom_types.py
├── README.md
├── pyproject.toml
├── uv.lock
└── .gitignore
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/dinu-123/RAG-AI-Agent.git
cd RAG-AI-Agent
```

### 2. Install Dependencies

If you have `uv` installed:

```bash
uv sync
```

Alternatively, install dependencies according to the project's `pyproject.toml`.

### 3. Configure Environment Variables

Add the API credentials required by the LLM provider in a `.env` file.

```env
OPENAI_API_KEY=your_api_key
```

Use the actual environment variable names expected by the application.

### 4. Run the Application

```bash
streamlit run streamlit_app.py
```

## How It Works

1. Documents are loaded and processed.
2. Relevant text is converted into embeddings.
3. Embeddings are stored in a vector database.
4. User queries are converted into vector representations.
5. Relevant document context is retrieved.
6. The LLM generates a response based on the retrieved context.

## Learning Outcomes

- Understanding Retrieval-Augmented Generation architecture.
- Working with Python-based AI applications.
- Exploring vector databases and semantic search.
- Understanding LLM integration.
- Building interactive applications using Streamlit.

## Future Improvements

- Support for multiple document formats.
- Conversation history and memory.
- Improved retrieval and ranking mechanisms.
- Source references for generated answers.
- Enhanced user interface and experience.

## Author

**Dinesh Vatala**

GitHub: [@dinu-123](https://github.com/dinu-123)

---

*This project is based on an existing open-source implementation and is maintained with appropriate attribution. See the original repository and its license for details.*
