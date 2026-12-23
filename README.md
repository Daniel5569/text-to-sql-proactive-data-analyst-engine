# Text-to-SQL Proactive Data Analyst Engine

Ask a business question in plain words, such as "Show revenue by month", and get the numbers from a database through a series of safety checks.

![Web page with a sample question, the fixed SQL query linked to it and the records saved for the answer](docs/screenshot.png)

*The web page is a preview with fixed sample values. Its buttons do not call the API.*

This is a portfolio demonstration with invented data. There is no online demo.

## How it works

1. A program sends a question to the API and gets an immediate "accepted" reply.
2. The question waits in a queue, and a Python service picks it up.
3. The service looks for a known business term and takes the fixed SQL query linked to it.
4. A validator checks the query: read-only, approved tables, limited number of rows.
5. The query runs in a read-only transaction. The result is saved as chart data, with a record of each step.

## Try it

```bash
cp .env.example .env
docker compose up --build
```

Then, in a second terminal:

```bash
curl -X POST http://localhost:3000/api/analysis \
  -H "content-type: application/json" \
  -d '{
    "channel": "slack",
    "organizationSlug": "demo-co",
    "requester": "ops-lead",
    "question": "Show revenue by month for the last quarter",
    "semanticProfile": "saas"
  }'
```

Read the result at `http://localhost:3000/api/analysis/<analysisRequestId>`.

## Built with

Next.js, TypeScript, Python, FastAPI, sqlglot, Redis Streams, PostgreSQL and Docker Compose.

## What works and what doesn't

- Works: two questions. `revenue` is always answered by month, even if you ask for a single quarter. `active customers` is answered by status.
- Any other question is refused, and the reason is saved.
- No AI model is used. Questions are recognised by keyword.
- No Slack connection, no scheduled jobs, no login. "Proactive" describes the goal, not a finished feature.
- The web page is a static walkthrough: its buttons do not call the API.

More: [technical details](docs/DETAILS.md).
