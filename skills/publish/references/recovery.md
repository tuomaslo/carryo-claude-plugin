# Recovery

Use the actual tool error or structured result to select the next step. Keep the user's chosen content, target, and access level intact.

| Result | Next step |
| --- | --- |
| Missing tool or authentication required | Follow [connection troubleshooting](connection.md) for the current client. Desktop, web chat, and Cowork use connector settings; `/mcp` applies only to the Claude Code terminal. Continue local preparation while setup is pending. |
| Invalid or inaccessible `linkId` | Find the site through `website.list` in the selected scope. Do not guess IDs or edit a similarly named site. |
| `expectedVersionNumber` conflict | Read the latest site, reconcile the requested change, and retry only after resolving the conflict. Clarify if another edit changes the user's intended outcome. |
| Invalid HTML, image path, or source URL | Fix the reported issue. For an inaccessible required image, obtain a usable source URL or an agreed alternative. |
| `requires_adaptation` with `publicationPerformed: false` | Read the returned guidance, make the specified adaptation within the user's requested behavior, and retry at most twice. Each retry must change the relevant input. If still unsuccessful, explain the remaining issue. |
| `requires_entitlement` | Explain that the requested capability is unavailable for the selected account/site and offer an appropriate alternative. Do not change the requested behavior or promote a purchase automatically. |
| `unsupported` or `unavailable` | Explain the returned limitation. Retain the prepared HTML and give a management link only if one was returned or already known. |
| Creation or edit allowance reached | Report the limit and a known Carryo management location. Do not create drafts or replacement websites, switch teams, or unpublish other sites to bypass it. |
| Timeout or connection loss during a write | The result is uncertain. Use list/read to check whether the site or revision already exists. Retry only after establishing that it did not complete; otherwise report the uncertainty. |

Success needs an actual successful tool result for the requested operation. A response with `publicationPerformed: false` is not a successful save or publish, even if the MCP transport itself succeeded. A draft is private even when a later content edit returns a URL; use its management location until publication is confirmed.
