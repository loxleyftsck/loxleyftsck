<div align="center">
  <img src="./assets/ai-engineer-banner-animated.gif" width="100%" alt="Herald Michain Samuel Theo Ginting — AI Engineer" />
</div>

## About

I'm Herald Michain Samuel Theo Ginting, an **AI engineer** with a degree in Informatics (S.Kom.). I build backend systems for retrieval-augmented generation (RAG), run language models on resource-constrained hardware, and use simulation to evaluate multi-agent reinforcement learning.

I document the setup, baselines, and limitations behind benchmark results so readers can put the numbers in context.

## Featured projects

### MicroLLM-PrivateStack · Local LLM serving

Serves quantized DeepSeek-R1-1.5B locally through `llama-cpp-python`. The stack includes semantic caching, document retrieval, and a Flask API. The project reports **280 ms for uncached inference** and **18 ms for a cached response** on an **Intel Core i5-12400 with a 2 GB RAM limit**. [Source code](https://github.com/loxleyftsck/MicroLLM-PrivateStack) · [Benchmark report](https://github.com/loxleyftsck/MicroLLM-PrivateStack/blob/main/docs/STRESS_TEST_RESULTS.md)

### IndoGovRAG · Search and Q&A for Indonesian regulations

Combines BM25 keyword search with ChromaDB vector retrieval and uses Gemini for answer generation. The public release includes a FastAPI backend, a Next.js interface, and 53 indexed document chunks across more than 17 regulatory categories. [Source code](https://github.com/loxleyftsck/IndoGovRAG)

### EquilibriumX · Multi-agent negotiation

Trains bargaining agents with Ray RLlib and uses a local language model to turn their actions into natural-language messages. MLflow tracks experiments, and the dashboard shows prices, agent utility, and distance from the Nash equilibrium. [Source code](https://github.com/loxleyftsck/EquilibriumX-Multi-Agent-Negotiation-Sandbox)

### StockFlowML · Reproducible forecasting pipeline

Uses Indonesian Stock Exchange data to predict next-day price direction. The pipeline uses a logistic regression baseline, versions data and models with DVC, and defines CI checks and scheduled retraining with GitHub Actions. [Source code](https://github.com/loxleyftsck/StockFlowML)

### CARL-DTN · Context-aware network routing

Evaluates Q-learning and adaptive message replication in delay-tolerant networks. The ONE Simulator setup compares delivery probability, overhead, and latency against Epidemic, PRoPHET, and Spray and Wait. [Source code](https://github.com/loxleyftsck/Routing-Berbasis-Sadar-Konteks)

## Tech stack

- **AI and evaluation** · PyTorch, Ray RLlib, MLflow, DVC, ChromaDB, `llama.cpp`
- **Backend and infrastructure** · Python, FastAPI, Flask, TypeScript, Docker, Kubernetes, Linux
- **Simulation and smart contracts** · Java, The ONE Simulator, Solidity, Hardhat, OpenZeppelin

## Current interests

- Evaluating agentic systems with repeatable test harnesses.
- Comparing inverse reinforcement learning for portfolio optimization against a buy-and-hold baseline.
- Exploring zero-knowledge proofs for privacy in DAO governance.

I also built a staking prototype with per-second rewards and emergency withdrawal on BNB Smart Chain testnet. The contracts have no external audit. [BNB Staking DApp](https://github.com/loxleyftsck/bnb-staking-dapp)

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/herald-michain-samuel-theo-ginting-9b70762a3/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:heraldmsamuelginting@gmail.com)
