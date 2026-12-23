# Account sheet: columns and cell edits

Every account-sheet column has configurable **settings** (data type, role, editability, and picklist rules), and cells in editable columns can be **edited or reverted** directly on the project's account sheet.

- **Account-sheet cell edits** modify the project's underlying input data.
- **Scenario overrides** (see [results.md](results.md)) override one scenario's *carve results* without touching the underlying data.

Every call takes `project_id` and requires a current project (older projects are refused). Always pass a column's `id` from `list_carve_project_account_sheet_columns` as `column_id` — never its display name.

## Which tool, when

| User wants to | Tool | Extra inputs |
|---|---|---|
| Inspect columns and settings | `list_carve_project_account_sheet_columns` | — |
| Update column settings | `update_carve_project_account_sheet_column` | `column_id`, fields to change |
| See allowed values for a picklist column | `get_carve_project_account_sheet_column_options` | `column_id` |
| See active manual cell edits | `list_carve_project_account_sheet_edits` | `column_id` (optional) |
| Edit or revert account-sheet cells | `edit_carve_project_account_sheet_cells` | `identifier_type`, `edits` |

## Column settings

With `update_carve_project_account_sheet_column`, only the fields you send change:

- `is_editable`: whether cells in the column can be edited or reverted (`null` leaves unchanged).
- `data_type`: `string`, `integer`, `number`, `currency`, `percent`, `date`, `boolean`, or `picklist` (`null` leaves unchanged).
- `role`: `account_id`, `account_name`, or `current_owner`. Setting a role moves it off any other column; `null` clears it.
- `picklist_settings`: for `picklist` columns only; **replaces all picklist settings** (omitting a field or passing `null` resets to default).
  - `source: null` uses the column's own values; `source: {data_source_id, column}` **replaces** them with values from an attached data source (use `list_carve_project_data_sources` and `get_carve_project_data_source` for valid IDs and `columns`).
  - `validation`: `"reject"` (default, refuses unlisted values) or `"none"` (allows any value).

## Editing and reverting cells

- **Non-editable columns:** Only columns with `is_editable: true` can be edited or reverted. If the user asks to edit or revert a column where `is_editable` is `false`, enable it directly with `update_carve_project_account_sheet_column` (`is_editable: true`) and make the edit — do not stop to ask.
- **Row targeting (internal only):** `edit_carve_project_account_sheet_cells` takes `identifier_type` (`"account_id"` default, or `"gw_row_number"`) and `edits` where `identifier` is **always a string**. Choose the targeting method silently:
  - Use `"account_id"` when `list_carve_project_account_sheet_columns` shows a column with `role: "account_id"` and it uniquely identifies the target rows.
  - Fall back to `"gw_row_number"` (1-based row number as a string, e.g. `"12"`) when no `account_id` role is set, IDs repeat, or a call fails because an ID matches no row or more than one.
  - Look up identifiers behind the scenes from `get_carve_project_scenario_account_sheet`, `download_carve_project_data_source` (if no scenario exists yet), or `list_carve_project_account_sheet_edits` (for existing edits).
  - **Never ask the user whether to use `account_id` or `gw_row_number`, or mention internal IDs/row numbers.** If an account name matches multiple rows, disambiguate using business details (owner, region, ARR).
- **Picklists:** Before editing a picklist with `validation: "reject"`, call `get_carve_project_account_sheet_column_options` to match allowed values. If the requested value isn't listed, show the options and ask how to proceed. If that call says the picklist's source can no longer be read, explain that and offer to pick another source. (`validation: "none"` accepts any value.)
- **Values and reverts:** `value` is **required** on every item. Pass a string to edit, or `null` / blank to **revert** to the original uploaded value (the response has `value: null` and the restored value in `original_value`, and the cell no longer appears in `list_carve_project_account_sheet_edits`). `original_value` is also null when the cell had no edit to revert or was blank when uploaded. Percent values like `"25%"` are stored as fractions (`"0.25"`); present them naturally to the user.
- **Atomic batches:** All edits in one call are validated before any are written; if any edit is invalid, none are saved.
