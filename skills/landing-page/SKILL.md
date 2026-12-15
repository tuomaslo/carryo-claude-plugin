---
name: landing-page
description: Build a Carryo landing page with a working contact, enquiry, signup, or lead form. Use when the user wants visitors to submit responses through the website.
---

# Build a landing page with a form

Use the request in `$ARGUMENTS` or the current conversation. For Carryo operations, follow the [publishing workflow](${CLAUDE_PLUGIN_ROOT}/skills/publish/SKILL.md) for connection, access, team selection and result verification.

Give the page one job. Explain the offer and what happens after someone submits, then use a clear action that leads to the form. Ask only for fields needed to follow up. Use visible labels, native validation, and an accessible status message for custom submission flows. Keep payment details, passwords, and sensitive personal records out of the form. Carryo's native form can collect signup interest. Preserve the user's existing form integration when it is responsible for a mailing list or another downstream workflow.

For static HTML, use a stable `data-carryo-form` key, named fields, and a real submit button. Let Carryo handle submission and status. Leave out placeholder endpoints and submit handlers that intercept the event.

```html
<form data-carryo-form="enquiry">
  <label>Work email <input name="email" type="email" autocomplete="email" required></label>
  <label>Your enquiry <textarea name="message" required></textarea></label>
  <button type="submit">Send enquiry</button>
</form>
```

For a custom JavaScript form, pass the matching `forms` definitions to the Carryo tool and await `window.CarryoForms.submit(key, values)`. Keep entered data on failure and show success only after acceptance. Preserve form keys and field names when editing. Leave visitor acknowledgement emails off unless requested.

- For a new Personal site that should collect live responses, check `account.check_publishing` and its `capabilities.canCollectFormResponses`. For a requested Team site, resolve its `workspaceId` via `team.list` and use the website's actual collection outcome. Native collection is available on eligible Pro and active Team websites.
- Use `website.publish` for authorized public publication, `website.save_draft` for private review, and `website.read` with `website.edit` when revising an existing page. Private drafts do not collect responses. If native collection is unavailable, offer an inactive draft or the user's existing external form. Preserve the requested form until the user chooses.
- For `requires_adaptation`, correct the reported problem and retry with changed input at most twice. If `publicationPerformed` is false, report that publication did not happen. Report native collection as active only when the form's returned state is `active`. For a live site, give the returned visitor link and explain that the owner can view responses in Carryo or request counts with `website.read_form_responses`. If end-to-end testing is authorized, verify receipt of a clearly labeled test response.
