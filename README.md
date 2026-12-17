# Hugging Face Colab Starter Experiments

Hands-on experiments running open-weight AI models in Google Colab on a CPU runtime (`CUDA available: False`) using `transformers`, `huggingface_hub`, `accelerate`, and `torch`, authenticated with Hugging Face (`Aiwork12345`) via `HF_TOKEN` in Colab Secrets.

## What's Inside
- **Secure Setup & Auth:** Stored `HF_TOKEN` in Google Colab Secrets, verified account authentication (`Aiwork12345`), and resolved a `pip` dependency conflict between `datasets` and `huggingface-hub`.
- **Sentiment Analysis:** Ran `distilbert/distilbert-base-uncased-finetuned-sst-2-english` via `pipeline("sentiment-analysis", ...)`.
- **Text Generation:** Tested text continuation with `distilgpt2` using `pipeline("text-generation", ...)`.
- **Note Summarization on CPU:** Downloaded and ran `Qwen/Qwen3-0.6B` (~1.50 GB) on CPU (~50s inference) to summarize short notes on Colab and `HF_TOKEN`.

## How to Run
1. Open the notebook in Google Colab.
2. Add your Hugging Face token under **Secrets** (key icon in the left sidebar) as `HF_TOKEN` with notebook access enabled.
3. Run the cells from top to bottom. *(If you switch to a GPU runtime later, re-run your setup and install cells.)*

## Key Takeaways
- **Credential safety:** Keeping `HF_TOKEN` in Colab Secrets prevents exposing tokens in notebook code or GitHub commits.
- **CPU vs. GPU trade-offs:** Small models and quick checks run smoothly on CPU, while generative models like `Qwen/Qwen3-0.6B` take ~50s on CPU—making a GPU runtime (such as T4) helpful for larger models or faster runs.
- **Prompt structure:** Raw text prompts on instruct/chat models can repeat input or drift into extra text; structured chat messages (`system`/`user` roles) keep responses cleaner.

## Next Steps
- Use structured chat messages and cleaner output parsing.
- Switch to a **T4 GPU** runtime to test larger models faster.
- Move toward structured outputs, tool calling, and building multi-step AI agents.
