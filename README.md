# Azure OpenAI Async Chat App

This repository contains an async Python chat client for Azure OpenAI.
The main implementation is in `chat-app/chat-async.py`, which uses the Azure SDK and the `openai` async client to send prompts and receive conversational responses.

## Project structure

- `chat-app/chat-async.py` - async chat client using `AsyncOpenAI` and Azure credential authentication.
- `MyAIClient.py` - sample Azure Projects/OpenAI client usage.
- `.env` - local environment variables file (ignored by Git).
- `.venv/` - Python virtual environment (ignored by Git).

## Requirements

- Python 3.13+
- `python-dotenv`
- `azure-identity`
- `azure-ai-projects`
- `openai`

## Setup

1. Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install python-dotenv azure-identity azure-ai-projects openai
```

3. Create a `.env` file in the project root with your Azure settings:

```ini
AZURE_OPENAI_ENDPOINT=https://<your-resource-name>.openai.azure.com
MODEL_DEPLOYMENT=<your-model-deployment-name>
```

> Do not commit the `.env` file. It is included in `.gitignore`.

## Usage

Run the async chat client:

```bash
python chat-app/chat-async.py
```

Type prompts at the console and enter `quit` to exit.

## Notes

- The app uses `DefaultAzureCredential` to authenticate against Azure.
- `AsyncOpenAI` is initialized using an Azure bearer token provider.
- The chat uses the Azure OpenAI Responses API with `model` and `input`.

## Git ignore guidance

The included `.gitignore` file excludes:

- virtual environment files (`.venv/`)
- local environment files (`.env`, `.env.*`)
- compiled Python files (`__pycache__/`, `*.pyc`)
- editor/IDE settings
- sensitive credential files
