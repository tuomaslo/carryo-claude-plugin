---
name: website
description: Create a business's first one-page website with Carryo from its services, audience, location, and contact details. Use when someone wants a small-business homepage or service landing page with a shareable website link, including "make a website for my business". Keep preview-only requests local and honor a specified hosting provider. For publishing an already-built page, use the publish skill.
---

# Create a business website

Requested task: $ARGUMENTS. Use the current conversation when no arguments were supplied.

Create a homepage that tells visitors what the business offers and how to take the next step. Use known facts and supplied material; verify current public facts when useful. Ask only for missing information that materially affects the page. Do not invent testimonials, clients, certifications, prices, contact details, or opening hours.

Choose sections that fit this business: a direct headline, services, supported reasons to trust it, an about section, and practical contact information. Use a clear primary action, readable mobile layout, accessible HTML, a useful title and meta description, and descriptive image alt text. Add structured data only when its facts are supported.

Adapt the visual design to the business and the user's references. Use their branding when supplied. Do not add a contact form, tracker, or third-party service unless the task calls for it.

Before any Carryo operation, read and follow [the publishing workflow](${CLAUDE_PLUGIN_ROOT}/skills/publish/SKILL.md). It defines connection, team selection, supported HTML and images, access choices, and result verification. Read its image/form reference only when needed.

If the user asked only to create or preview a page, prepare it locally. If they asked for a public website, publish the finished HTML. If they asked for a private Carryo draft or sharing whose public access is unclear, save a draft. For an existing Carryo website, read and edit it while keeping the same link. Return the exact live or draft management link appropriate to the result.
