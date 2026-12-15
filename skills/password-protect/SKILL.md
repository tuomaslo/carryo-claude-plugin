---
name: password-protect
description: Share a password-protected Carryo website, HTML file, proposal, or client preview. Use when recipients should need a password to open the visitor link.
---

# Share a password-protected website

Use the request in `$ARGUMENTS` or the current conversation. For Carryo operations, follow the [publishing workflow](${CLAUDE_PLUGIN_ROOT}/skills/publish/SKILL.md) for connection, access, team selection and result verification.

1. For a new page, prepare the requested content as a complete HTML document and call `website.save_draft` with `htmlContent` and a short `.html` `fileName`. If the user selected a Team workspace, resolve its `workspaceId` with `team.list` first. Keep the page a private draft until access is configured. Never publish it publicly as an intermediate step. If saving fails, report the failure before offering a next step.
2. Give the user the draft's `manageUrl`. In Carryo, they can choose **Set & publish** in the **Password** row, or **Set access & publish** from the private preview. For an existing link, locate the exact site with `website.list` if needed, then use its Carryo management page and choose **Add** or **Change** in the **Password** row. Keep the existing visitor URL. The user enters the password in Carryo. Keep it out of chat, HTML, and tool arguments.
3. After the user publishes with a password, have them copy the visitor link from Carryo and open it in a fresh private browser window to check that it asks for a password before showing the page. Recipients need the visitor link and the password, delivered separately. If sources such as shared documents or external form URLs need protection too, restrict those at their source.

Describe the draft as private and the publish step as pending until password-protected access is configured. The management link is for the owner.
