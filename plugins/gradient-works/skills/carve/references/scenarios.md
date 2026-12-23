# Running and copying scenarios

```
create_carve_project_scenario
        ↓
send_carve_message  ──►  get_carve_turn (every 30s)  ──►  status: completed
        ▲                                                        │
        └──────────  user revisions / answers  ◄─────────────────┘
```

**1. Create the scenario, then talk through the requirements.** Discuss what the user actually wants before sending anything. Then `send_carve_message` with the requirements.

**2. Poll `get_carve_turn` every 30 seconds.** Continue until the status is `completed`, `failed`, or `interrupted`. Do not send another message while a turn is `in_progress` (it is refused). Each message needs a fresh UUID `idempotency_key`. If the submission outcome is unknown because of a transport failure, retry with the same key. After a confirmed failed or interrupted turn, use a new key to retry.

**3. Confirm the restated requirements.** The agent restates what it understood. Present that restatement **verbatim**, without paraphrasing or summarizing, and ask whether it looks right and whether to run. If the user has changes, send them back and repeat. If they approve, tell the agent to run.

**4. Handle open questions.** The agent may come back with decisions it cannot make alone. Put those questions to the user, get their answers, and send them back. Do not answer on the user's behalf unless they have told you to decide for them.

**5. Report the outcome.** When `status` is `completed`, `result.message` holds the agent's final reply. When `output_available` is true, results are ready, so offer to pull them via `get_carve_project_scenario_account_sheet`.

### Resuming an existing scenario

Call `get_carve_session` **first**, before sending anything. It returns current status, the requirements gathered so far, and the agent's latest message.

That is only the current state, though. If you need the earlier back-and-forth, call `get_carve_transcript` (defaults to 50 messages, capped at 200); each message carries a `turn_id` so it lines up with `get_carve_turn`. If you need prior results, pull the account sheet.

## Copying and cloning scenarios

| User wants | How | What comes over |
|---|---|---|
| A copy in the same project | `clone_carve_project_scenario` (ask what to call it) | An independent copy that keeps **existing results, overrides, and chat history**. |
| The same requirements in a **new** project, for a fresh run | `create_carve_project` with `source_scenario` (see [project-data.md](project-data.md)) | **Requirements, description, and design settings only.** It hasn't run, and its `{{variables}}` take the new project's values (ideal for templated scenarios on new data). |
| The same requirements without old results in a project that already exists | No copy tool does this. Create a scenario and send the original's requirements (from `get_carve_session`) with `send_carve_message`. | Only what you send. |

For a copy within the same project, ask whether they want to keep the existing results or start fresh from the requirements, unless they already said.

### Before copying into a new project, ask

Unless the user already specified these, ask in plain language first:

1. **Which scenario** (when the source project has several): list them by name via `list_carve_project_scenarios`. Only one can be copied per new project.
2. **Analysis card layout:** whether to copy it too (`include_layout: true`). The cards appear after the new scenario's first run.
3. **Settings and data:** what else the new project should start with. If the requirements use `{{variables}}`, offer to bring over that project's settings (`source_project_id`) so the variables come too.

The copied scenario keeps the original scenario's name; the new project uses the `name` you pass. To rename the scenario, use `rename_carve_project_scenario` afterwards.

### After copying into a new project

`create_carve_project` returns the copy's `scenario_id`. Call `get_carve_session` with it and share the Carve agent's opening message: it lists the copied requirements, asks for any `{{variables}}` that have no value, and offers to run. Make sure the project has a primary data source before running.
