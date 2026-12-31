<div align="center">
  <img src="clausegrid.svg" alt="ClauseGrid logo" width="96" />

# ClauseGrid

**Ask what the law says about AI, data and security, and see the clause that says it.**

### [clausegrid.aflah.xyz](https://clausegrid.aflah.xyz)

No account needed. Works on desktop and phone, in light and dark.

For compliance and product managers, developers, and students who study how a search system for legal text is built.

This repository is a showcase. The source code is private.

</div>

---

![An answer with its clauses beside it](screenshots/ask.png)

ClauseGrid is a retrieval-augmented generation (RAG) platform over nine laws and frameworks: the EU AI Act, GDPR, DORA, NIS2, the Cyber Resilience Act, the Data Act, India's DPDP Act and Rules, and the NIST AI Risk Management Framework. They are split into 2,877 clauses from the official texts.

A language model writes the answer from the clauses that were found. Code then checks each line for a citation and each figure against the clause it cites, and marks what fails. When the library does not cover a question, ClauseGrid refuses and shows the closest clauses.

## What you can do

### Compare laws
Ask one question of several laws and read the answers side by side.

![Three laws compared](screenshots/compare.png)

### Check a document
Compare a privacy notice, a data processing agreement, a supplier contract, a consent notice or an AI use policy with what the law asks for. The file is read in the browser. Only the passages that match a point are sent to the language model.

![A privacy notice checked against GDPR](screenshots/document.png)

### Read the law
Every law in full, with a link to each clause and to the official source.

![GDPR Article 33 in the reader](screenshots/reader.png)

### Write a research memo
Collect answers with their clauses, add your own notes, and print the memo or save it as a PDF.

## How it works

![How ClauseGrid answers a question and how it is kept correct](architecture.svg)

## Results

Measured on 99 test questions that were kept out of training: 72 that the laws answer and 27 that they do not. The questions were sent to the live website on 30 December 2026, and code checked every answer.

| Written answers | Result | 95% range |
| --- | --- | --- |
| Refused a question the laws do not cover | 26 of 27 (96%) | 82 to 99% |
| Answered a question the laws cover | 63 of 72 (88%) | 78 to 93% |
| Cited the right clause | 60 of 72 (83%) | 73 to 90% |
| Stated every expected fact | 59 of 72 (82%) | 72 to 89% |
| Every line cited and every figure proven | 55 of 64 (86%) | 75 to 92% |

| Finding the clause | Right clause first | In the top six |
| --- | --- | --- |
| Keyword search | 21% | 61% |
| Meaning search | 58% | 78% |
| Both, merged by rank | 44% | 81% |
| Cross-encoder | 56% | 86% |
| **Trained ranker, in use** | **63%** | **85%** |

A typical search takes 0.65 seconds and a written answer 3.1 seconds.

**What to know about these numbers.** The test is small, so the ranges are wide, and the trained ranker and the cross-encoder are too close to call. An earlier version was measured on 82 of these questions, so the test is not completely fresh. Most wrong answers begin with a clause that was not found. All of them are listed on the [Evaluation page](https://clausegrid.aflah.xyz/evaluation).

## Training and automation

Two models are trained in this project: one puts the clauses in order, one decides whether they are good enough to answer from.

- Every Monday the official laws are downloaded again and compared with the stored ones. A change starts a new training run.
- Training compares nine ways of ranking with two embedding models, on GitHub Actions.
- A quality gate rejects a model that does worse on the test questions.
- Every day a live test asks the website a question with a known answer.
- The [Monitoring page](https://clausegrid.aflah.xyz/monitoring) shows use, speed, confidence, drift and failed checks. Questions and documents are never stored.

![Training page](screenshots/training.png)

## Documentation

Read the [research paper](https://clausegrid.aflah.xyz/docs/paper): question, method, data, results, failures and references.

The full documentation is on the website: [architecture](https://clausegrid.aflah.xyz/docs/architecture), [data](https://clausegrid.aflah.xyz/docs/data), [search](https://clausegrid.aflah.xyz/docs/search), [training](https://clausegrid.aflah.xyz/docs/training), [evaluation](https://clausegrid.aflah.xyz/docs/evaluation), [answers and checks](https://clausegrid.aflah.xyz/docs/answers), [API](https://clausegrid.aflah.xyz/docs/api), [operations](https://clausegrid.aflah.xyz/docs/operations) and [limits and privacy](https://clausegrid.aflah.xyz/docs/limits).

<div align="center">
  <img src="screenshots/phone.png" alt="ClauseGrid on a phone" width="280" />
</div>

## Built with

Python, LightGBM, scikit-learn and ONNX Runtime for the data and the models. TypeScript, React and Vite for the website. Cloudflare Pages, Workers AI and D1 for the service. GitHub Actions for training, tests and checks. Language models: Gemma 4 and gpt-oss. Search models: BGE embeddings and reranker.

ClauseGrid is a research tool and does not give legal advice.

---

<div align="center">

**[clausegrid.aflah.xyz](https://clausegrid.aflah.xyz)**

Developed by [Mohd-Aflah](https://aflah.xyz). Contact: [support@aflah.xyz](mailto:support@aflah.xyz)

The source code is private. This repository is a public showcase of the project.

© 2026 Mohammed Aflah. All rights reserved.

</div>
