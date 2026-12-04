# StockVision - Financial Analytics & ML Prediction Platform

> A team project at the Technion. This repository is my copy of the team's work: [NoamAvital8/stocks-prediction-site---Technion](https://github.com/NoamAvital8/stocks-prediction-site---Technion).

## Overview

StockVision is a stock-prediction web platform. A Flask web app, a prediction worker and PostgreSQL run as three services under Docker Compose. Users browse stocks, see model output and a signal score, read a market news feed, join a forum and chat, and get notifications.

## Key Features

- Stock pages with interactive Plotly charts and technical indicators
- ML prediction pipeline (scikit-learn, XGBoost, PyTorch LSTM/GRU/CNN/MLP) with a per-stock signal score
- Market news feed from Yahoo Finance
- Accounts, watchlists, price-rule notifications, forum and private chat
- Three-service Docker architecture with readiness endpoints and GitHub Actions CI

## My Contributions

- **Landing page and app base:** first StockVision landing page, with Flask app factory, login and registration, SQLAlchemy models, templates and CSS.
- **Stock detail pages and charts:** stock detail pages and the watchlist data layer, plus interactive charts with zoom, date ticks, indicator display and indicator colour rules.
- **Market news and navigation:** Yahoo Finance news feed with caching, fail-soft fetching, HTTPS-only links, newest-first ordering and an explicit "unavailable" state. Reworked the shared navigation.
- **Bug-report feature:** authenticated bug-report box with its own service, view and styling, and a fix for key collisions on rapid submissions.
- **Secure image upload API:** an upload endpoint with strict validation: multipart field name, declared MIME type (PNG/JPEG only), real byte decoding with Pillow, and size and dimension limits. It rejects disguised text files, GIFs posing as PNGs and empty uploads, and keeps success/failure counters. Covered by `tests/test_classifier_api.py`.
- **Testing and error handling:** tests for navigation, news normalisation, templates, error handling and the notification dispatcher; fixes for upload validation and database-outage handling; updates to the test report and plan.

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
