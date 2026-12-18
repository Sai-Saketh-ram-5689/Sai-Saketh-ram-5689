# Sai Saketh Ram

**AI Engineer · LLM inference, agentic AI and MCP · Python backend**
<br><sub>Hyderabad, India · B.Tech CSE (AI), Amrita Vishwa Vidyapeetham, 2026</sub>

I'm an AI engineering graduate building agentic AI applications and experimenting with efficient local LLM
inference. My work focuses on measurable model performance, reliable AI workflows and practical backend systems.

![Python](https://img.shields.io/badge/Python-1E3A8A?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-1E3A8A?style=flat-square&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-1E3A8A?style=flat-square&logo=huggingface&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-334155?style=flat-square&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-334155?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-334155?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-475569?style=flat-square&logo=docker&logoColor=white)

## Flagship projects

### [LLM Engineering Lab](https://github.com/Sai-Saketh-ram-5689/llm-engineering-lab)

Practical LLM engineering research on a 4 GiB RTX 3050 Laptop GPU. Reproducible benchmarks for FP16, INT8 and NF4
quantization, KV caching, time to first token, context-length scaling and GPU telemetry on Qwen2.5 models, plus a
deterministic 50-question quality evaluation. Every chart regenerates from the committed CSVs.

`PyTorch` `Transformers` `bitsandbytes` `pandas` `GitHub Actions`

### [EduPilot AI](https://github.com/Sai-Saketh-ram-5689/edupilot-ai)

An agentic assistant for school academic operations, built as an assignment. A LangGraph supervisor plans each
request and hands steps to specialist agents that call 40 tools on 6 MCP servers: question papers, answer
evaluation, analytics, personalised worksheets and remedial scheduling. Bookings, parent messages and final marks
run only after a teacher approves them. All student data is synthetic.

`LangGraph` `MCP Python SDK` `FastAPI` `React` `SQLite`

## Verified results

| Result | Context |
| --- | --- |
| **54.01% less model memory** | Qwen2.5-0.5B, FP16 → NF4 with double quantization: 949.42 → 436.63 MiB allocated |
| **46% → 70% strict accuracy** | Qwen2.5-0.5B vs 1.5B, both NF4, greedy decoding, 50-question custom test set |
| **4,096-token prompt in 3.10 GiB** | Qwen2.5-0.5B FP16 peak allocation on the 4 GiB GPU; mean time to first token rose from 73 ms at 128 tokens to 3.1 s at 4,096 |
| **6 MCP servers · 40 tools** | EduPilot AI, official Python MCP SDK over stdio |
| **72 + 27 passing tests** | EduPilot AI's offline pytest suite · LLM Engineering Lab's unit tests in CI |

Each number comes from the linked repository's committed results or test runs.

## More projects

| Project | What it shows |
| --- | --- |
| [Hiver Support Agent](https://github.com/Sai-Saketh-ram-5689/hiver-support-agent) | Intent classification, retrieval-grounded replies and escalation on real Twitter support data, with a 220-example hand-reviewed golden set and candid failure analysis |
| [GenAR Safety Report Generator](https://github.com/Sai-Saketh-ram-5689/g_sai_saketh_ram_genar_challenge) | Drug-safety (PADER-style) reports where Python computes every number, the LLM only narrates, and a validator checks each figure before human review |
| [Claim Prediction](https://github.com/Sai-Saketh-ram-5689/claim-prediction) | Leakage-safe feature engineering, baseline-aware model selection and a FastAPI inference service on synthetic healthcare claims |
| [Indian Traffic Sign Recognition](https://github.com/Sai-Saketh-ram-5689/indian-traffic-sign-recognition) | EfficientNet-B0 classifier for 59 sign classes with a Streamlit app |

## Experience and education

- **AI engineering projects · 2026–present.** Benchmarking local LLMs and building agent workflows with MCP.
- **Cognizant · SAP Commerce Cloud intern.** Built reusable Angular and TypeScript components with SAP Spartacus and integrated REST APIs.
- **Amrita Vishwa Vidyapeetham, Amaravati · 2026.** B.Tech in Computer Science and Engineering (AI).

## Achievements and certifications

- Grand Prize Winner, HackX Amrita UI/UX Hackathon
- IEEE published author
- Oracle Cloud Infrastructure 2025 Generative AI Professional
- Oracle AI Vector Search Professional

## Outside the terminal

I run long distance and cross country: Cross Country Champion and inter-campus 800 m silver medallist. Running taught
me to work in splits: check the pace, adjust, keep going. I benchmark models the same way.

## Contact

[Email](mailto:saketh.ram.ginjupalli@gmail.com) · [All repositories](https://github.com/Sai-Saketh-ram-5689?tab=repositories)
