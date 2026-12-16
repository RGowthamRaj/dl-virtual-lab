# Deep Learning Virtual Lab

A browser-based lab for college students to explore deep learning experiments. The current version previews the responsive layout with MLP on MNIST selected.

## Run locally

Open `frontend/index.html` in a browser. The layout runs directly from disk without a server or build step.

## Project structure

- `frontend/` contains the lab pages.
- `backend/` is reserved for the training and prediction service.
- `AGENTS.md` records project conventions for contributors.

## API contract

The frontend mock in `api.js` and the backend service share the following message shapes. Braces below list JSON object fields.

| Endpoint | Request | Response |
| --- | --- | --- |
| `POST /train` | `{experiment, dataset, lr, epochs, batch_size, layers, activation, optimizer}` | `{run_id}` |
| `WebSocket /ws/train/{run_id}` | Connect using the returned `run_id`. | One `{epoch, loss, accuracy}` message per epoch, then a final `{done: true, confusion_matrix}` on completion. |
| `POST /stop/{run_id}` | Use the active run's `run_id` in the path. | Requests a stop. The contract leaves the success response unspecified. |
| `POST /predict` | `{image}` | `{probabilities}`, where `probabilities` is an array of 10 numbers. |

Errors use the JSON shape `{"error": "readable message"}`.
