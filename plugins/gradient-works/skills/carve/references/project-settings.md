# Project settings: rules, memory, and variables

Rules, memory, and variables are project-level settings shared across every scenario in a project (precedence: **rules → memory → scenario requirements and chat**). Every call takes `project_id`; rules and variables require a current project (older projects are refused).

## Which tool, when

| User wants to | Tool | Extra inputs |
|---|---|---|
| Read project rules | `get_carve_project_rules` | — |
| Replace or clear project rules | `update_carve_project_rules` | `content` (markdown; empty clears all) |
| Read project memory | `get_carve_project_memory` | — |
| Replace or clear project memory | `update_carve_project_memory` | `content` (markdown; empty clears all) |
| See existing variables | `list_carve_project_variables` | — |
| Add a variable | `create_carve_project_variable` | `name`, `value` (optional) |
| Rename or change/clear a variable | `update_carve_project_variable` | `variable_id`, `name` and/or `value` |
| Delete a variable | `delete_carve_project_variable` | `variable_id` |

## Rules and memory

- Both `update_carve_project_rules` and `update_carve_project_memory` **replace the entire document** (including agent-saved memory notes; empty `content` clears all). Always read first, merge changes, and confirm before overwriting or clearing.
- Already-run scenarios keep their results; updates apply on future runs (rules) or turns (memory).
- Only the project owner or an account admin can change rules (via `update_carve_project_rules` or chat). Other editors are refused — explain plainly instead of retrying.

## Variables

Variables are referenced in scenario requirements as `{{name}}` (names ignore case and extra spaces, so `{{ Rep Name }}` matches `{{rep name}}`).

- List first (`list_carve_project_variables`) when you need `variable_id`.
- **Naming and values:** `name` cannot be blank and is unique within the project (ignoring case, trimmed/collapsed spaces). Neither `name` nor `value` can contain `{`, `}`, or `:`. Omitting `value`, or passing `null` / blank, leaves it unset.
- **Updating:** Only sent fields change. Renaming automatically rewrites `{{old name}}` across every scenario's requirements. Changing a value keeps past results intact; on re-run, the Carve agent asks whether to use the new value. Pass `value: null` or blank to clear; omit `name` to keep it (`name: null` is refused).
- **Per-scenario chat override:** In a scenario message, `{{name: value}}` applies to that scenario only, and the Carve agent asks whether to save it to the project too.
- **Deleting:** Permanent — confirm first. Past results stay intact, and requirements keep literal `{{name}}` (on re-run, the agent uses the prior run's value, or asks if never run).
