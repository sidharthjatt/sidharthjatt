# Sidharth Choudhary

Final-year MSc–MTech in Data and Computational Science at IIT Jodhpur. I work on machine learning and LLM systems, credit risk models and a systematic equity strategy, and I try to break each one before I trust it.

[sidharthjatt.com](https://www.sidharthjatt.com) · [LinkedIn](https://www.linkedin.com/in/sidharthjatt) · jattsidh786@gmail.com

## Projects

### [Cost-Aware Contract Intelligence](https://github.com/sidharthjatt/cost-aware-contract-intelligence)

Sorts contract clauses into 100 types and checks whether a large LLM is worth paying for on the task. A fine-tuned DeBERTa-v3 reaches 0.81 macro-F1 on 3,000 held-out clauses, against 0.73 for a QLoRA-tuned Qwen2.5-1.5B and 0.61 for zero-shot Claude Sonnet 5, at about 1/500th of Sonnet's cost. Sending the least confident 4% of clauses to Sonnet failed a paired bootstrap and McNemar test, so the deployed service runs the encoder alone and flags those clauses for review.

[Live demo](https://cost-aware-contract-intelligence-111680840326.asia-south1.run.app) · [Model on Hugging Face](https://huggingface.co/sidharthjatt/deberta-v3-base-ledgar) · [Report](https://github.com/sidharthjatt/cost-aware-contract-intelligence/blob/main/REPORT.md)

<sub>PyTorch · Hugging Face · QLoRA · ONNX Runtime · FastAPI · Docker · Cloud Run · GitHub Actions</sub>

### [Credit Risk Modeling & Integrity Audit](https://github.com/sidharthjatt/credit-risk-modeling-integrity-audit)

A default model on 1.06 million Lending Club loans, built only with what a lender knows at approval, and an LLM agent that audits it for leakage. XGBoost on 180 features scores 0.730 ROC-AUC on an untouched 2017 test set, against 0.714 for logistic regression. The agent is a ReAct loop with eight read-only tools that is never told to look for leakage, and it caught a planted leak in 3 of 3 runs.

[Live site](https://sidharthjatt.github.io/credit-risk-modeling-integrity-audit/) · [Replay the agent runs](https://sidharthjatt.github.io/credit-risk-modeling-integrity-audit/runs.html)

<sub>XGBoost · SHAP · Optuna · Anthropic API · PostgreSQL · pgvector</sub>

### [Cross-Sectional Equity Research & Portfolio Construction](https://github.com/sidharthjatt/cross-sectional-equity-research)

My M.Tech thesis. A LightGBM model ranks NSE stocks every 20 trading days and the strategy holds the top 8, with next-open fills, Zerodha charges, slippage and capital-gains tax. On point-in-time Midcap 150 from 2019 to 2026 it returned 26.7% a year after costs and tax, with a Sharpe of 1.52, against 20.5% for buying and holding the index. On Nifty 50 and Nifty 100 most versions trail buy and hold, and the README has the tables for every universe. The execution path is also ported to NautilusTrader as a bookkeeping check.

[Results by universe](https://github.com/sidharthjatt/cross-sectional-equity-research#results) · [Variants tested](https://github.com/sidharthjatt/cross-sectional-equity-research#variants-tested)

<sub>LightGBM · pandas · NumPy · NautilusTrader</sub>

## Background

IIT JAM 2023 Mathematics, AIR 162 · GATE 2025 Data Science and AI, qualified · Department rank 4, IIT Jodhpur

Tools I use most: Python, SQL, PyTorch, scikit-learn, XGBoost, LightGBM, Hugging Face, PostgreSQL, Docker, FastAPI
