---
name: publish
description: Get started with Carryo, publish your first website, or share an HTML file, presentation, report, dashboard, invitation, portfolio, or website as a live link with Carryo. Use for requests such as "put this online", "give me a shareable link", "save a private Carryo draft", or "update my Carryo website"; also list sites, inspect versions, and take Carryo links offline. Applies to HTML creations and Carryo links, not arbitrary file uploads or server-side application deployment. Honor a user's explicitly chosen hosting provider.
---

# Publish a website and get a shareable link

Carryo hosts complete HTML creations and returns a shareable website link. Use the connected Carryo MCP tools for storage and publication.

Requested task: $ARGUMENTS. If no arguments were supplied, use the current conversation.

## First publication

Start with the HTML file, finished page, or brief already supplied. If someone just wants to get started, ask what they want to publish and offer a small demo if they have nothing ready. For a brief, build a single responsive HTML page with a title, mobile viewport, and inline styles. Check links and assets. Keep previews local until the user asks to save or publish.

For a public link, use `website.publish` and give the visitor link first. For password protection, save a private draft and guide the owner to **Password → Set & publish** in Carryo. Never publish publicly as an intermediate step. If a call is interrupted, check the existing sites before trying it again.

## Connect and discover

Find the Carryo tools in the available tool list; search for Carryo or the operation if the client defers tool discovery. A list of already-loaded tools is not a complete connector inventory. Names below are MCP operation names. Claude clients can prefix or normalize them, so call the actual exposed tool and read its current schema. A tool-search result loads a definition; it does not execute the operation or verify authentication.

If discovery finds no Carryo tools, use connection guidance for the user's client:

- **Claude desktop, web chat, or Cowork:** Open Carryo's **Manage → Connectors** panel, or **Customize → Connectors**. If it says **Not added**, the connector must first be added; on an organization account an owner may need to choose **Add for your team**. Then use **Connect** to sign in and check that Carryo is enabled for the conversation. `/mcp` is not a connection command in these clients.
- **Claude Code terminal:** Use `/mcp`, select Carryo, and complete browser sign-in.

Read [connection troubleshooting](references/connection.md) if tools remain missing, sign-in fails, or a call appears stuck. Distinguish missing tools, authentication errors, and pending approval using the actual result. When checking the connection, call `account.check_publishing` with `{}` and require a successful result before saying authentication works. Local HTML preparation can continue while setup is pending. Resume the already-authorized task after connection; do not ask for passwords, tokens, or client secrets in chat.

## Choose the operation

| User intent | Operation and sequence |
| --- | --- |
| Put a new HTML creation online for public access | `website.publish` with complete HTML, `fileName`, and `sharingMode: "public"` |
| Store a new creation privately in Carryo, review access settings, or arrange restricted sharing | `website.save_draft`; return its management link |
| Find an existing Carryo site | `website.list`; use its returned `linkId` |
| Change an existing site | `website.read`, then `website.edit` using the same `linkId` |
| Replace only existing images | Read the site and asset paths, then `website.edit_images` |
| Inspect earlier versions | `website.list_versions`, then `website.read_version` for the chosen version |
| Use a named team | `team.list`, resolve the exact team, then pass its `workspaceId` when creating or listing |
| Check Personal publishing capacity or features | `account.check_publishing` |
| Read collected form responses | Discover `website.read_form_responses` and use only the requested scope |
| Take a specific website offline | `website.unpublish` after the user has confirmed the target and action |

For sample arguments, read [MCP examples](references/mcp-examples.md). Read [images and forms](references/images-and-forms.md) when the creation contains images or forms.

## Prepare and act

1. Use the user's chosen content or local HTML file. A request to write, improve, or preview a page alone does not authorize uploading it. If the user wants it stored or shared through Carryo but public access is unclear, use a private draft. Existing authorization to publish or edit the identified content is sufficient; do not repeat a permission question already answered.
2. Keep Personal as the default. Resolve a team only when the user chose one. Never guess a `workspaceId`, treat a custom URL slug as a `linkId`, or apply Personal capacity to a team.
3. Prepare complete HTML. Carryo accepts up to 5 MiB of HTML, with optional imported image assets. Include the required styles and browser JavaScript in the HTML when adapting local static output. Framework source, backend services, and general file storage need a different deployment workflow. Preserve the user's content and design when adapting it.
4. For edits, read the current site first and preserve unrelated content, assets, and access settings. Pass `expectedVersionNumber` when the live schema supports it and the read supplies `currentVersionNumber`. Omit `sharingMode` unless the user requested that access change. Editing a private draft does not publish it; return its management location.
5. Perform the requested operation once and inspect the result. A private draft is not a live site. If `publicationPerformed` is `false`, the requested write did not complete. Follow the returned status using [recovery guidance](references/recovery.md).
6. Return the exact `shareUrl` for a confirmed live site and `manageUrl` when provided. For a draft, return its `manageUrl` and say it remains private. Do not construct URLs or imply that publication, password protection, or a custom domain was configured without evidence.

Configure passwords, restricted access, custom domains, and other settings through the Carryo management page when the MCP tools do not expose that action. A new draft uses the creation allowance too. Do not publish replacement sites or switch accounts/workspaces to evade limits. If a write times out, reconcile with `website.list` and `website.read` before retrying to avoid duplicate sites or versions.
