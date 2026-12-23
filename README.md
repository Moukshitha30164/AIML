# Mental Health Chat Analyzer

A small browser-based UI prototype for a mental-health chat analyzer. The current repository contains an HTML interface, CSS styling, and a JavaScript placeholder for future analysis logic.

## Current implementation

- Text area for entering a message.
- Analyze button and result area.
- Basic client-side validation for an empty message.
- Placeholder output indicating where sentiment/analysis results would appear.

## Important status note

The current `app.js` explicitly describes the ML logic as a placeholder. The interface does **not** currently run a trained machine-learning model or provide clinical/mental-health assessment. Treat this as a UI prototype, not a diagnostic tool.

## Run locally

No build step is required for the current static prototype.

1. Clone this repository.
2. Open `index.html` in a modern browser.
3. Enter sample text and select **Analyze** to see the placeholder response.

## Tech used

- HTML
- CSS
- JavaScript

## Repository contents

- `index.html` — page structure and embedded styling.
- `style.css` — stylesheet.
- `app.js` — UI event handler and placeholder analysis response.
- Project documents — supporting project format and base-paper documents.

## Future improvements

- Connect a clearly documented NLP/sentiment model.
- Add tests and input handling.
- Explain model limitations and privacy considerations.
- Separate UI, inference, and data-handling layers.

---
*Academic prototype; not intended for medical advice or diagnosis.*
