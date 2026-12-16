# Project conventions

- Keep the frontend in plain HTML, CSS and JavaScript, with one HTML file per page and no build step.
- Keep experiment-specific settings in a single configuration object. Reuse the layout across experiments.
- Use CSS variables for colors and spacing. Preserve the desktop sidebar and mobile experiment dropdown.
- When implementing training, load Chart.js from a CDN and route backend calls through `frontend/api.js`. Match mock responses to the real API contract.
- Implement interaction and backend features only when requested. The current milestone is the static layout.
