<p align="center">
  <img src="assets/banner.svg" alt="Augustine Manu-Frimpong: LLM inference, ML systems, reliable AI" width="100%">
</p>

<p align="center">
  <a href="mailto:augustinemanu2023@gmail.com"><img src="https://img.shields.io/badge/Email-augustinemanu2023%40gmail.com-4DB6AC?style=flat-square&labelColor=0D1117" alt="Email"></a>
  <a href="https://www.linkedin.com/in/augustinefrimp"><img src="https://img.shields.io/badge/LinkedIn-augustinefrimp-4DB6AC?style=flat-square&labelColor=0D1117" alt="LinkedIn"></a>
  <a href="https://pypi.org/project/patchahead/"><img src="https://img.shields.io/badge/PyPI-patchahead-4DB6AC?style=flat-square&labelColor=0D1117" alt="PyPI"></a>
</p>

I build LLM inference systems and research how to make language models cheaper to trust.

Computer science with a mathematics minor at Grambling State University, graduating May 2027. Previously a software engineering intern at LinkedIn, AfterQuery (Y Combinator) and eBay, and a fellow in Jane Street's IN FOCUS program. Looking for 2027 roles in software engineering, AI infrastructure and ML systems.

## Selected work

| Project | What it is | Result |
| --- | --- | --- |
| [kvserve](https://github.com/FrimpsManu/kvserve) | LLM inference engine from first principles: paged KV cache, continuous batching, prefix caching, a Triton paged-attention kernel and CUDA Graphs | 98–100% of vLLM's goodput at 4–32 req/s on an RTX 4090, token-identical to Hugging Face |
| [patchahead](https://github.com/FrimpsManu/patchahead) | CLI and GitHub Action that patches your code when an API you depend on changes, and proves each fix with your tests | 1,200+ [PyPI](https://pypi.org/project/patchahead/) downloads; 509 edits across 22 real migrations, 0 incorrect |
| [hallucination-detection-ddre](https://github.com/FrimpsManu/hallucination-detection-ddre) | Preregistered research: direct density-ratio estimation inside Bayesian sequential hallucination detection | 70% fewer NLI calls than the EMNLP 2023 baseline at equal detection quality, on two preregistered tests |
| [market-data-service](https://github.com/FrimpsManu/market-data-service) | Event-driven market data pipeline on Kafka, PostgreSQL, Redis, Celery and FastAPI | 3.1× ingest throughput; idempotent writes and a dead-letter queue; Redis serves 95% of reads |
| [pqc-flower](https://github.com/FrimpsManu/pqc-flower) | Post-quantum federated learning: ML-DSA-65 signed model updates over hybrid ML-KEM TLS | Group project |

## Open source

- **vLLM** [#63390](https://github.com/vllm-project/vllm/pull/63390): coalesces consecutive KV-cache `BlockRemoved` events, cutting events sent to cache-aware routers by 74% (4,220 to 1,111)

## Talks

- **SIAM CSE 2027** (accepted) and **IEEE Tech Forum on AI 2026**: *Efficient Hallucination Detection via Direct Density-Ratio Estimation*
- **Tapia 2026**, **US-RSE 2025** and **UNC Greensboro RMSC 2025**: *Adaptive Trend Extraction in Financial Time Series Using ℓ1 Trend Filtering*

## Stack

Python, C++, Go, SQL · PyTorch, Triton, CUDA Graphs, vLLM · FastAPI, gRPC, Kafka, PostgreSQL, Redis, Docker · AWS

## Contact

[augustinemanu2023@gmail.com](mailto:augustinemanu2023@gmail.com) · [LinkedIn](https://www.linkedin.com/in/augustinefrimp)
