---
name: design
description: Design or redesign a polished, responsive website for Carryo. Use when the user asks for visual direction, a designed landing page, or a more professional layout for an existing page.
---

# Design a polished website

Use the request in `$ARGUMENTS` or the current conversation. For Carryo operations, follow the [publishing workflow](${CLAUDE_PLUGIN_ROOT}/skills/publish/SKILL.md) for connection, access, team selection and result verification.

1. Identify who the page serves, what they came to do, and what they should notice first. Use the user's existing brand, copy and assets to pick one visual direction. A local studio might use a restrained editorial layout with a real project photo. A software page might show the product doing its job in the first screen.
2. Give the first screen a specific headline, one clear action, and a visual or concrete detail that helps explain the offer. Use a short type scale, a restrained palette with a deliberate accent, and consistent spacing. Start with an open layout. Put content in a card only when the boundary helps visitors compare items or recognize a distinct object. Cut filler copy, ornamental badges, and repeated headings. Use photos, product imagery, or illustration when they clarify the page's subject. Use only evidence the user can substantiate for testimonials, logos, and claims.
3. Build a complete HTML page with semantic elements and inline CSS and scripts for Carryo. Preserve the working links, forms, and other functionality of an existing page. Use real buttons and links, visible focus, readable contrast and labels, alt text where it conveys meaning, and motion that respects reduced-motion preferences. Make the narrow layout flow naturally and let visitors zoom.
4. If rendering is available, review at phone and desktop widths and try the primary action, navigation, and keyboard focus. Fix the biggest issue first, such as a buried action, a confusing hierarchy, or a layout that overflows. If rendering is unavailable, review the HTML and describe which visual or interaction checks remain.

Deliver the redesigned HTML or a preview as requested. For a requested update to an existing Carryo website, use `website.read` and `website.edit` with the same `linkId` to preserve its URL. Keep its access settings by leaving `sharingMode` unset. Publish a new page only when the user asks to publish.
