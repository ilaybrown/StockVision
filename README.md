# StockVision - Financial Analytics & ML Prediction Platform

[![CI](https://github.com/ilaybrown/StockVision/actions/workflows/ci.yml/badge.svg)](https://github.com/ilaybrown/StockVision/actions/workflows/ci.yml)

> A team project at the Technion. This repository is my copy of the team's work: [NoamAvital8/stocks-prediction-site---Technion](https://github.com/NoamAvital8/stocks-prediction-site---Technion).

## Overview

StockVision is a stock-prediction web platform. A Flask web app, a prediction worker and PostgreSQL run as three services under Docker Compose. Users browse stocks, see model output and a signal score, read a market news feed, join a forum and chat, and get notifications.

## Technologies

Python · Flask · PostgreSQL · SQLAlchemy · Docker · Plotly · Pandas · scikit-learn · PyTorch · XGBoost · pytest · GitHub Actions

## Key Features

- Stock pages with interactive Plotly charts and technical indicators
- ML prediction pipeline (scikit-learn, XGBoost, PyTorch LSTM/GRU/CNN/MLP) with a per-stock signal score
- Market news feed from Yahoo Finance
- Accounts, watchlists, price-rule notifications, forum and private chat
- Three-service Docker architecture with readiness endpoints and GitHub Actions CI

## My Contributions

- Developed the initial Flask application, authentication flow, and SQLAlchemy data models.
- Built stock detail pages, watchlist services, and interactive financial charts using Plotly ([stock_service.py](stockvision_landing/web/website/services/stock_service.py)).
- Integrated a resilient Yahoo Finance news service with caching, data normalization, and failure recovery ([market_content_service.py](stockvision_landing/web/website/services/market_content_service.py)).
- Implemented authenticated bug reporting and resolved timestamp-based key collisions.
- Developed a secure image-upload API with MIME verification, file decoding, and size constraints ([classifier_service.py](stockvision_landing/web/website/services/classifier_service.py), [tests](tests/test_classifier_api.py)).
- Added automated tests and improved database-outage handling and API reliability.

I committed as [@ilaybrown](https://github.com/ilaybrown) in July and August 2026.

## System Architecture

| Service | Responsibility |
|---|---|
| `web` | HTTP UI/API, authentication, forum, private chat, notification dispatcher (port 5000) |
| `prediction-worker` | Live market refresh, model scoring, price-rule and BUY-transition evaluation |
| `database` (PostgreSQL 17) | Accounts, symbols, forum, conversations, rules, outbox |

```mermaid
flowchart LR
    B[Browser / PWA] --> W[web :5000]
    W <--> D[(PostgreSQL)]
    P[prediction-worker] --> D
    P -. read-only prediction snapshot .-> W
```

Details: [stockvision_landing/README.md](stockvision_landing/README.md).

## Testing & Results

From the team's verification report ([stockvision_landing/docs/TEST_REPORT.md](stockvision_landing/docs/TEST_REPORT.md), 9 October 2026):

- Full regression: **865 passed, 8 skipped, 0 warnings** (873 collected cases).
- A live prediction cycle test downloaded market data, loaded saved models and predicted AAPL and MSFT.
- Feature-to-test map: [tests/TEST_PLAN.md](tests/TEST_PLAN.md).

## Getting Started

1. Copy `stockvision_landing/.env.example` to `stockvision_landing/.env` and set the required secrets.
2. From the repository root run `docker compose up --build`.
3. Open `http://127.0.0.1:5000`.

To run the tests (Python 3.11):

```
python -m pip install -r stockvision_landing/web/requirements.txt
python -m pytest -q
```

More setup and deployment detail is in [README_ORIGINAL.md](README_ORIGINAL.md).

## Team & Credits

Built by the StockVision team at the Technion: [NoamAvital8](https://github.com/NoamAvital8) (repository owner), [GalPinto7](https://github.com/GalPinto7), and [@ilaybrown](https://github.com/ilaybrown). Original repository: https://github.com/NoamAvital8/stocks-prediction-site---Technion

The team's original README is kept as [README_ORIGINAL.md](README_ORIGINAL.md).
