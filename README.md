# CampusConnect ML Service

![CI](https://github.com/Lipika2007/ml-service/actions/workflows/ci.yml/badge.svg)

FastAPI + scikit-learn placement prediction microservice for CampusConnect.

## Local Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
python train.py
pytest
uvicorn main:app --reload --port 8000
```
