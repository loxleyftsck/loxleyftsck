<div align="center">
  <img src="./assets/ai-engineer-banner-animated.gif" width="100%" alt="Herald Michain Samuel Theo Ginting — AI Engineer" />
</div>

## About

I'm Herald Michain Samuel Theo Ginting, an **AI engineer** with a degree in Informatics (S.Kom.). I build retrieval and document AI systems, run speech and language models on resource-constrained hardware, and evaluate models against explicit baselines.

## Selected AI projects

### TuturLab · Local speech recognition

Runs Qwen3-ASR-0.6B on CPU to transcribe Indonesian and English audio. The Gradio app splits recordings into chunks, uses Silero VAD to skip silence, and saves partial transcripts as processing progresses. [Source code](https://github.com/loxleyftsck/TuturLab)

### MicroLLM-PrivateStack · Local LLM inference

Serves quantized DeepSeek-R1-1.5B through `llama-cpp-python` with a Flask API, document retrieval, and semantic caching. The project reports **280 ms for uncached inference** and **18 ms for a cached response** on an **Intel Core i5-12400 with a 2 GB RAM limit**. [Source code](https://github.com/loxleyftsck/MicroLLM-PrivateStack) · [Benchmark report](https://github.com/loxleyftsck/MicroLLM-PrivateStack/blob/main/docs/STRESS_TEST_RESULTS.md)

### KarsaHire · Evidence retrieval for recruitment

A local prototype that uses PaddleOCR to read scanned CVs and BM25 to surface evidence for each hiring criterion. It records source pages and reviewer decisions so a hiring team can trace a score back to the underlying evidence. [Source code](https://github.com/loxleyftsck/KarsaHire)

### IndoGovRAG · Retrieval-augmented QA for Indonesian regulations

Combines BM25 and ChromaDB vector search with reranking and Gemini answer generation in a FastAPI service. The public branch indexes 53 document chunks across more than 17 regulatory categories. [Source code](https://github.com/loxleyftsck/IndoGovRAG)

### Transit Demand Forecasting · Time-series ML and evaluation

Forecasts hourly ridership across 428 New York MTA stations. The pipeline tunes LightGBM with Optuna and tracks experiments with MLflow. On the held-out test set, tuned LightGBM reached **25.06 MAE** versus **42.24** for the same-hour-last-week baseline. [Source code and results](https://github.com/loxleyftsck/transit-demand-forecasting)

### EquilibriumX · Multi-agent reinforcement learning

Trains bargaining agents with Ray RLlib and uses a local language model to translate agent actions into negotiation messages. MLflow tracks experiments, and the dashboard shows agent utility and distance from Nash equilibrium. [Source code](https://github.com/loxleyftsck/EquilibriumX-Multi-Agent-Negotiation-Sandbox)

## Tech stack

- **Models and inference** · PyTorch, Transformers, `llama.cpp`, Qwen3-ASR, PaddleOCR
- **Retrieval and backend** · BM25, ChromaDB, Python, FastAPI, Flask
- **Training and evaluation** · LightGBM, Optuna, MLflow, Ray RLlib

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/herald-michain-samuel-theo-ginting-9b70762a3/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:heraldmsamuelginting@gmail.com)
