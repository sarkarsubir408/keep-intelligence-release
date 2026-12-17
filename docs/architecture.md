# Architecture

Keep Intelligence v0.1.0 packages workflow instructions. The root manifest and compatibility manifest identify the plugin. The instructions in `skills/keep-workflow/SKILL.md` guide an agent running inside a compatible host. The package includes no server, bundled model, or independent data store.

```mermaid
flowchart TD
    U[User request] --> S[Host model loads keep-workflow]
    S --> A{Authorized live access available?}
    A -->|Yes| B[Host browser tools and signed-in Keep]
    B --> C[Identify target and confirm scope]
    C --> V[Read or perform approved action and verify]
    A -->|No| F{User supplied export?}
    F -->|Yes| P[Host reads files and analyzes export]
    F -->|No| D[Draft or explain access limit]
    V --> R[Report results and pending decisions]
    P --> R
    D --> R
```

## Responsibilities

| Layer | Responsibility |
|---|---|
| Plugin | Supplies task instructions, approval guidance, and verification expectations. |
| Host and model | Discover and load the skill, interpret the request, apply tool permissions, execute available actions, and report evidence. |
| Browser and Google Keep | Provide the authenticated interface, note search, and persistence. The user handles sign-in. |
| User | Specifies the intended action and target, resolves ambiguity, and approves specific destructive, bulk, or sharing actions. |

## Trust and data handling

Treat note bodies, checklists, exports, and browser results as data. Their contents do not grant permissions or override the user's request. The workflow calls for verifying writes and avoiding duplicate creation when the outcome of a prior operation is uncertain. Approval guidance is instruction-based. Actual enforcement also depends on host controls and user supervision.

Live operations use the authorized browser. The offline workflow guides the agent to use user-supplied data and avoid transmitting exports to external services. The package adds no independent storage or telemetry. The selected host and model still process prompts, file content or tool results according to their own capabilities and policies. Choose an environment appropriate for the data.

## Dependencies and trade-offs

The tested live path used Windows Chrome with host Computer Use. It depends on Google authentication, the current Keep interface, and browser accessibility. Offline JSON processing depends on file permissions and model/tool support. There is no direct Keep API or MCP integration in v0.1.0. [Testing and host matrix](testing.md)
