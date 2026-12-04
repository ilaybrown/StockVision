# StockVision (fork)

> Fork of [NoamAvital8/stocks-prediction-site---Technion](https://github.com/NoamAvital8/stocks-prediction-site---Technion), a Technion team project. The original repository and its authors are credited below. This fork exists to show my part of the work.

StockVision is a stock-prediction web platform. A Flask web app, a prediction worker and PostgreSQL run as three services under Docker Compose. Users browse stocks, see model output and a signal score, read a market news feed, join a forum and chat, and get notifications.

## My contribution

I committed to this repository as [@ilaybrown](https://github.com/ilaybrown) between July and August 2026 (15 commits). The full project is a team effort, and most of the code, including the ML pipeline, forum, chat, notifications and CI/CD, was written by my teammates.

**Landing page and app base (July 2026)**
- Built the first StockVision landing page: Flask app factory, login and registration, SQLAlchemy models, templates and CSS.

**Stock detail pages (July 2026)**
- Added stock detail pages and the watchlist data layer (`stock_service.py`, `stock_detail.html`, dashboard and stocks views).
- Built interactive stock charts (the repository depends on Plotly and yfinance): zoom behaviour, date ticks and labels, indicator display and indicator colour rules.
- Added a mocked model-results section on the stock page, with probabilities that vary per stock, as a placeholder before the real models were wired in.

**Bug reports (July 2026)**
- Added an authenticated bug-report box with its own service, view and styling.

**Market news and navigation (August 2026)**
- Ported the Yahoo Finance market-news logic from the fine-tuning branch: cached, fail-soft headline fetching, HTTPS-only link normalisation, newest-first ordering, and an explicit "unavailable" state instead of fake news.
- Replaced the market overview with a news-only feed and reworked the shared navigation (signed-out links, signed-in hamburger menu).
- Fixed an intermittent natural-key collision on rapid bug-report submissions by assigning per-user monotonic timestamps.
- Added tests for navigation, news normalisation and ordering, and template layout.

**Strict image-classifier upload API (August 2026)**
- Built a classifier upload endpoint with strict validation: multipart field name, declared MIME type (PNG/JPEG only) and real byte decoding with Pillow, so disguised text files, GIFs posing as PNGs and empty uploads are rejected. Added size and dimension limits and process-local success/failure counters.
- Wrote the matching tests (`tests/test_classifier_api.py`) for the valid and invalid cases.
- Later fixed classifier image validation and database-outage handling, with tests for error handling and the notification dispatcher, and updated the test report and plan.

Across my commits: roughly 96 files touched, about 6,100 lines added and 470 removed.

## Tech stack

Python 3.11, Flask (Flask-Login, Flask-SQLAlchemy, Flask-WTF, Flask-Limiter), PostgreSQL, Docker Compose, pandas, yfinance, Plotly, Pillow, pytest. The ML pipeline in the repository uses scikit-learn, XGBoost and PyTorch (LSTM, GRU, CNN, MLP models). Deployment targets Hetzner and Azure; CI runs on GitHub Actions.

## Credits

Original project by the StockVision team at the Technion: [NoamAvital8](https://github.com/NoamAvital8) (repository owner), GalPinto7 and other teammates. Original repository: https://github.com/NoamAvital8/stocks-prediction-site---Technion

The original README is kept in the repository as [README_ORIGINAL.md](README_ORIGINAL.md). See it for setup, testing and deployment instructions.
