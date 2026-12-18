# Daniel Chen

CS senior at Emory (B.A., May 2027). I test and evaluate software, data pipelines and AI systems, mostly in Python, SQL and TypeScript. Looking for full-time roles from May 2027 in QA/test automation, data, AI evaluation or software engineering.

## Projects

- [citefirst](https://github.com/dannyc7765/citefirst): Live Q&A app for Emory CS degree rules and College policies ([try it](https://citefirst.onrender.com)) that quotes the exact page text, with every quote checked by code against the source. On a frozen, run-once test set it got 82% of answerable questions right and made up an answer to 1 of 50 unanswerable ones.
- [llm-wrong-answers](https://github.com/dannyc7765/llm-wrong-answers): Measured how often a small LLM (Qwen2.5-1.5B) makes up answers to unanswerable SQuAD 2.0 questions across four setups, with a frozen config and a one-time test run. It still made up answers 72.5–100% of the time. I hand-labeled 50 failures against the AI's labels (kappa 0.64).
- [icu-mortality-subgroup-audit](https://github.com/dannyc7765/icu-mortality-subgroup-audit): DuckDB SQL and Python pipeline on the eICU-CRD Demo with 91 pytest data-validation checks and hospital-grouped CV, plus a 2-page Power BI dashboard. Main finding: the models are near chance for patients 80+.
- [transactional-api-engine](https://github.com/dannyc7765/transactional-api-engine): FastAPI + PostgreSQL purchase API with row locks, bearer-token auth, idempotency keys and 77 pytest tests, including a test that kills the DB connection mid-purchase.
- [juice-shop-automation-harness](https://github.com/dannyc7765/juice-shop-automation-harness): Playwright + TypeScript UI and API tests for OWASP Juice Shop with a smoke gate, sharded CI and Allure reports.

All five were built with Claude Code; each repo says how and logs my decisions.

## Contact

[Portfolio](https://dannyc7765.github.io) · danny.chen@emory.edu · [LinkedIn](https://www.linkedin.com/in/daniel-chen-cs)
