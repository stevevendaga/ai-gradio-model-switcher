# Switch between local and hosted chat models

A single streaming interface routes prompts to Llama or GPT through a model selector.

[Read the notebook](main.ipynb)

## Try it

Run the same request for a three-line explanation of embeddings on both backends. Compare time to first text and adherence to the line limit.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Start Ollama and run `ollama pull llama3.2`. The client expects port 11434.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.
