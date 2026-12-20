---
title: "Agno team human-in-the-loop over a REST API"
description: "How a paused Agno team run reaches your app over HTTP, how to approve a member agent's tool call, and what a failed commit tells you about what ran."
date: 2026-12-20
---

An Agno team in a script handles a paused tool call in the same process: the run stops, you read the pending call, set `confirmed`, and continue. Once that team sits behind an API, the pause has to come back to your app as data, the decision has to come back as a request, and a person may be minutes or hours away. Every answer the API gives along the way has to be exact about what has already happened, because some of those calls send email or change records.

This post walks through that flow in [HiveGate](https://github.com/hivegate-ai/hivegate), the MIT-licensed FastAPI service we maintain on top of [Agno](https://github.com/agno-agi/agno). It covers the team routes as of v0.5.1 (released 2026-12-14), plus two fixes in `main` that aren't released yet. Most of this work came from one contributor, @rajshadow, over the last three weeks.

## Where a member's paused call lives

The Agno detail first, because everything else follows from it.

When a member agent calls a tool marked `requires_confirmation`, Agno pauses the member, and the team run pauses with it. The member's pending call is not in the team run's own `tools`. Agno copies it onto the team run's `requirements`. Code that only looks at `tools` sees a paused run with nothing to decide.

HiveGate's team routes read both. A paused team run lists the team's own calls and then each member call it is waiting on, in one `tools` array, so a JSON client doesn't need to know which agent made the call. Before v0.5.0, a team commit only applied decisions to the team's own calls. An approved member call never ran, and the route still answered `200` with `completed` (issue #279, fixed by @rajshadow in #280).

## Step 1: run the team until it pauses

A team run, from the [Teams API docs](/docs/api-teams/):

```sh
curl -X POST http://localhost:8000/v2/teams/support-team/runs \
  -H "X-API-Key: $HIVEGATE_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "A customer reports they cannot log in after changing their email address",
    "stream": false,
    "user_id": "user-42",
    "session_id": "team-sess-001"
  }'
```

If a member reaches a gated tool, the response has `status: "PAUSED"`, a `run_id`, and the calls it is waiting on (trimmed):

```json
{
  "team_id": "support-team",
  "session_id": "team-sess-001",
  "status": "PAUSED",
  "run_id": "run-team-abc",
  "tools": [
    {
      "tool_call_id": "tc-002",
      "tool_name": "send_email",
      "requires_confirmation": true,
      "tool_args": {"to": ["customer@acme.example"], "subject": "Confirm your new email address"},
      "result": null
    }
  ]
}
```

Nothing has been sent yet. Use `"stream": false` for this flow: the JSON response is where the member's pending calls are listed for you to decide.

Each pending call is also registered in the approvals inbox, with `job_id` set to `run_id:tool_call_id`, so `GET /v2/approvals` lists it next to the supervisor's pending worker calls:

```sh
curl http://localhost:8000/v2/approvals \
  -H "X-API-Key: $HIVEGATE_KEY"
```

That's useful for a review screen or a notification plugin (webhook, Slack, Telegram, Discord and WhatsApp are built in). For a team run, the commit below is what resumes it.

## Step 2: commit the decision

The decision goes to `POST /v2/teams/{team_id}/runs/commit`, with the `run_id`, the same `user_id` and `session_id`, and one entry per decided call:

```sh
curl -X POST http://localhost:8000/v2/teams/support-team/runs/commit \
  -H "X-API-Key: $HIVEGATE_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "run_id": "run-team-abc",
    "stream": false,
    "user_id": "user-42",
    "session_id": "team-sess-001",
    "updated_tools": [
      {"tool_call_id": "tc-002", "confirmed": true}
    ]
  }'
```

An entry can also carry `tool_args` (the edited arguments, as a full set) and a `confirmation_note`. Those, plus `confirmed`, are the only fields HiveGate applies. To decline, send `"confirmed": false`, ideally with a note. Since v0.5.0 a declined call doesn't end the run: Agno skips it, tells the model it was declined, with your note, and the model replies. That reply is a model call, so it is metered like any other.

The commit checks a few things before anything runs:

| Answer | When | What to do |
|---|---|---|
| `200`, `status: "completed"` | The team finished | Show `content` |
| `200`, `status: "PAUSED"` | A call was left undecided, or a member asked for another one | Decide the calls in `tools` and commit again with the same `run_id` |
| `403` | Different API key, `user_id`, `session_id` or team from the run's own chat | Nothing changed; the run is still paused for the right caller |
| `422` | A decision names a call the run isn't waiting on, or has no `tool_call_id` | Nothing ran; fix the ids and commit again (#284) |
| `410` | The paused run is gone (restart, another replica, or already finished) | Ask the team again |
| `502` | The model call after your decisions failed | Read `tools`: some approved calls may already have run |

Entries without a decision don't count toward the `422` check. HiveGate's own team CLI sends back the whole pause, finished calls included, and that has to keep working.

## When the commit fails, say what ran

The last row is the one v0.5.1 changed, and it matters most for writes.

On a commit, Agno runs the approved calls first and calls the model afterwards. If the model call then fails, on a provider outage, a revoked key or a refusal, the email may already be sent. An answer that only says "error" leaves your app guessing, and the obvious reaction, retrying, can send it twice.

Since v0.5.1 (#299, @rajshadow), a failed team commit answers `502` with the outcome of every decided call, the team's own and its members', in the same shape an agent commit already used:

```json
{
  "status": "error",
  "error": "Model provider failed for gemini-3-flash-preview; check GOOGLE_API_KEY, provider credits, and model availability.",
  "detail": "Model provider failed for gemini-3-flash-preview; check GOOGLE_API_KEY, provider credits, and model availability.",
  "error_code": "model_provider_error",
  "tools": [
    {"tool_call_id": "tc-002", "tool_name": "send_email", "outcome": "ran"}
  ]
}
```

`outcome` is `ran`, `failed` or `declined`. The provider's own exception text never comes back, only which key and model to check. A provider error that Agno raises during a team commit used to be a bare `500`; it now gets this `502` too.

The paused run is dropped after a failed commit, so a retry with the same `run_id` gets `410`. That's deliberate. Agno leaves a continued run's tool results out of its stored messages, so a retried continue would hand the model a call with no result. Show the user what ran, and start a new run for anything that still needs doing.

Two more cases are fixed in `main` and will ship in the next release:

- **#306 (closes #301):** when Agno reports the team run as finished but an approved member call has no result, because the member agent raised while the team continued, the commit now answers `502` with that call marked `failed`. It used to answer `200 completed`, as if the action had happened.
- **PR #309 (open, closes #308):** when a member's *model* fails after its approved tool ran, the team could still finish, and the commit said `200 completed`. With the fix it's a `502` with the call marked `ran`.

Both come from @rajshadow too, each with a test that returned `200` before the fix.

## A client that handles every answer

A minimal backend helper in Python, with the review step left to your UI:

```python
import httpx

BASE = "http://localhost:8000/v2/teams/support-team"
HEADERS = {"X-API-Key": HIVEGATE_KEY}

def run_team(message: str, user_id: str, session_id: str) -> dict:
    body = {"message": message, "stream": False, "user_id": user_id, "session_id": session_id}
    return httpx.post(f"{BASE}/runs", headers=HEADERS, json=body, timeout=120).json()

def commit(paused: dict, user_id: str, decisions: list[dict]) -> dict:
    """decisions: one {"tool_call_id", "confirmed", optional "tool_args", "confirmation_note"} per call."""
    body = {
        "run_id": paused["run_id"],
        "stream": False,
        "user_id": user_id,
        "session_id": paused["session_id"],
        "updated_tools": decisions,
    }
    response = httpx.post(f"{BASE}/runs/commit", headers=HEADERS, json=body, timeout=120)
    if response.status_code == 502:
        ran = [t["tool_name"] for t in response.json().get("tools", []) if t["outcome"] == "ran"]
        raise RuntimeError(f"The team failed after running: {ran or 'nothing'}. Don't retry those.")
    if response.status_code == 410:
        raise RuntimeError("The paused run is gone; ask the team again.")
    response.raise_for_status()  # 403 and 422 leave the run paused: fix the request, not the decision
    return response.json()

reply = run_team("Move Jordan's account to the new email and tell them.", "user-42", "team-sess-001")
while reply["status"] == "PAUSED":
    pending = [t for t in reply["tools"] if t.get("requires_confirmation") and t.get("result") is None]
    reply = commit(reply, "user-42", review_in_ui(pending))  # your code: approve/edit/decline per call
print(reply["content"])
```

The `while` loop is there because a team can pause more than once: a second member may reach its own gated tool after the first one is approved.

## Approval is only as good as the list of gated tools

v0.5.1's other fix is a reminder that the commit flow above only protects the calls that pause.

HiveGate's Claude Code toolkit has two tools, `run_claude_code` and `run_claude_code_streaming`. Both start the same Claude Code CLI with the same prompt and workspace. Only the first was on the toolkit's approval list, so a worker whose model was steered by text it had read could run Claude Code through the streaming tool without anyone being asked. @Vancir reported it (#298), the first security report to HiveGate from outside the project. The fix (#302) gates both tools.

The more useful part is the test that came with it. It checks the functions Agno actually builds from the toolkit, not the list in the constructor, so a tool added later fails the test until it is gated:

```python
def test_every_tool_needs_approval(self) -> None:
    functions = {**self.toolkit.functions, **self.toolkit.async_functions}
    assert set(functions) >= {"run_claude_code", "run_claude_code_streaming"}
    ungated = sorted(name for name, function in functions.items() if not function.requires_confirmation)
    assert ungated == []
```

If you write your own Agno toolkits with `requires_confirmation_tools=[...]`, the same four lines work for any toolkit whose tools all write. For a mixed toolkit, assert the exact set of ungated read tools instead of an empty list, so a new tool has to be classified by someone before the test passes.

## Limits to know

- **Paused runs live in process memory.** A restart, or a commit that lands on another replica, gets `410`. Run a single replica, or route each session to the same instance, when you use approvals.
- **MCP tools have no approval gate yet.** It's on the [roadmap](https://github.com/hivegate-ai/hivegate/issues/72). Don't give a team an MCP tool that writes if a person has to approve it.
- **HiveGate records the API key that committed, not the person.** If you need the reviewer's identity for an audit, store it in your own database before the commit, or put it in `confirmation_note`, which is saved with the tool execution.

## When you don't need this

If your teams are Python in your repo and one app of your own calls them, Agno's AgentOS serves teams over HTTP and has its own human-in-the-loop support, from the Agno team. Start there. HiveGate is for the narrower case where the team acts *for your users*: their own Google or Microsoft tokens, stored and refreshed on the server, approvals bound to the chat that started the run, and every model call metered per user.

- The full flow for a single agent, with editing arguments and the audit trail: [Human approval before risky agent tool calls](/blog/human-approval-agent-tool-calls/)
- The other errors a HiveGate client should handle: [AI agent REST API errors](/blog/ai-agent-rest-api-errors/)
- Team and approvals endpoints: [Teams API](/docs/api-teams/) and [Approvals API](/docs/api-approvals/)
- Release notes: [v0.5.1](https://github.com/hivegate-ai/hivegate/releases/tag/v0.5.1). Upgrade with `uv tool upgrade hivegate-ai`, then `hivegate migrate`.

If this helped, star the repo: ⭐ [github.com/hivegate-ai/hivegate](https://github.com/hivegate-ai/hivegate)
