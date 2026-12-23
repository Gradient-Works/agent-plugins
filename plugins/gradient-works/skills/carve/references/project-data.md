# Setup: project and data sources

Before a scenario can run, the project needs data.

## Creating or choosing a project

Ask whether this goes in an existing project (`list_carve_projects`) or a new one.

| User wants | Tool | What the new project has |
|---|---|---|
| An empty project | `create_carve_project` with only `name` | Nothing yet. |
| A fresh start that reuses some existing work | `create_carve_project` with any of the `source_*` fields below | Only what you select, with no carve results. |
| A full duplicate | `clone_carve_project` with `project_id` and `name` | Rules, memory, variables, data sources, scenarios, and **existing carve results**, in the same folder as the original. |

`create_carve_project` can copy these in the same call. Each is optional, and they can come from different projects the user can view:

- `source_project_id`: that project's rules, memory, and variables.
- `source_data_sources`: `primary_id` and/or `secondary_ids`, from `list_carve_project_data_sources`. Select at least one, and don't repeat an ID or use the same one in both fields. Only sources that have finished loading can be copied.
- `source_scenario`: **one** scenario's requirements, description, and design settings, without results, overrides, or chat history. Takes `project_id`, `scenario_id` (from `list_carve_project_scenarios`), and optional `include_layout`. See [scenarios.md](scenarios.md).

Copies stay independent of the originals. If anything can't be copied, no project is created.

**These copies only happen while creating the project.** No tool copies settings, data sources, or a scenario's requirements into a project that already exists, so settle every choice before calling `create_carve_project`.

`clone_carve_project` leaves out feedback threads, sharing and share links, CRM deploy history, and token usage. It is refused while one of the original's data sources is still refreshing, so wait for that to finish.

Both tools need current projects as sources (older projects are refused) and fail when the account has reached its project limit. Both may need [credit confirmation](#credit-confirmation).

### Starting from an existing project

Do not assume defaults. Unless the user already said, ask in plain language:

1. **Full duplicate or fresh start:** a full duplicate brings over everything, including **existing carve results**. A fresh start brings over only what they pick, with no old results (e.g. to run a templated scenario on new data).

For a fresh start, also ask:

2. **Settings:** whether to bring over the project's rules, memory, and variables.
3. **Data sources:** which to copy (list them by name), or whether to upload new files after the project is created. A scenario can be copied without data, but cannot run until the project has a primary source.
4. **Scenario:** whether to copy one scenario's requirements, and which one. If they want several, explain that only one can be copied this way; the others can be set up as new scenarios afterwards.

## Adding data sources

To add data to a project that already exists, upload a file:

1. Upload with `upload_asset` → `complete_asset_upload`.
   - **Excel:** ask which sheet before uploading (`sheet_index` is 0-based, default `0`, and cannot be changed after upload).
   - **Market map:** run `export_market_map_csv` first, then upload and attach that CSV.
2. Call `attach_carve_project_data_source` with the `asset://` URI as `source.id`.

The first data source attached becomes the primary source (the account sheet). One source is enough to run a scenario.

To reuse a source from another project here, get its file with `download_carve_project_data_source`, then upload and attach it as above.

## Credit confirmation

A **primary** source with more rows than the project's limit costs one credit per 10 extra rows, rounded up. This applies to `create_carve_project` (with a `primary_id`), `attach_carve_project_data_source`, and `replace_carve_project_data_source`. `clone_carve_project` keeps the original's account limit, so it costs credits when that limit is above what the plan includes. Secondary sources are free.

- Omit `quote_id` on the first call.
- If credits are needed, the tool returns `status: "confirmation_required"` with `quote_id` and `cost` (`credits_required`, `current_balance`, `remaining_balance`). Nothing has been created, changed, or charged yet.
- Show the credit cost and remaining balance and wait for explicit approval. Then repeat the **exact same call** with `quote_id` added. Ask again for every new quote.
- A quote lasts 15 minutes and works once. If a quote is refused, read the error. If the quote was already used, the operation already went through, so check for the result instead of repeating it. If it expired or no longer matches the request, call again without `quote_id` and show the new cost if one comes back.
- If the balance is too low or the account can't buy a higher limit, explain plainly rather than retrying.

## Bringing in extra columns

Adding a second data source, by upload or by copying it into a new project, does **not** merge its columns into the account sheet. Join columns must be configured in the web app first (no MCP tool does this):

1. Add the source.
2. Tell the user to configure the join in the Gradient Works web app.
3. Once confirmed, refresh the account sheet (below).

## Refreshing the account sheet

`attach_carve_project_data_source`, `replace_carve_project_data_source`, `remove_carve_project_data_source`, and configuring a join all leave the account sheet stale until refreshed:

- Call `get_carve_project_account_sheet_refresh_preview` first and show added, updated, or removed columns.
- Apply with `refresh_carve_project_account_sheet`.
- Existing scenarios keep the previous sheet version until reset with `reset_carve_project_scenario_account_sheet`. **Resetting makes existing results inaccessible** — always confirm first.

## Changing and removing sources

- `replace_carve_project_data_source` swaps a file (`asset://` URI) of the same type, keeping its name and primary/secondary role. Confirm before replacing the primary.
- `remove_carve_project_data_source` detaches a source **permanently** — confirm first. The primary source cannot be removed.

For column settings and editing cell values, see [account-sheet.md](account-sheet.md).
