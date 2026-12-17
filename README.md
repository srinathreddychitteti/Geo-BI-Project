# 🗺️ Geo-Spatial Business Intelligence Chatbot

[![CI](https://github.com/srinathreddychitteti/Geo-BI-Project/actions/workflows/ci.yml/badge.svg)](https://github.com/srinathreddychitteti/Geo-BI-Project/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A Streamlit app that writes a short market analysis for any **location** and **business type**. It looks up real businesses in OpenStreetMap and asks a Hugging Face LLM to summarise the competitive landscape.

> *"cafe" in "Banjara Hills, Hyderabad"* → a list of nearby cafés plus an AI-written summary, market-density comment and strategic recommendation.

## ✨ Features

- **Live data:** geocodes the location with Nominatim, then fetches matching `amenity`, `shop` and `craft` places within 1.5 km from the Overpass API.
- **AI analysis:** a LangChain pipeline sends the results to a Hugging Face chat model (Mixtral-8x7B-Instruct by default, configurable).
- **Clear errors:** unknown locations, empty results and network or model failures are shown in the UI instead of crashing.
- **Tested:** unit tests mock every network call, so they run offline in CI.

## 🚀 Quick start

```bash
git clone https://github.com/srinathreddychitteti/Geo-BI-Project.git
cd Geo-BI-Project
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # Windows: copy .env.example .env
```

Add your free [Hugging Face token](https://huggingface.co/settings/tokens) to `.env`, then run:

```bash
streamlit run src/app.py
```

## ⚙️ Configuration

| Variable | Required | Description |
|---|---|---|
| `HUGGINGFACEHUB_API_TOKEN` | Yes | Hugging Face access token |
| `HF_MODEL_ID` | No | Chat model to use (default `mistralai/Mixtral-8x7B-Instruct-v0.1`) |

The search radius, API endpoints and timeouts are in [`src/config.py`](src/config.py).

## 🏗️ Project structure

```
Geo-BI-Project/
├── src/
│   ├── app.py              # Streamlit UI
│   ├── chatbot.py          # LangChain prompt + Hugging Face LLM
│   ├── locationFetcher.py  # Nominatim geocoding + Overpass queries
│   └── config.py           # Endpoints, radius, timeouts
├── tests/                  # pytest unit tests (network calls mocked)
├── requirements.txt
└── requirements-dev.txt    # adds pytest and pytest-mock
```

## 🧪 Running the tests

```bash
pip install -r requirements-dev.txt
python -m pytest
```

## 🔄 How it works

1. **Geocode:** Nominatim turns the location text into latitude and longitude.
2. **Fetch:** an Overpass query finds named places whose `amenity`, `shop` or `craft` tag matches the business type.
3. **Analyse:** the names and types go into a prompt asking for a summary, market landscape and conclusion. The LLM's markdown answer is shown in the app.

## 📄 License

[MIT](LICENSE) © Srinath Reddy Chitteti. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
