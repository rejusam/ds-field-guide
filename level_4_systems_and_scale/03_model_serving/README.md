# Serving a Model as an API

---

## Research Question

How do we wrap a trained model in a REST API so that other systems can call it reliably?

---

## Data / Model Source

Uses the trained sklearn pipeline from Level 4 Project 01 (NZ Housing Prices), serialised with `joblib`. Any trained sklearn pipeline or other serialised model can be substituted.

---

## Skills Covered

- FastAPI: routing, request validation, response models
- Pydantic: defining typed request and response schemas
- Separating model loading (startup) from prediction (request handling)
- Basic error handling: input validation errors, unexpected model failures
- Docker: containerising the application (Dockerfile walkthrough)
- Testing the API with `requests` or `httpx`
- API versioning convention: `/v1/predict`
- What this architecture does NOT handle (and why that is acceptable for a prototype)

---

## Why This Matters

A model that only runs in a Jupyter notebook is not a product. An API:
1. Decouples the model from the consumer (the caller does not need Python)
2. Enables versioning — you can swap model v1 for v2 without changing the caller
3. Enables monitoring — every request can be logged
4. Enables scaling — the API can be deployed behind a load balancer

**In the NZ health context:** Te Whatu Ora health platform APIs follow REST conventions. An AI model integrated as a REST API can be called from existing clinical information systems without requiring those systems to have ML capabilities.

---

## Prerequisites

Level 1 Project 04 completed (trained pipeline saved with joblib). Basic command line usage.
