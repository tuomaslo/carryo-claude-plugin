# Carryo for Claude

Publish a website from Claude and get a shareable link. Start with an HTML file, a presentation, or a description of the page you want. Carryo hosts the page and lets you update it at the same URL.

For a client preview, save a private draft and set a password in Carryo before publishing. For a landing page, collect enquiries on eligible Pro and Team websites and ask Claude how many visitors responded.

## What you can do

| Try asking Claude | Skill |
| --- | --- |
| “Publish this HTML report and give me a public link.” | `/carryo:publish` |
| “Redesign this portfolio around my photography and check the mobile layout.” | `/carryo:design` |
| “Prepare a password-protected preview of this dashboard.” | `/carryo:password-protect` |
| “Build a workshop landing page with an email signup form.” | `/carryo:landing-page` |
| “Create a one-page website for my landscaping business.” | `/carryo:website` |
| “Turn this scope of work into a private proposal with PDF printing.” | `/carryo:proposal` |

## Install

### Claude desktop, web chat, and Cowork

Open the Carryo plugin in Claude after installing it from the directory or uploading the plugin ZIP.

1. Open **Carryo → Connectors** in the plugin's management panel.
2. If the connector says **Not added**, follow its setup action. On Team or Enterprise, an owner may need to select **Add for your team** to make it available to organization members.
3. If setup asks, choose sign-in and automatic OAuth client registration.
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

## Access and data

When you ask to publish or save, Claude sends the complete HTML and any selected image sources to Carryo. Anyone with a public link can view the page. A private draft stays in your account until you publish it. You set passwords and custom domains in Carryo.

The connector can read and update sites you can access, inspect version history, take sites offline and send feedback you choose to share. Website form responses may contain names, email addresses and messages. Ask for counts when you only need totals.

## Support

[Documentation](https://carryo.io/docs) · [Support](https://carryo.io/support) · [Privacy](https://carryo.io/privacy) · [Terms](https://carryo.io/terms)
