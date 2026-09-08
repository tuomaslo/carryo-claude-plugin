# Connect Carryo

Installing the plugin supplies skills and a connector definition. Adding that connector to a Claude organization, signing in to Carryo, and enabling its tools for a conversation are separate steps. A visible plugin card or **Connected** label does not prove that a tool call succeeded.

## Claude desktop, web chat, and Cowork

1. Open the Carryo plugin's **Manage → Connectors** panel. The same connection can be managed under **Customize → Connectors**.
2. If Carryo says **Not added**, use the displayed setup action. On Team or Enterprise, an organization owner may need to choose **Add for your team**. This makes the connector available to organization members; members then connect their own accounts. Explain that scope before asking the user to approve an organization-wide addition.
3. If setup asks for authentication options, select **Always required** and **No client ID — register one automatically**. Carryo supports dynamic client registration; it does not currently advertise support for Anthropic's hosted client metadata. Leave custom headers and client secrets empty.
4. If it offers **Connect**, complete the Carryo sign-in flow. If it already says **Connected**, check conversation access before suggesting reconnection.
5. Open the conversation's **+ → Connectors** menu and check Carryo is enabled. If it was connected after the task started and tools still cannot be discovered, try a new conversation with Carryo enabled.

If no Carryo connector exists and the plugin cannot add it, the custom remote connector URL is `https://mcp.carryo.io/mcp`. Organization owners configure custom connectors under organization connector settings; individual accounts use **Customize → Connectors**. Use the existing matching connector when present. Do not create a duplicate as the first troubleshooting step.

Do not instruct these users to run `/mcp`, edit local MCP configuration, or launch a local Carryo server. The hosted connector is reached through Claude's cloud service.

## Claude Code terminal

Run `/mcp`, select Carryo, and complete browser authentication. Reload the plugin if Claude Code requests it after installation or an update.

## Verify the stage that failed

- **Discovery:** Search for Carryo or the requested operation and inspect the returned tools. An empty result means the tool is unavailable to this conversation; it does not establish whether the cause is setup, permissions, or authentication. Avoid repeatedly searching the same unsuccessful exact alias.
- **Authentication:** For an explicit connection check, invoke the discovered `account.check_publishing` tool with `{}`. A successful result verifies this read-only call. An authentication error requires reconnecting through the client's connector settings.
- **Approval:** A pending tool request may be waiting for Claude's approval UI. Ask the user to review the request there. A cancelled or rejected call does not establish an authentication failure or prove the user intentionally rejected it. Preserve the user's approval settings.
- **Publication:** A working read-only check does not prove publishing works. Require a successful publish result and its returned URL. Reconcile any uncertain previous write with list/read before retrying.

Continue preparing HTML locally while connection setup is pending. Do not replace the requested Carryo destination, claim a page is live, or repeat an already-answered public-versus-private question because connection setup interrupted the task.

Client setup reference: [Claude's custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).
