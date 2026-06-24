# LangChain Ollama Learning

This is a beginner-friendly notebook project for learning how to use a local LLM with Ollama and LangChain.

The notebook uses Ollama instead of a paid API key, so the model runs locally on your computer.

## What This Covers

- Calling a local Llama model from Python
- Using generation parameters like temperature, top-p, and token limits
- Creating reusable prompts
- Using LangChain `PromptTemplate`
- Building a simple LCEL chain with `RunnableLambda`

## Requirements

Install the Python packages:

```bash
pip install -r requirements.txt
```

Install Ollama:

[https://ollama.com/download](https://ollama.com/download)

Download and run the model:

```bash
ollama run llama3.2
```

## How To Run

1. Start Ollama.
2. Open the notebook in Jupyter.
3. Run the cells from top to bottom.

Notebook:

```text
notebooks/langchain_ollama_lcel_demo.ipynb
```

## Notes

The notebook talks to Ollama using:

```text
http://localhost:11434/api/generate
```

No paid API key is required.
