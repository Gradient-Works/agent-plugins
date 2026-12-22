---
name: carve
displayName: Gradient Works Carve
description: Run Carve scenarios end to end through the Gradient Works MCP tools. Create or duplicate projects, manage project rules, memory, and variables, configure account-sheet columns, edit or revert account-sheet cells, copy or run scenarios, send instructions to the Carve agent, build analysis cards, explain results, override rows, leave feedback on scenarios and accounts, and deploy to CRM. Use whenever the user asks to carve a book, build a territory or allocation scenario, create cards for a scenario, manage Carve project settings or account-sheet data, or understand why accounts were assigned the way they were.
---

# Carve

Carve applies allocation rules the user describes in plain language: splitting a book across reps, drawing territories, defining segments, or any similar way of dividing accounts up. You drive it through the `gradient-works-*` MCP tools; the actual work is done by the **Carve agent**, a separate agent you talk to by sending messages into a scenario.

## Vocabulary

| Term | Meaning |
|---|---|
| **Project** | The container. Owns the data, project-wide settings, and one or more scenarios. |
| **Data source** | Something attached to a project that supplies rows. Through the MCP tools, upload a CSV or Excel file, export a market map, or, when creating a project, copy sources from other projects the user can view. Salesforce reports and HubSpot lists can only be configured in the Gradient Works web app. |
| **Account sheet** | The table scenarios read from, and where results are written back as columns. A project's primary data source *is* the account sheet, so a single source on its own is enough. Additional sources supply extra columns only once their join columns are configured in the web app. Column settings (types, roles, editability, picklists) and cell edits are managed over MCP. |
| **Rules** | Project-wide guardrails in markdown set by the project owner or an account admin (e.g. "never split parent/child accounts"). The Carve agent follows them in every scenario, ahead of memory, scenario requirements, and chat. |
| **Memory** | Project-wide notes in markdown about the data and business context (e.g. what a column means or how regions map). The Carve agent reads it in every scenario and adds to it as it learns in chat. |
| **Variables** | Reusable named values shared across a project, referenced in scenario requirements as `{{name}}` (e.g. `{{max accounts}}`, `{{west rep}}`). Updating a variable changes the value used on future runs without rewriting every scenario. |
| **Scenario** | One set of allocation requirements to apply, e.g. "split the enterprise book across these five reps by region, keep existing relationships intact." Also covers building new territories, segments, and similar. |
| **Carve agent** | The agent that gathers requirements and executes the scenario. |
| **Turn** | One message to the Carve agent plus its response. |
| **Carve** | One execution of a scenario against the account sheet. |
| **Card** | A visual summary of a completed scenario, shown in the Gradient Works web app. |
| **Artifacts** | The Python script the Carve agent generated for a run, i.e. the record of how it decided. |

**The user is non-technical.** They are business-oriented and do not read code. Never surface code, function names, file paths, SQL, tool names, HTTP status codes, or internal identifiers and mechanics (such as column IDs, `gw_row_number`, `identifier_type`, `quote_id`, or `asset://` URIs) to them. Handle internal choices yourself without asking the user about them.

## References

- [Setup: project and data sources](references/project-data.md)
- [Account sheet: columns and cell edits](references/account-sheet.md)
- [Project settings: rules, memory, and variables](references/project-settings.md)
- [Running and copying scenarios](references/scenarios.md)
- [Reading results, explaining how a carve was decided, and overrides](references/results.md)
- [Cards](references/cards.md)
- [Scenario feedback](references/feedback.md)
- [Deploying to CRM](references/deployment.md)

## Confirm before

- Proceeding with a credit charge after a credit preview (show the credit cost and remaining balance first)
- Replacing an existing primary data source
- Overwriting or clearing project rules or memory
- Deleting a project variable (permanent; existing `{{name}}` references stay as text)
- Running a carve
- Saving a card
- Deleting a feedback comment (permanent, cannot be undone)
- Deploying to CRM
- Downloading a file to a specific location
- Removing a data source (permanent, cannot be undone)
- Resetting a scenario's account sheet (makes that scenario's existing results inaccessible)
