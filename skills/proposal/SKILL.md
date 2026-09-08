---
name: proposal
description: Create a customer proposal, sales offer, pitch, or scope of work as a Carryo web page with a shareable link and Print / Save as PDF. Use for "turn this proposal into a website" or "make a shareable client proposal". Keep commercial terms factual and use a private draft when public sharing is unclear. Not for an email-only proposal or a standalone document with no web page requested.
---

# Create a customer proposal

Requested task: $ARGUMENTS. Use the current conversation when no arguments were supplied.

Use the supplied client and sender details, desired outcome, scope, deliverables, timeline, commercial terms, and next step. Use today's date unless the user specifies another. Ask only when a missing fact would make the proposal misleading; never invent prices, deadlines, commitments, or legal terms.

Create a concise HTML proposal with a readable single-column layout, clear typography, and appropriate spacing. Include only sections supported by the user's facts. Avoid interactions that hide essential proposal content from print.

Add a visible `Print / Save as PDF` button that invokes `window.print()` from a click. Print CSS should preserve content order, typography, and readable URLs, use sensible A4 and Letter margins, and avoid awkward page breaks. Hide screen-only controls when printing. Describe this as browser PDF printing; it does not create a downloadable PDF file automatically.

Keep the page responsive and accessible. Use the user's branding and design references when supplied. Do not add a signature service, payment flow, form, or tracker unless requested and supported.

Before any Carryo operation, read and follow [the publishing workflow](${CLAUDE_PLUGIN_ROOT}/skills/publish/SKILL.md). It defines connection, team selection, supported HTML and images, access choices, and result verification.

If the user asked only to write or preview the proposal, prepare it locally. Save to a private Carryo draft when the user wants it stored/shared there but public access is unclear, especially with commercial details. Publish when the user has requested public access to the identified content. For revisions, read and edit the existing Carryo page so its URL stays the same. Return its actual live link or private management link and mention the print button.
