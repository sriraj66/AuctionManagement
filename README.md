# Auction Management

A web app for running player auctions for sports leagues, with live bid updates.

## Features
- Auctions for cricket, football, kabaddi, hockey, volleyball and shuttlecock
- Teams, player categories with base prices and limits
- Player entry, spreadsheet upload and a shareable player form
- Live bidding and dashboard updates over WebSockets

## Tech stack
Django, Django Channels, Redis, Daphne, SQLite

## Run locally
Redis must be running on `127.0.0.1:6379`.

```bash
git clone https://github.com/sriraj66/AuctionManagement.git
cd AuctionManagement
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
daphne backend.asgi:application
```
