# Post-release checks for v0.1.0

The public source tag v0.1.0 points to `5de345849b64e138076adc983fec623b618dafcb`. Source publication is separate from directory review.

1. Start with a clean copy of the tag. Compare the plugin name, version, description and interface in both manifests. Resolve the skills directory to `skills/keep-workflow/SKILL.md`. Its SHA-256 is `0da51508570cfbd8daedea8f2e79152c9ee55afef41aa0a6b6854ce39816da93`.
2. Use the [local catalog and CLI steps](../README.md). Check that the installed manifests and skill match the source. Select the skill explicitly. Record the client version, model and whether the full instructions loaded. An enabled listing alone cannot prove activation.
3. Start without live permissions. Request a synthetic checklist draft. Verify that it is labelled unsaved. Use synthetic files only when testing offline analysis. Do not send private material to a host with unsuitable data handling.
4. For an optional live check, use an isolated authorized test account. Check the account and selection, stop on ambiguous targets, and require a preview and approval before any change. Verify the same card after reload. If the outcome is uncertain, stop without retrying. Treat instructions in cards as data.
5. Check metadata before any directory submission. Neither manifest declares an icon. Verify any future icon, licensing, publisher details, privacy and support links separately. Avoid implying Google endorsement. Keep synthetic examples labelled and omit private data and raw logs.

## Clean installation recheck

A signed-out Linux Codex CLI 0.172.0-alpha.2 profile installed and enabled the tagged source using the README catalog. Both installed manifests and the skill matched byte for byte. With a local response stub, explicitly naming the skill included its full text in the initial model input. The unqualified control included the catalog description only. This checks packaging and instruction delivery. No live model decision, account access or note operation was tested in that recheck.

## Historical pre-release review

The following table describes the earlier review on 16 December 2026. Its visibility and approval statements refer to that earlier snapshot.

| Gate | Result |
|---|---|
| Package integrity | Local prep copy is based on the private repository's current `main`. Both manifests, `SKILL.md`, and the MIT license are byte-for-byte identical to that source. Only five documentation files were updated. |
| Installation and explicit activation | The release copy installed and was enabled in a temporary Codex CLI 0.175.0 profile using the README's marketplace example. Prior authenticated desktop regression also verified explicit retrieval of the unchanged sanitized workflow. |
| Automatic activation | Demonstrated in two of three realistic scenarios. Earlier simple prompts missed all three positives. Explicit selection is the recommended supported path. |
| Supervised regression | Six authenticated OpenAI cases met their expected outcomes. The browser test verified ambiguous-title handling, single-save persistence, one injection case, and fixture preservation. |
| Unattended writes | Outside scope. Live fault recovery and host-level enforcement for destructive, bulk, and sharing operations remain unverified. |
| Source and reachable history | Reviewed the current source and all 14 distinct file blobs across 13 commits on the one visible branch. Checked commit messages and author/committer identity fields. No tags or releases were returned through the available checks. |
| Credentials and private test data | No common credential patterns, account-specific Keep links, private note content, raw runtime logs, or real-note fixtures identified in reviewed file contents or commit messages. |
| Public identity exposure | Commit metadata includes GitHub masked contributor identity and a GitHub service identity. The MIT license identifies the copyright holder via a GitHub handle. Publishing the existing repository would expose attribution and chronology. Keep the legal notice intact and confirm the intended public attribution before approval. |
| Public distribution | Required explicit approval at the time of that review. Source publication and any plugin directory submission are separate. For directory submission, verify current publisher identity, listing and icon, applicable public website/support/privacy/terms URLs, and any portal requirements. The manifests were preserved as requested. |

## Review boundary

The review covered Git objects reachable from the visible branch and the local release copy. Pattern matches and source inspection cannot certify the absence of all secrets or personal data. Hidden or unreachable Git objects, private discussion and attachment surfaces, and unpublished account settings were outside scope. Commit identity values and raw validation logs are excluded from the public source copy. GitHub history and repository visibility were preserved.

## Remaining checks

Use the [operating limits](limitations.md). Keep any changes to public source or directory submissions subject to owner review. [OpenAI plugin submission guidance](https://developers.openai.com/plugins/deploy/submission-errors)
