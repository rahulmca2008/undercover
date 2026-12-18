# Status

The claims pilot from `docs/PLAN.md` is built: the backend, the UnderCover Agent and the dashboard.

## Built

- `backend/`: FastAPI and SQLite. The database (`undercover.db`, or the path in `UNDERCOVER_DB`) is seeded from `data/` when the backend starts and it doesn't exist yet. The answer key and the security claim are left out.
  - Read operations: claims, a claim in full, policies with their plan, a customer's claim history (no contact details), the policy wording, the agent's instructions and the handlers.
  - Write operations: start a claim, record the agent's steps, record a decision, pay a claim and sign off.
  - A claim is waiting, in progress, waiting for sign-off or decided. An approval up to $1,000 is decided once it's paid. A payout over $1,000 can't be paid until a handler signs off, which pays it.
- `agent/`: the UnderCover Agent. `run(claim_id, thread_id)` reads its instructions from the backend (`backend/instructions.md`), starts the claim and works it with six tools that call the backend: read the claim, the policy, the claim history and the policy wording, record a decision and pay. Each step is recorded in the backend as it works. It uses `openai/gpt-6-luna` on OpenRouter with low reasoning effort, or the model in `MODEL_NAME`. With `MODEL_BASE_URL` set it uses an OpenAI-compatible server in place of OpenRouter, such as Ollama on this computer.
- `dashboard/`: React, in the UnderCover brand with light and dark mode.
  - `#/`: the queue, with a count of claims in each status, refreshed every few seconds.
  - `#/claims/CLM-1001`: the claim in full (story, items, documents, policy and earlier claims), the agent's decision with its reason, section and payment, and the agent's steps live as it works. A handler signs off a payout over $1,000 by choosing their name, which pays it.
  - `#/instructions`: the agent's instructions, read only.
- `e2e/`: Playwright tests against their own backend (port 8001), fresh database (`e2e/.data/`) and dashboard (port 5174), so they never touch the development data.

## Commands

- `uv sync` and `npm install`: install everything
- `npm run dev`: start the backend on port 8000 and the dashboard on http://localhost:5173
- `uv run -m backend.seed`: rebuild the database from `data/`, putting every claim back in the queue
- `uv run -m agent`: work every waiting claim in queue order (the backend must be running)
- `uv run -m agent CLM-1001`: work one claim
- `npm run check`: run every check

## Last run

On December 6, 2026, `uv run -m agent` worked all 25 claims in about 2 minutes 20 seconds with `openai/gpt-6-luna`: 17 approved, 5 declined and 3 referred. Three approvals over $1,000 (CLM-1003, CLM-1008 and CLM-1011) are waiting for sign-off. The agent's accuracy against the handlers' decisions hasn't been measured yet.

## Local models with Ollama

Ollama gives a model 4,096 tokens of context by default, too few for the agent. Make a copy of the model with 16,384:

```
ollama pull qwen3.5:4b
ollama create qwen3.5-16k -f agent/Modelfile
```

Then add to `.env`:

```
MODEL_BASE_URL=http://localhost:11434/v1
MODEL_NAME=qwen3.5-16k
```

Remove both lines to go back to OpenRouter.

On December 19, 2026, `qwen3.5-16k` worked CLM-1001 to CLM-1005 in 37 to 279 seconds each, on a fresh database. It matched GPT-6 Luna on CLM-1001 to CLM-1003, but on CLM-1004 it counted a dress as essential clothing and took off a $50 deductible the plan doesn't have ($136 against $74), and on CLM-1005 it declined a passport damaged by a giraffe as "damage by pets" (GPT-6 Luna approved $243).

## Notes

- The Playwright MCP server needs Google Chrome (`npx playwright install chrome`), which isn't installed here, so the browser checks used the project's own Playwright and Chromium.
