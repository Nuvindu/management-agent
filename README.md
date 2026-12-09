# HHM Consulting: The Practice Management agent

The Practice Management agent as a service that WSO2 Agent Manager can build and deploy. It works for Helena Voss, the Managing Partner, and answers from HHM Consulting's context engine, which it reaches over MCP with the engine's URL and API key.

```text
caller ──POST /chat──▶ agent ──model──▶ Anthropic or OpenAI, or an Agent Manager LLM provider
                         │
                         └──MCP, X-API-Key──▶ context engine: get_context
```

| Capability | What it does |
| --- | --- |
| The engine's tools over MCP | Loaded from `CONTEXT_ENGINE_MCP_URL` with `CONTEXT_ENGINE_API_KEY` sent as `X-API-Key`. The model decides what to search, how often, and when it has enough. |
| Claude or OpenAI | The model is reached with `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`, or through an Agent Manager LLM provider. On Claude Opus 5.5 and the other models that accept it, a turn a safety classifier declines is answered by another model (the API's server-side fallback) instead of coming back empty. |
| Today's date in the prompt | The engine isn't told today's date, so the model names every date in full before it searches. |
| Session memory (LangGraph checkpointer) | A follow-up on the same `session_id` sees the answers before it. |
| Reconnects to the engine | An engine that can't be reached at startup is tried again on the next chat, rather than crash-looping the pod. `/health` says whether it's connected and why not. |
| `AGENT_VERSION` echoed in `/health` and every chat response | Makes a promotion or rollback visible from the outside. |

Through the API Platform gateway, the engine answers every key holder as its read-only API caller, so the agent reads every source with `console-user` among its audiences. The Practice Management agent reads all five sources anyway; see [../agents/README.md](../agents/README.md#an-engine-behind-the-api-platform-gateway-with-an-api-key).

## Configuration

All configuration is environment variables. The engine's URL and key, and a model key, are required.

| Variable | Default | Purpose |
| --- | --- | --- |
| `CONTEXT_ENGINE_MCP_URL` | — | The engine's MCP endpoint, such as `https://admin.apps.52-2-192-76.nip.io/v1/mcp` |
| `CONTEXT_ENGINE_API_KEY` | — | The engine's API key, sent as `X-API-Key` |
| `ANTHROPIC_API_KEY` | — | Reaches Claude directly. It wins when `OPENAI_API_KEY` is set too. |
| `OPENAI_API_KEY` | — | Reaches OpenAI directly. One of the two keys is required unless `USE_LLM_PROVIDER=true`. |
| `LLM_MODEL` | `claude-opus-5-5` with `ANTHROPIC_API_KEY`, `gpt-5-mini` with `OPENAI_API_KEY` | The model, one the key's provider serves, such as `claude-sonnet-5-5`. It must support tool calls. |
| `USE_LLM_PROVIDER` | `false` | Route through an Agent Manager LLM Service Provider |
| `LLM_PROVIDER_URL` / `LLM_PROVIDER_KEY` | — | Injected by Agent Manager; required when `USE_LLM_PROVIDER=true` |
| `ADDITIONAL_GUIDANCE` | *(empty)* | Extra prompt text appended verbatim |
| `AGENT_VERSION` | `dev` | Echoed in `/health` and chat responses |
| `AGENT_PORT` | `8000` | The port to serve on, for a local run beside something already on 8000. Not `PORT`: Agent Manager's run image sets that to 8080 |

When the engine is attached to the agent as an Agent Manager MCP proxy, set its **Environment Variable Names** to `CONTEXT_ENGINE_MCP_URL` and `CONTEXT_ENGINE_API_KEY`. Agent Manager then writes them per environment, and the agent never holds the engine's own key.

## Run it locally

Needs Python 3.11 or later. From the `hhm-consulting` folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

export CONTEXT_ENGINE_MCP_URL=https://admin.apps.52-2-192-76.nip.io/v1/mcp
export CONTEXT_ENGINE_API_KEY=<the engine's API key>
export ANTHROPIC_API_KEY=<key>     # or OPENAI_API_KEY=<key>
python main.py
```

Without an engine, [../hr-chat/fake_engine.py](../hr-chat/fake_engine.py) stands in for one, with a few facts of the story dataset: run it, then point the agent at `http://127.0.0.1:8765/v1/mcp` with the key `dev-key`.

Then:

```bash
curl -s localhost:8000/health

curl -s localhost:8000/chat -H 'Content-Type: application/json' -d '{
  "session_id": "demo-1",
  "message": "How much did clients pay us in November 2026?"
}'
```

Reuse the same `session_id` to continue a conversation. Leave it out and each request starts its own.

| Status | When |
| --- | --- |
| `200` | The answer, in `response` |
| `503` | The engine can't be reached or refused the key; `detail` says which. The next chat tries again. |
| `500` | The model failed, such as on a wrong key or the provider's rate limit; the log has the cause |

## Ask it from a terminal

`cli.py` runs the same agent without the web server, set up by the same environment variables. From the `practice-management-agent` folder:

```bash
python cli.py "How much did clients pay us in November 2026?"   # one question
python cli.py                                                   # chat
```

With a question, it prints the answer and stops. Each search shows on stderr as it runs, as `↳ get_context: ...`, so stdout holds only the answer. It exits with 1 when it can't reach the engine or the model fails.

A chat keeps one conversation, so a follow-up sees the answers before it:

```text
you › How much did clients pay us in November 2026?
  ↳ get_context: Which clients paid HHM Consulting in November 2026, and how much?

agent › Clients paid 30,500.00 in November 2026, across four payments. ...

you › Which consultants look after those clients?
  ↳ get_context: Which consultants look after Pellow Outdoor Gear, Corbel Furniture, Mosswood Hotels and Tallow Print Co.?

agent › ...
```

| Command | What it does |
| --- | --- |
| `/new` | Starts a new conversation |
| `/exit` | Leaves (or Ctrl-D) |

## Questions to ask

The Practice Management agent's questions in [../AGENTS.md](../AGENTS.md) have known answers:

- I need a consultant on a client call on Tuesday, December 1, 2026, at 11:15. Who's free?
- How much did clients pay us in November 2026?
- What client milestones do we have between November 28 and December 7, 2026?
- A new prospect wants an operations intro call on the afternoon of Tuesday, December 1, 2026. Who can take it, and when?

## Layout

```text
agent.py          LLM binding, system prompt, the engine's MCP tools, checkpointer
app.py            FastAPI app: /chat and /health
cli.py            The same agent from a terminal: one question, or a chat
config.py         Environment configuration
main.py           Entrypoint (python main.py), the Agent Manager build's run command
requirements.txt  The versions it's tested with
```
