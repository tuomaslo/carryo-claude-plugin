# Connect Carryo

A Carryo skill can help prepare HTML before the user connects an account. Publishing requires access to the hosted Carryo connector. A visible plugin card alone does not confirm access.

## Check the connection

- In Claude desktop, web chat or Cowork, look under **Manage → Connectors** for Carryo. If the workspace restricts connectors, explain that an owner controls availability. Each member signs in with their own account.
- In Claude Code, look for Carryo in the MCP connection panel.
- If Carryo shows **Connect**, the user can sign in through the browser. If it shows **Connected**, first check that the conversation can use Carryo. A new conversation can help if access changed during the task. Avoid creating a duplicate connector.
- For authentication prompts, Carryo supports automatic OAuth client registration. Keep credentials out of chat and HTML.

## Verify the stage that failed

- **Discovery:** Search for Carryo or the requested operation and inspect the returned tools. An empty result means the tool is unavailable to this conversation; it does not establish whether the cause is setup, permissions, or authentication. Avoid repeatedly searching the same unsuccessful exact alias.
- **Authentication:** For an explicit connection check, invoke the discovered `account.check_publishing` tool with `{}`. A successful result verifies this read-only call. An authentication error requires reconnecting through the client's connector settings.
- **Approval:** A pending tool request may be waiting for Claude's approval UI. Ask the user to review the request there. A cancelled or rejected call does not establish an authentication failure or prove the user intentionally rejected it. Preserve the user's approval settings.
- **Publication:** A working read-only check does not prove publishing works. Require a successful publish result and its returned URL. Reconcile any uncertain previous write with list/read before retrying.

Continue preparing HTML locally while connection setup is pending. Do not replace the requested Carryo destination, claim a page is live, or repeat an already-answered public-versus-private question because connection setup interrupted the task.
