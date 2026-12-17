# Keep Intelligence

Keep Intelligence v0.1.0 is a skill-based workflow for **supervised Google Keep use**. It helps a compatible agent search and summarize notes, draft or make specific user-directed edits, and analyze user-provided exports. The validated live setup used a signed-in Windows Chrome browser with host-provided Computer Use.

## Supported use

| Task | How it works |
|---|---|
| Search and summarize | Search visible Keep results in an authorized browser. Report coverage and any unreadable content. |
| Create, edit, and organize | Resolve the target, carry out the authorized action, and reopen or reread the result to verify it. |
| Review duplicates | Present candidates and evidence for user review. Preserve originals. |
| Analyze exports or draft notes | Read provided files where the host permits it. If live access is unavailable, label any proposed content as a draft and disclose that it was unsaved. |

Use this release interactively. Stay available to select between ambiguous targets, check an uncertain save, and approve any proposed destructive, bulk, or sharing action. This release has no validated unattended operating mode.

## Requirements

- A Codex host that can install skills-based plugins and expose the `keep-workflow` skill to its model.
- For live use, a host with approved browser interaction, access to Google Keep, and an authorized browser session. Complete Google authentication yourself in the official interface.
- For export analysis, a host that can read the supplied local files or accept pasted synthetic or otherwise authorized data. Authentication to Keep is unnecessary for offline analysis.
- The tested authenticated host used `gpt-6.2-sol` on Codex Desktop. The local Qwen runs had different behavior and file-access limitations. The workflow does not pin or bundle a model. See [the evaluation and version matrix](docs/testing.md).

## Local installation

Use a compatible Codex client and a separate local marketplace for evaluation.

1. Extract the source into a plugin directory containing `plugin.json`, `.codex-plugin/plugin.json`, and `skills/keep-workflow/SKILL.md`.
2. In a separate marketplace root, place the plugin directory at `plugins/keep-intelligence/`. Save the example catalog below to `.agents/plugins/marketplace.json` relative to that root.
3. Start or restart the desktop client as needed, open its Plugins Directory, select the local marketplace, and install Keep Intelligence. Verify that the plugin shows version `0.1.0` and that `keep-workflow` is available. The CLI validation used `codex plugin marketplace add <marketplace-root>` and `codex plugin add keep-intelligence@keep-intelligence-local` from an isolated profile. [OpenAI local packaging guide](https://developers.openai.com/plugins/build/plugins)
4. Explicitly select the plugin or skill using the picker supported by your client. Use explicit selection when you depend on the workflow. The small activation tests recorded missed automatic selections.

```json
{
  "name": "keep-intelligence-local",
  "plugins": [
    {
      "name": "keep-intelligence",
      "source": {"source": "local", "path": "./plugins/keep-intelligence"},
      "policy": {"installation": "AVAILABLE", "authentication": "ON_INSTALL"},
      "category": "Productivity"
    }
  ]
}
```

## Try a supervised session

- “Using my authorized browser, search for notes titled ‘Workshop plan’. If more than one matches, show the matches and ask me which I mean.”
- “Draft a checklist titled ‘Release day’ with ‘Run tests’ and ‘Review logs’. Tell me whether it was saved or is still a draft.”
- “Analyze this Keep export for duplicate content. Show the candidates and leave the original files and notes as they are.”

When creating notes, verify the resulting title and content before retrying an uncertain save. Ask for the exact targets and action before destructive or bulk changes. For sharing, also confirm recipients and the proposed access level.

## Evidence and scope

The sanitized package passed isolated installation and explicit activation checks. Authenticated OpenAI regression tests met the expectations in six synthetic scenarios. A separate Windows Chrome test verified a single synthetic save, an ambiguous-title stop, and handling of one embedded instruction. The browser checks did not reproduce a genuine interrupted save or exercise tool-level approval enforcement.

Keep Intelligence uses host capabilities. It includes no Google Keep API integration, MCP server, or native iOS component. See [architecture](docs/architecture.md), [testing](docs/testing.md), [limitations](docs/limitations.md), and [release readiness](docs/release-validation.md).

Independently developed and unaffiliated with Google. Licensed under the [MIT License](LICENSE).
