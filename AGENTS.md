# Project: DL Virtual Lab

## Structure
- /frontend: static HTML/CSS/JS (owned by Shreyansh, DO NOT EDIT)
- /backend: Python FastAPI + PyTorch (this is your work area)

## Backend rules
- Python 3.11, FastAPI, PyTorch, uvicorn. Keep dependencies minimal.
- Follow the API contract in README.md exactly. Do not rename fields.
- Small modules: one file per experiment in backend/experiments/, each
  exposing build_model(config) and train(config, on_epoch).
- Stream per-epoch {epoch, loss, accuracy} over WebSocket.
- Validate inputs (learning rate range, epochs limit, batch size) and
  return {error: "..."} instead of crashing.
- Add a pytest test for every endpoint.
- Simple readable code with short comments.

## Workflow
- Make small changes. One task per branch.
- Run the tests before finishing and report the results.
- Never edit /frontend or the API contract without asking.
