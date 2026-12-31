# Sidharth Choudhary

M.Tech Data Science student at IIT Jodhpur, in the final year of the MSc–MTech dual degree in Data and Computational Science. I build machine learning and LLM systems, credit risk models and a systematic equity strategy, and I try to break each one before I trust it.

Right now I'm writing up my thesis, and the equity strategy from it is paper trading with my team.

[sidharthjatt.com](https://www.sidharthjatt.com) · [LinkedIn](https://www.linkedin.com/in/sidharthjatt) · jattsidh786@gmail.com

<br>

### [Cost-Aware Contract Intelligence](https://github.com/sidharthjatt/cost-aware-contract-intelligence)

Is a large LLM worth paying for when a small fine-tuned model will do? I fine-tuned DeBERTa-v3 to sort contract clauses into 100 types and tested it against a QLoRA-tuned Qwen and two Claude models, zero-shot, on the same 3,000 held-out clauses. The encoder won on accuracy and costs about 500 times less than Sonnet. Sending its least confident clauses to Sonnet didn't help in a paired bootstrap and McNemar test, so the deployed service runs the encoder alone and flags those clauses for review.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/contract-dark.png">
  <img src="assets/contract-light.png" alt="Macro-F1 by model: fine-tuned DeBERTa-v3 0.81, QLoRA Qwen2.5-1.5B 0.73, Claude Sonnet 5 zero-shot 0.61, Claude Haiku 4.5 zero-shot 0.57" width="100%">
</picture>

[Live demo](https://cost-aware-contract-intelligence-111680840326.asia-south1.run.app) · [Model on Hugging Face](https://huggingface.co/sidharthjatt/deberta-v3-base-ledgar) · [Report](https://github.com/sidharthjatt/cost-aware-contract-intelligence/blob/main/REPORT.md)
<br><sub>PyTorch · Hugging Face · QLoRA · ONNX Runtime · FastAPI · Docker · Cloud Run · GitHub Actions</sub>

<br>

### [Credit Risk Modeling & Integrity Audit](https://github.com/sidharthjatt/credit-risk-modeling-integrity-audit)

Public models on the Lending Club data often report AUCs above 0.90 because they read columns filled in after the loan ended. I removed 38 of them and built a default model on 1.06 million loans using only what a lender knows at approval. Then I wrote a ReAct agent with eight read-only tools to audit the pipeline without ever telling it to look for leakage. To check that it can find a leak at all, I planted one back in.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/credit-dark.png">
  <img src="assets/credit-light.png" alt="ROC-AUC on 2017 loans: logistic regression 0.714, tuned XGBoost 0.730, XGBoost with a planted leak 0.873, flagged by the agent in 3 of 3 runs" width="100%">
</picture>

[Live site](https://sidharthjatt.github.io/credit-risk-modeling-integrity-audit/) · [Replay the agent runs](https://sidharthjatt.github.io/credit-risk-modeling-integrity-audit/runs.html)
<br><sub>XGBoost · SHAP · Optuna · Anthropic API · PostgreSQL · pgvector</sub>

<br>

### [Cross-Sectional Equity Research & Portfolio Construction](https://github.com/sidharthjatt/cross-sectional-equity-research)

My M.Tech thesis. A LightGBM model ranks NSE stocks every 20 trading days and the strategy holds the top 8, with next-open fills, Zerodha charges, slippage and capital-gains tax. The chart is the version that sizes by volatility and scales exposure with market breadth, on historical index membership. It beats buy and hold in some universes and trails it in others, and I'd rather show all of them than pick the best one.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/equity-dark.png">
  <img src="assets/equity-light.png" alt="CAGR after costs and tax, strategy against buy and hold, for nine NSE universes from 2019 to 2026" width="100%">
</picture>

[Results for every universe and sizing rule](https://github.com/sidharthjatt/cross-sectional-equity-research#results) · [Variants tested](https://github.com/sidharthjatt/cross-sectional-equity-research#variants-tested)
<br><sub>LightGBM · pandas · NumPy · NautilusTrader</sub>

<br>

### [Hybrid RAG Document Intelligence](https://github.com/sidharthjatt/hybrid-rag-document-intelligence)

Ask a question about a PDF and get an answer written only from its text, with the pages it came from, or a plain "not found" when the document doesn't say. Search combines dense vectors with BM25, so it matches meaning as well as exact names and numbers. I tested it with 25 questions on one paper. For 18 of the 20 the paper answers, the evidence was in the top five chunks, and it refused all five that the paper doesn't. That is a small test, so I read the scores as a first check.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rag-dark.png">
  <img src="assets/rag-light.png" alt="Where search ranked the evidence for 20 answerable questions: first for 13, second to fifth for 5, not in the top five for 2" width="100%">
</picture>

[Live demo](https://hybrid-rag-document-intelligence.streamlit.app) · [Evaluation](https://github.com/sidharthjatt/hybrid-rag-document-intelligence#evaluation)
<br><sub>Qdrant · BM25 · fastembed · Groq · RAGAS · FastAPI · Docker · Streamlit · GitHub Actions</sub>

<br>

---

IIT JAM 2023 Mathematics, AIR 162 · GATE 2025 Data Science and AI, qualified · Department rank 4, IIT Jodhpur
