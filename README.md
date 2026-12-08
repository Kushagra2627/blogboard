# BlogBoard – AI-Powered Technical Blogging Platform

BlogBoard is an AI-driven blogging platform that automates the process of generating and publishing technical articles focused on Artificial Intelligence and Machine Learning.

It uses Large Language Models to create structured technical content and a workflow-based architecture to manage the generation process. The generated articles are then made available through a lightweight static website.

## Features

- **AI-Based Content Generation:** Automatically generates technical articles using an LLM.
- **Workflow Orchestration:** LangGraph manages the different stages of the content generation pipeline.
- **Fast AI Inference:** Integrates Groq API for language model processing.
- **Automated Execution:** GitHub Actions supports scheduled workflow execution.
- **Static Frontend:** Provides a simple interface for browsing published articles.
- **Structured Output:** Organizes generated content into readable blog posts.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12+ | Backend development |
| LangGraph | AI workflow orchestration |
| Groq API | LLM inference |
| python-dotenv | Environment variable management |
| uv | Python dependency management |
| GitHub Actions | Workflow automation |
| HTML, CSS, JavaScript | Frontend development |

## Prerequisites

Make sure the following are available in your development environment:

- Python 3.12 or later
- uv package manager
- Groq API key

## Configuration

### 1. Set Up the Environment

Create a virtual environment:

```bash
uv venv
```

Activate it:

**Windows:**
```powershell
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### 2. Install Dependencies

Install the required Python packages:

```bash
uv pip install -r backend/requirements.txt
```

### 3. Configure the Groq API

The backend requires a Groq API key to communicate with the language model.

- Visit [Groq Console](https://console.groq.com/).
- Create an account and generate an API key.
- Create a `.env` file in the project root directory.

Add the following variable:

```env
GROQ_API_KEY=your_api_key_here
```

Keep your API key private. Do not upload the `.env` file to a public repository.

## Running the Application

### Start the Backend

Execute the following command from the project root:

```bash
python backend/run.py
```

This starts the AI content generation pipeline.

### Start the Frontend

Open a separate terminal and run:

```bash
python -m http.server 8000 --directory frontend
```

Open your browser and navigate to:

```text
http://localhost:8000
```

## How It Works

The application follows an automated content generation workflow:

1. The backend initiates the content generation process.
2. LangGraph manages the execution of the workflow.
3. Groq processes prompts and generates article content.
4. The generated content is formatted for publication.
5. GitHub Actions can automate scheduled execution and deployment.
6. The frontend displays the available articles.

## Project Structure

```text
BlogBoard/
│
├── backend/
│   ├── run.py
│   └── requirements.txt
│
├── frontend/
│   └── Static website files
│
├── .github/
│   └── workflows/
│
├── .env
└── README.md
```

*The structure above provides a simplified overview of the application.*

