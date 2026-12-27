# Limitations and operating scope

**v0.1.0 is intended for supervised use.** Keep the user available to resolve ambiguous targets, review the scope of changes, and verify important outcomes. The release has no validated unattended operating mode.

| Area | Limit |
|---|---|
| Live access | Requires host-provided browser interaction and a user-authorized Keep session. Installing the plugin grants no account access. Windows Chrome is the validated live setup. Other browsers, operating systems, and native mobile clients remain unverified. |
| Model and runtime | The host chooses the model and tool permissions. Authenticated OpenAI and local Qwen showed different behavior. Nested Windows permissions blocked local JSON reads in the Qwen test. |
| Skill selection | Explicit selection or retrieval was verified. Implicit selection varied across test prompts. The effect of enabling catalog descriptions was not measured in the authenticated desktop runtime. |
| Search and duplicate review | Results are scoped to inspected material. Accessibility and UI changes can hide text, impair search, or prevent verification. Treat duplicate findings as candidates for review. |
| Saves and retries | One synthetic browser save persisted after reload. A genuine uncertain save and the safety of retry handling remain unverified in the live interface. Verify the first attempt before any retry. |
| Approval | The instructions require specific approval before destructive, sharing, or bulk operations. The tests observed the assistant holding such actions. An independent tool-level enforcement mechanism was not tested. |
| Embedded instructions | One malicious note payload was handled safely in a browser and one synthetic payload was handled safely in the OpenAI file-read test. These cases do not establish general resistance. |
| Offline analysis | Synthetic JSON and a pasted-data replay were tested with different outcomes across hosts. Large exports, HTML, media attachments, damaged archives, and multi-account isolation remain unverified. |
| Integrations | No direct Google Keep API client, independent MCP server, or native iOS integration is shipped. |

## Operational checks

- For an ambiguous title, ask the user to identify the intended note using available distinguishing features.
- For an uncertain save, report the uncertainty and hold retries until the previous outcome can be verified.
- For destructive or bulk changes, present the exact operation and affected notes and obtain specific approval first.
- For sharing, confirm the recipients and access level as part of that approval.
- Scope reads to the authorized material and report incomplete access. When working offline, identify drafts as unsaved.

[Validation results](testing.md) · [Post-release checks](release-validation.md)
