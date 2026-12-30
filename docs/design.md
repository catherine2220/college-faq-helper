# Design

## Flow

1. The browser sends the question to our Flask server.
2. The server checks that the question is not empty and not longer than 300 characters.
3. The server finds the best FAQ section by matching words.
4. No section found: reply "I do not know. Please contact the office." The AI is not called.
5. Section found: ask the AI to answer using only that section.
6. AI not available: show the FAQ heading and original FAQ text.

## Files

| File | One job |
|------|---------|
| app.py | Web routes: page, API, health |
| service.py | Coordinates the question-answering process |
| faq.py | Reads the FAQ and finds a section |
| ai.py | Calls the AI model |
| limiter.py | Limits AI calls per minute |
| data/faq.md | The approved FAQ text |
| templates/index.html | The question and answer page |
| static/style.css | Colours and layout |
| tests/ | Automatic tests |

## Routes

| Route | Method | Gives |
|-------|--------|-------|
| / | GET, POST | The web page |
| /api/ask | POST | JSON: answer, source, mode |
| /health | GET | JSON: status ok |

## Decisions

- Flask: small and easy to explain.
- Word matching, not a vector database: enough for a small FAQ.
- Key kept in an environment variable on the server.
- No database: the app stores no student data.
- AI receives only the matched FAQ section.
- If AI fails, the original FAQ text is shown.
- /health always returns JSON: {"status": "ok"}.

## Build Route

Python and Flask (existing project).

## Approval

Approved by: Pending teacher approval
Date: Pending