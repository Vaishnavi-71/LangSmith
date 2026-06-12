# LangSmith Tracing and Prompt Management

This notebook demonstrates how to use LangSmith with LangChain for tracing LLM calls and pushing prompts/chains to LangSmith.

## Project Overview

LangSmith helps developers debug, monitor, and evaluate LangChain applications. This notebook shows two core workflows:

1. Enable LangSmith tracing for an OpenAI-compatible model call.
2. Push a Gemini-based prompt chain to LangSmith.

## Features

- LangSmith tracing setup
- OpenAI-compatible model call using OpenRouter
- Gemini model integration
- Prompt template creation
- LangChain runnable chain
- Push prompt/chain to LangSmith Hub

## Technologies Used

- Python
- LangChain
- LangSmith
- LangChain OpenAI
- LangChain Google GenAI
- OpenRouter API
- Google Gemini
- Google Colab userdata

## Installation

Run these commands:

```bash
pip install -U langchain
pip install langchain_openai
pip install langchain_google_genai
pip install -U langchain-google-genai
pip install -q langchain-openai
```

## API Keys Required

You need:

- LangSmith API key
- OpenAI/OpenRouter API key
- Gemini API key for the Gemini prompt example

Set them in Google Colab userdata:

```python
userdata.get("YOUR_LANGSMITH_API_KEY")
userdata.get("YOUR_OPENAI_API_KEY")
userdata.get("YOUR_GEMINI_API_KEY")
```

## Environment Variables

The notebook sets:

```python
os.environ["LANGSMITH_API_KEY"] = userdata.get("YOUR_LANGSMITH_API_KEY")
os.environ["OPENAI_API_KEY"] = userdata.get("YOUR_OPENAI_API_KEY")
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_PROJECT"] = "my-langchain-project"
```

## How It Works

### 1. LangSmith Tracing

The notebook enables tracing and runs a simple LLM call:

```python
response = llm.invoke("Explain how LangSmith tracing works in one sentence.")
```

This call can be viewed and debugged inside the LangSmith project dashboard.

### 2. Prompt Push to LangSmith

A prompt template is created:

```python
Tell me a brief {style} joke about {topic}.
```

Then it is connected to a Gemini model:

```python
chain = prompt | model
```

Finally, the chain is pushed to LangSmith:

```python
client.push_prompt("gemini-joke-generator", object=chain)
```

## Folder Structure

```text
LangSmith.ipynb
README.md
```

## Use Cases

- Debugging LangChain apps
- Tracking LLM inputs and outputs
- Monitoring prompt performance
- Saving reusable prompts
- Managing LLM experiments

## Future Improvements

- Add evaluation datasets
- Compare Gemini and OpenAI model outputs
- Add prompt versioning examples
- Add RAG tracing example
- Add error analysis workflow
