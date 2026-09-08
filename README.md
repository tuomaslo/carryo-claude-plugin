# Carryo for Claude

Publish what you create as a live website with a shareable link. Use Carryo for HTML pages, presentations, proposals, reports, dashboards, portfolios, and small-business websites. Keep editing the same website without changing its URL.

## Install

### Claude desktop, web chat, and Cowork

Install Carryo through **Customize → Plugins**, or upload the plugin ZIP there. Then:

1. Open **Carryo → Connectors** in the plugin's management panel.
2. If the connector says **Not added**, follow its setup action. On Team or Enterprise, an owner may need to select **Add for your team** to make it available to organization members.
3. If setup asks, choose authentication **Always required** and OAuth client **No client ID — register one automatically**. No custom headers or client secrets are needed.
4. Select **Connect** and sign in to your Carryo account. Each member connects their own account.
5. Check that Carryo is enabled under the conversation's **+ → Connectors** menu. If an existing task still cannot find the tools after setup, start a new conversation with Carryo enabled.

To verify the connection, ask: **"Use Carryo to check my publishing availability."** Approve the tool request if Claude asks. A successful account check verifies that read-only operation; publishing needs its own successful result.

`/mcp` is a Claude Code terminal command, not a desktop or Cowork connection command. See [connection troubleshooting](skills/publish/references/connection.md) if setup is incomplete.

### Claude Code terminal

Run:

```text
/plugin marketplace add tuomaslo/carryo-claude-plugin
/plugin install carryo@carryo-plugins
```

Run `/reload-plugins` if the install summary asks you to. Then run `/mcp`, select Carryo, and sign in through your browser when authentication is requested.

The plugin connects to `https://mcp.carryo.io/mcp`. A Carryo account and internet access are required. Account and website capabilities determine which operations are available.

## Ask naturally

The skills allow automatic selection when they match your request. You can also invoke them explicitly:

| Request | Command |
| --- | --- |
| "Publish this HTML report and give me a public link." | `/carryo:publish` |
| "Make a website for my landscaping business using these details." | `/carryo:website` |
| "Turn this scope of work into a private proposal page with PDF printing." | `/carryo:proposal` |
| "Update the headline on my Carryo site and keep the same link." | `/carryo:publish` |

The command accepts the rest of your request as arguments. Creating or previewing a page can stay local. Public publishing, private Carryo drafts, and changes to existing sites follow your requested access and destination.

## What is included

- Three skills for publishing, business websites, and customer proposals.
- An HTTP MCP connection with browser-based OAuth sign-in.
- A single-entry marketplace catalog for optional direct installation.

The backend remains hosted by Carryo. This package requires no local Carryo CLI, runtime dependencies, or API keys in configuration.

Carryo hosts complete HTML with optional imported images. It does not deploy backend applications or act as general file storage. Local images need a fetchable HTTP(S) source URL for import. Private drafts remain offline until you publish them in Carryo; password and custom-domain settings are managed there. Proposal PDF output uses your browser's print dialog.

## Local development

Clone the repository, open the checkout in a terminal, and load it directly:

```bash
git clone https://github.com/tuomaslo/carryo-claude-plugin.git
cd carryo-claude-plugin
claude --plugin-dir .
```

Run `/reload-plugins` after changing the plugin configuration. Keep shared publishing guidance under `skills/publish/`; the website and proposal skills reference it through the plugin installation directory.

## Validate changes

From the plugin directory:

```bash
claude plugin validate . --strict
```

Also test both natural-language selection and explicit commands, connect a test Carryo account, and verify draft/publish/edit behavior before releasing. Validation checks package structure; it does not prove OAuth or end-to-end publishing works. Bump the version in `.claude-plugin/plugin.json` for each release.

## Support

Learn more at [carryo.io](https://carryo.io). Report plugin problems through [GitHub issues](https://github.com/tuomaslo/carryo-claude-plugin/issues). Include the command or request and the error message; leave credentials and private website content out of public reports.
