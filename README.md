# 🧠 Deep Learning Virtual Lab

**Backend field guide** · Gowtham’s branch

What happens between a student pressing **Train** and a loss curve appearing on screen? Follow one run through the planned FastAPI and PyTorch backend, then try reading the result yourself.

[Trace a run](#trace-a-run) · [Try the challenge](#read-the-curves) · [Look up an endpoint](#api-contract) · [Work on the backend](#backend-workbench)

> **Lab status** · The static frontend preview and shared API contract are ready. Backend implementation starts here. Open [the lab page](frontend/index.html) in a local browser to explore the layout.

## Trace a run

```mermaid
sequenceDiagram
    actor Student
    participant Lab as Browser lab
    participant API as FastAPI
    participant Model as PyTorch experiment
    Student->>Lab: Choose settings and press Train
    Lab->>API: POST /train
    API-->>Lab: run_id
    Lab->>API: Connect to /ws/train/{run_id}
    loop Each epoch
        Model-->>API: on_epoch with metrics
        API-->>Lab: epoch, loss, accuracy
    end
    API-->>Lab: done and confusion_matrix
```

<details>
<summary><b>① Start the experiment</b> · What connects the charts to the right run?</summary>

The browser submits the experiment settings to `POST /train`. The response supplies a `run_id`. The browser uses that value in the WebSocket path, so each chart can follow its own run.

</details>

<details>
<summary><b>② Watch an epoch arrive</b> · Which values become points on the charts?</summary>

An epoch message might look like this:

```json
{"epoch": 3, "loss": 0.42, "accuracy": 0.86}
```

For this example, the browser plots loss and accuracy as separate points at epoch 3. After the final epoch, the completion message supplies the confusion matrix.

</details>

<details>
<summary><b>③ Interrupt the run</b> · What does the Stop button send?</summary>

The browser sends `POST /stop/{run_id}` using the ID from the training response. The shared contract specifies the request and leaves the success response open.

</details>

## Read the curves

**Quick challenge.** Two epochs give the following results. Can loss fall while accuracy stays the same?

| Epoch | Loss | Accuracy |
| ---: | ---: | ---: |
| 4 | 0.42 | 86% |
| 5 | 0.37 | 86% |

<details>
<summary>Reveal the answer</summary>

**Yes.** Imagine the correct digit is 7. Its predicted probability rises from 0.60 to 0.75, and it is the highest-scoring digit both times. The prediction counts as correct in both epochs, but its cross-entropy loss falls because the model assigns more probability to the correct answer.

</details>

## Backend workbench

| Work area | Owner | Where to look |
| --- | --- | --- |
| Training, prediction and metric streaming | Gowtham | [backend/](backend/) on `gowtham/backend` |
| Controls, charts and student reports | Shreyansh | [frontend/](frontend/) on `shreyansh/frontend` |
| Shared interfaces and contribution rules | Both contributors | [API contract](#api-contract) and [AGENTS.md](AGENTS.md) |

**Planned stack** · Python 3.11 · FastAPI · PyTorch · uvicorn · pytest

Each experiment will live in its own module under `backend/experiments/`. Use `build_model(config)` to construct the model and `train(config, on_epoch)` to run training and publish metrics. The six planned experiments are Perceptron, MLP on MNIST, CNN, LSTM, Autoencoder and Transfer learning.

Start each backend task on its own branch. Validate training settings at the API boundary, cover each endpoint with pytest, and report the test results. Coordinate changes to the shared contract with Shreyansh before either side depends on them.


## API contract

The frontend mock in `api.js` and the backend service share the following message shapes. Braces below list JSON object fields.

| Endpoint | Request | Response |
| --- | --- | --- |
| `POST /train` | `{experiment, dataset, lr, epochs, batch_size, layers, activation, optimizer}` | `{run_id}` |
| `WebSocket /ws/train/{run_id}` | Connect using the returned `run_id`. | One `{epoch, loss, accuracy}` message per epoch, then a final `{done: true, confusion_matrix}` on completion. |
| `POST /stop/{run_id}` | Use the active run's `run_id` in the path. | Requests a stop. The contract leaves the success response unspecified. |
| `POST /predict` | `{image}` | `{probabilities}`, where `probabilities` is an array of 10 numbers. |

Errors use the JSON shape `{"error": "readable message"}`.
