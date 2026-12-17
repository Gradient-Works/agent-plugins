# Running and copying scenarios

```
create_carve_project_scenario
        ↓
send_carve_message  ──►  get_carve_turn (every 30s)  ──►  status: completed
        ▲                                                        │
        └──────────  user revisions / answers  ◄─────────────────┘
```

**1. Create the scenario, then talk through the requirements.** Discuss what the user actually wants before sending anything. Then `send_carve_message` with the requirements.

**2. Poll `get_carve_turn` every 30 seconds.** Continue until the status is `completed`, `failed`, or `interrupted`. Do not send another message while a turn is `in_progress` (it returns 409). Each message needs a fresh UUID `idempotency_key`. If the submission outcome is unknown because of a transport failure, retry with the same key. After a confirmed failed or interrupted turn, use a new key to retry.

**3. Confirm the restated requirements.** The agent restates what it understood. Present that restatement **verbatim**, without paraphrasing or summarizing, and ask whether it looks right and whether to run. If the user has changes, send them back and repeat. If they approve, tell the agent to run.

**4. Handle open questions.** The agent may come back with decisions it cannot make alone. Put those questions to the user, get their answers, and send them back. Do not answer on the user's behalf unless they have told you to decide for them.

**5. Report the outcome.** When `status` is `completed`, `result.message` holds the agent's final reply. When `output_available` is true, results are ready, so offer to pull them via `get_carve_project_scenario_account_sheet`.

### Resuming an existing scenario

Call `get_carve_session` **first**, before sending anything. It returns current status, the requirements gathered so far, and the agent's latest message.

That is only the current state, though. If you need the earlier back-and-forth, call `get_carve_transcript` (defaults to 50 messages, capped at 200); each message carries a `turn_id` so it lines up with `get_carve_turn`. If you need prior results, pull the account sheet.

## Copying and cloning scenarios

Two tools duplicate a scenario for different purposes:

| Tool | Scope | What it copies |
|---|---|---|
| `copy_carve_project_scenario` | Across or within current projects (409 on older projects) | **Requirements, description, and design settings only** — no results, overrides, or chat history. Starts unexecuted, using the destination project's `{{variables}}` (ideal for templated scenarios on new data). Works even before the destination has data. |
| `clone_carve_project_scenario` | Same project only | Independent snapshot keeping **existing results, overrides, and chat history**. |

### Before copying, ask

Unless the user already specified these, stop and ask in plain language first:

1. **Results vs. fresh requirements** (same project only): keep existing results (`clone_carve_project_scenario`) or copy just the requirements for a fresh run (`copy_carve_project_scenario`)?
2. **Which scenario** (when the source project has multiple): list options by name via `list_carve_project_scenarios`.
3. **Name:** what to call the copy (defaults to the original name; must be unique in the destination or returns 409).
4. **Analysis card layout** (`copy_carve_project_scenario`): whether to set `include_layout: true`. Only card types and positions are copied (no old titles or numbers); cards populate after the first run, and any card whose required column is missing on the new data (e.g. state/zip for a map) shows an error card.
5. **Data sources** (if the destination has no account data yet): offer to copy `source_data_sources` returned by `copy_carve_project_scenario` or upload new files (see [project-data.md](project-data.md)).

### After copying requirements

Call `get_carve_session` right after `copy_carve_project_scenario` and share the Carve agent's opening recap — it lists the copied requirements, asks for any `{{variables}}` missing values in the destination project, and asks whether to run.
