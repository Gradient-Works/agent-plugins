# Setup: project and data sources

Before a scenario can run, the project needs data.

## Creating or choosing a project

Ask whether this goes in an existing project (`list_carve_projects`) or a new one (`create_carve_project`).

`create_carve_project` has three `mode` values:

| Mode | What it creates | When to use |
|---|---|---|
| `blank` (default) | Empty project. Omit `source_project_id`. | Starting from scratch. |
| `copy_settings` | Copies rules, memory, and variables from `source_project_id`, with no data sources or scenarios yet. | Reusing a project's setup while picking data sources and copying scenario requirements separately. |
| `copy_all` | Duplicates everything from `source_project_id`: rules, memory, variables, data sources, scenarios, and **existing carve results**. | Cloning a whole project with its current results intact. Keeps the original account limit and may require credit confirmation. |

Copying requires a current project (older projects return 409). If a source on the original project is still refreshing, `copy_all` returns 409 — wait for it to finish.

### Starting from an existing project

Do not assume defaults — present options in plain language and ask at each step:

1. **Full duplicate vs. fresh setup:** Be explicit about the difference — a full duplicate (`copy_all`) brings over all data, scenarios, and **existing carve results**, whereas starting from setup only (`copy_settings`) copies just rules, memory, and variables so the user can choose data sources and copy only scenario requirements (without old results, e.g. for templated scenarios using `{{variables}}` on new data). Ask which they want.
2. **Data sources (for `blank` or `copy_settings`):** Check `source_data_sources` (or `list_carve_project_data_sources`) and ask whether to copy primary/secondary sources from the parent project (list them by name), upload new file(s), or skip for now (scenarios can be copied before adding data, but cannot run until primary account data is attached and refreshed).
3. **Parent project scenarios (for `copy_settings`):** Check `list_carve_project_scenarios` on the parent project. If it has scenarios, ask whether to copy any of their requirements into the new project (no old results — see [scenarios.md](scenarios.md)) or start fresh.

## Adding data sources

Upload a new file or copy completed sources from another project the user can access.

### Uploading a file

1. Upload with `upload_asset` → `complete_asset_upload`.
   - **Excel:** ask which sheet before uploading (`sheet_index` is 0-based, default `0`, and cannot be changed after upload).
   - **Market map:** run `export_market_map_csv` first, then upload and attach that CSV.
2. Call `attach_carve_project_data_source` with the `asset://` URI as `source.id`.

The first data source attached becomes the primary source (the account sheet). One source is enough to run a scenario.

### Copying data sources from another project

Call `copy_carve_project_data_sources` with IDs from `source_data_sources` or `list_carve_project_data_sources`:

- `primary_data_source_id`: copies a completed source as the project's primary. **If the project already has a primary, this replaces it — confirm first.**
- `secondary_data_source_ids`: copies completed sources as secondaries (added to existing ones; free; allowed before adding a primary).
- Select at least one source; do not repeat an ID or put the same source in both fields. Copied sources stay independent of the original project.

## Credit confirmation

Credit checks apply to `create_carve_project` (`mode="copy_all"`) and adding/replacing a **primary** source (`attach_carve_project_data_source`, `replace_carve_project_data_source`, or `copy_carve_project_data_sources` with `primary_data_source_id`). Secondary sources are free.

- On MCP, always use `quote_id` — never pass `use_credits` (rejected with 422). Omit `quote_id` on the first call.
- If credits are needed, the tool returns `status: "confirmation_required"` with `quote_id` and `cost` (`credits_required`, `current_balance`, `remaining_balance`) without changing anything.
- Show the credit cost and remaining balance and wait for explicit approval. Then repeat the **exact same call** with `quote_id` (single-use, valid 15 minutes; ask again if a new quote returns).
- On insufficient credits (402 on create, 422 on data sources) or when the limit cannot be raised (credits disabled or a saved limit on an Unlimited plan, 422), explain plainly rather than retrying.

## Bringing in extra columns

Attaching or copying a second data source does **not** merge its columns into the account sheet. Join columns must be configured in the web app first (no MCP tool does this):

1. Attach or copy the source.
2. Tell the user to configure the join in the Gradient Works web app.
3. Once confirmed, refresh the account sheet (below).

## Refreshing the account sheet

`attach_carve_project_data_source`, `replace_carve_project_data_source`, `copy_carve_project_data_sources`, `remove_carve_project_data_source`, and configuring a join all leave the account sheet stale until refreshed:

- Call `get_carve_project_account_sheet_refresh_preview` first and show added, updated, or removed columns.
- Apply with `refresh_carve_project_account_sheet`.
- Existing scenarios keep the previous sheet version until reset with `reset_carve_project_scenario_account_sheet`. **Resetting makes existing results inaccessible** — always confirm first.

## Changing and removing sources

- `replace_carve_project_data_source` swaps a file (`asset://` URI) of the same type, keeping its name and primary/secondary role. Confirm before replacing the primary.
- `remove_carve_project_data_source` detaches a source **permanently** — confirm first. The primary source cannot be removed.

For column settings and editing cell values, see [account-sheet.md](account-sheet.md).
