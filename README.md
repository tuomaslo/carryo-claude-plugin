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

## Connect your Carryo account

Open Carryo in Claude and look under **Connectors**. Choose **Connect** and sign in to your own Carryo account. On a shared workspace, an owner may need to make Carryo available first. In Claude Code, use the Carryo entry in the MCP connection panel.

To check the connection, ask Claude to **check my Carryo publishing availability**. This reads your account limits without creating a website. If the check fails, see [connection troubleshooting](skills/publish/references/connection.md).

The plugin uses Carryo’s hosted service at [the Carryo MCP endpoint](https://mcp.carryo.io/mcp). Available features depend on your account and the website you choose.

## Access and data

When you ask to publish or save, Claude sends the complete HTML and any selected image sources to Carryo. Anyone with a public link can view the page. A private draft stays in your account until you publish it. You set passwords and custom domains in Carryo.

The connector can read and update sites you can access, inspect version history, take sites offline and send feedback you choose to share. Website form responses may contain names, email addresses and messages. Ask for counts when you only need totals.

## Support

[Documentation](https://carryo.io/docs) · [Support](https://carryo.io/support) · [Privacy](https://carryo.io/privacy) · [Terms](https://carryo.io/terms)
