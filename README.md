<div align="center">

# Hasan Hazırbulan

**AI Engineer · Backend & Mobile Developer**
İstanbul, Türkiye

I build AI systems that hold up outside the notebook: models do the reading, plain code makes the decisions,<br/>
and a person reviews what the checks flag. Every project ships with tests, CI and a demo you can run.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hasanhaz%C4%B1rbulan/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hasanhazirbulan@gmail.com)

</div>

---

## Featured projects

| Project | What it shows | Stack |
|---|---|---|
| [**Inbox to Ledger**](https://github.com/hasanhazirbulan/doc-intake-pipeline) | Turns messy supplier invoices (PDFs, scans, emails, spreadsheets) into checked records. Claude extracts the fields; rule-based checks catch total mismatches, duplicates and unknown vendors, and route them to a review queue. | Python · Claude API · FastAPI · PostgreSQL · Docker |
| [**One Seat · Ticketing API**](https://github.com/hasanhazirbulan/event-ticketing-api) | Who gets the last seat when 1,000 buyers click at once? Redis seat holds and idempotent PostgreSQL checkout, verified by a 1,000-request race in CI: 1 winner, 99 identical receipt replays, 1 charge. | TypeScript · Node.js · PostgreSQL · Redis |
| [**Alder Lane · Support Routing**](https://github.com/hasanhazirbulan/ai-support-routing-poc) | Benchmarks three ticket classifiers and turns routing accuracy into a projected ROI. [Live demo](https://alder-lane-support.streamlit.app/) · [ROI report](https://github.com/hasanhazirbulan/ai-support-routing-poc/blob/main/ROI.md) | Python · scikit-learn · FastAPI · Streamlit |
| [**Banking AI Assistant**](https://github.com/hasanhazirbulan/banking-ai-assistant) | Answers banking policy questions with citations and looks up demo balances through tool calls. [Evaluation report](https://github.com/hasanhazirbulan/banking-ai-assistant/blob/main/evaluation/analysis.md) | Python · LangGraph · Pydantic · MCP · FastAPI |
| [**Enron NLP Pipeline**](https://github.com/GulfemKupeli/Enron-NLP-Pipeline) | Can internal emails signal a company's collapse early? A three-person team project on the 517K-email Enron corpus: VADER weak labels, a TF-IDF model comparison (Linear SVC 87.9% test accuracy, 5-fold CV), sentiment over time against the stock price, and network analysis of who emailed whom. | Python · scikit-learn · spaCy · NetworkX |
| [**Invoice Review Assistant**](https://github.com/hasanhazirbulan/invoice-review-assistant) | Extracts invoice fields from PDFs, validates totals and sends discrepancies to human review. | Python · Poppler · SQLite · Docker |

<div align="center">
<a href="https://github.com/hasanhazirbulan/event-ticketing-api"><img src="https://raw.githubusercontent.com/hasanhazirbulan/event-ticketing-api/main/docs/seat-race.gif" width="640" alt="Replay of 1,000 buyers racing for one seat: one hold granted, 99 receipt replays, one simulated charge"/></a>
<br/><sub>One Seat: 1,000 concurrent hold attempts, one winner. Replayed from a GitHub Actions run.</sub>
</div>

## Mobile & web apps

| Project | What it does | Stack |
|---|---|---|
| [**FieldCheck**](https://github.com/hasanhazirbulan/fieldcheck) | Offline-first equipment inspections with checklist sync and automated sync tests. | SwiftUI · FastAPI · SQLite |
| [**Reelog**](https://github.com/hasanhazirbulan/watch_verse) | Movie & TV tracker: picks that fit your evening, shared watchlists, spoiler-safe recaps. iPhone and iPad. | Flutter · Firebase · TMDB |
| [**Make Dinner Together**](https://github.com/hasanhazirbulan/make-dinner-together) | Splits a recipe between two cooks on two phones, with shared timers and handoffs. [Live](https://make-dinner-together.netlify.app) | JavaScript · PWA |
| [**Anka**](https://apps.apple.com/tr/app/anka-recovery/id6784242439) | Bilingual addiction recovery app, [on the App Store](https://apps.apple.com/tr/app/anka-recovery/id6784242439): craving SOS tools, daily check-ins and a 12-week progress calendar, no account needed. | React Native · Expo · TypeScript |
| [**JobSwipe**](https://github.com/GulfemKupeli/JobSwipe-AI-Powered-Job-Matching-Platform) | Swipe-based job discovery that merges four job APIs into one PostgreSQL model, with Gemini interview prep and CV-to-job fit feedback. | React · TypeScript · PostgreSQL · Supabase · Gemini |
| [**Learn.inc**](https://github.com/GulfemKupeli/Learn.inc-AI-Powered-Student-Productivity-App) | Study app that uses Gemini to summarize PDFs and generate quizzes and flashcards. | Flutter · Firebase · Gemini |

## AI engineering fundamentals

Small, reproducible projects I use to practice the basics deliberately, each with synthetic data and tests.

- [**AI Engineering Lab Notes**](https://github.com/hasanhazirbulan/ai-engineering-lab-notes): notebooks on dataset audits, leakage-safe splits, ticket retrieval, threshold selection and calibration.
- [**Build Until Hired: AI Engineer Edition**](https://github.com/hasanhazirbulan/build-until-hired-ai-engineering): dataset profiling, data contracts, vector search and a [dataset management API](https://github.com/hasanhazirbulan/dataset-management-api), tested on Python 3.10–3.14.

## Experience & education

- **AI Engineering Intern**, Bluesense AI · 2026: trained a YOLO11n-seg model to segment erythematotelangiectatic rosacea (ETR) on 68 images I collected and annotated (63.0% mask mAP@50 on a held-out validation set), and co-wrote the team's [research review](https://github.com/hasanhazirbulan/Rosacea) of deep learning methods for rosacea classification
- **iOS Developer Intern**, LIMBIC Apps & Software · 2024: AI-integrated SwiftUI apps
- **Google Game & App Academy Scholar** · 2023–2024
- **B.Sc. Computer Engineering**, İzmir Katip Çelebi University · 2021–2026
- **Erasmus exchange**, West Pomeranian University of Technology, Poland · 2025

Languages: English (B2), German (A2)

## Tech stack

**AI / ML:** Python · PyTorch · scikit-learn · LangGraph · Claude API · Gemini · pgvector · MCP<br/>
**Backend:** FastAPI · Node.js · TypeScript · PostgreSQL · Redis · SQLite · Docker<br/>
**Mobile & web:** SwiftUI · Flutter · React Native · React<br/>
**Practices:** automated tests · GitHub Actions CI · evaluation reports · reproducible demos
