### Hi, I'm Sunny Saurabh Pandey

AI/ML Engineer at Xcelore · M.Sc. IT from Dhirubhai Ambani University (DA-IICT, 8.27/10) · Selected for MS(R) in NLP at IIIT-H (LTRC) · GATE CSE & PGEE qualified.

[LinkedIn](https://www.linkedin.com/in/sunny00) | [Hugging Face](https://huggingface.co/Sunny8804) | [SLM-125M-Bio Demo](https://slm-125m-bio.sunny-ml.workers.dev) | [Email](mailto:mesunnypandey2016@gmail.com)

---

### Background
- **MS(R) in NLP at IIIT-H (LTRC)** — selected in 2025; also qualified GATE CSE & PGEE.
- **M.Sc. IT, DA-IICT (2023–2025)** — did my final-semester research internship & thesis under Dr. Amit Mankodi on time-series forecasting (ARIMA/SARIMA, Prophet, LSTM, GRU, Transformers) over 500K+ records (~15% MAPE gain).
- **AI/ML Engineer @ Xcelore (Feb 2026 – Present)** — sole AI developer on **QualifAI** (`goqualifai.ai`, FastAPI + AWS SQS/ECS, Claude/Gemini/OpenAI/Groq via Portkey, NeMo Guardrails, LLM-as-judge, LangChain ReAct + Tavily, Redis, OpenTelemetry/SigNoz), **STERIS VHP v2.0** (CatBoost + FastAPI on AWS), and **RF-DETR / SAM / ONNX** vision pipelines.
- **Intel Unnati (Summer 2024)** — sentiment analysis over Intel chipset reviews (classical ML, DL, Transformers).

---

### Recent Build: [`SLM-125M-Bio`](https://github.com/sunnypandey00/slm-125m-bio)
Trained a **125.8M biomedical Llama** 100% from scratch (`8xH100`, custom 16K BPE, 3.26B tokens seen, `$39.14` total compute) through Instruct, QA-SFT, DPO, GRPO, RLAIF+PPO, and multi-doc RAFT.

[Live Playground](https://slm-125m-bio.sunny-ml.workers.dev) | [6 HF Checkpoints](https://huggingface.co/Sunny8804) | [54.2K Curated Dataset](https://huggingface.co/datasets/Sunny8804/slm-125m-bio-posttrain) | [Live API](https://mesunnypandey2016--slm-125m-bio-api-web-app.us-east.modal.run/models)

- **DPO** beat SFT **80.8%** head-to-head (`MedGemma-2-26B` swapped judge) with 2.9% repetition.
- **RAFT** (trained on top of DPO) hit **0.795** multi-doc F1 (`94.8%` recall) and **7.30/10** on single-doc grounded QA (`100%` faithfulness).

---

### Other Repos
- [`MFA-Alignment-Assignment`](https://github.com/sunnypandey00/MFA-Alignment-Assignment) — forced speech alignment with Montreal Forced Aligner, G2P & numeric normalization
- [`sentiment-analysis-intel-unnati-2024-internship`](https://github.com/sunnypandey00/sentiment-analysis-intel-unnati-2024-internship) — Intel Unnati chipset review sentiment analysis
- [`shl_agent`](https://github.com/sunnypandey00/shl_agent) — LLM agent & retrieval prototype
- [`Loan-default-prediction-with-fastapi-end-point`](https://github.com/sunnypandey00/Loan-default-prediction-with-fastapi-end-point) — credit-risk ML served with FastAPI

---

### Stack
`PyTorch` · `Transformers` · `vLLM` · `LangGraph` · `LangChain` · `MCP` · `Portkey` · `NeMo Guardrails` · `FastAPI` · `pgvector` · `Redis` · `AWS (SQS/ECS/S3)` · `Modal` · `Docker` · `OpenTelemetry`
