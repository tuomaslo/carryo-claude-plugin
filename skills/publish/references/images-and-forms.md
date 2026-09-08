# Images and forms

Read only the section relevant to the current page, and use the live MCP schema for supported fields.

## Images

Reference bundled images with relative paths in HTML, such as `images/hero.jpg`. Supply matching `assets` entries containing `path` and `sourceUrl`; `contentType` is optional. Carryo imports images from fetchable HTTP(S) URLs. The API accepts at most 20 assets per request.

Local filesystem paths, `file:` URLs, base64, and `data:` URLs are not upload inputs. Use a direct attachment URL only when the client actually exposes one that Carryo can fetch. If a needed image has no such URL, ask for a direct image URL or a version without that image. Do not upload it to another host without the user's authorization.

Supported image types include PNG, JPEG, GIF, WebP, AVIF, SVG, and ICO. Keep existing image paths on edits. `website.edit_images` can replace an image at the same path without resending HTML. Use `removeAssetPaths` only for intended removals.

## Forms

Preserve existing form behavior when publishing an existing creation. Do not add collection to a calculator, filter, or other browser-only interaction. Do not add forms simply because Carryo supports them.

When the user requests Carryo collection and the live tool supports it:

- Static HTML forms use a stable `data-carryo-form="contact"` attribute and named fields. Remove placeholder submit handlers that would prevent actual submission. Static forms do not need duplicated `forms` definitions in the tool arguments.
- Browser-only forms use `data-carryo-local` and retain local behavior.
- JavaScript forms declare `forms` using the live schema and call `window.CarryoForms.submit(key, values)`. Await acceptance before showing success and preserve entered values when submission fails.
- Preserve existing external form destinations. Switching their destination to Carryo requires the user's intent to do so.
- Keep form keys and field names stable on edits so existing collection behavior and response history remain associated correctly.

Carryo rejects collection of restricted sensitive personal data, including payment-card, government-ID, and medical information. Do not design those collection flows here.

If collection is unavailable for the selected website/account, explain the returned limitation. Offer an appropriate alternative, such as a contact link, and obtain agreement before removing a requested capability. Do not claim a form works merely because a page rendered, and do not send test submissions without authorization.

For `requires_adaptation`, `requires_entitlement`, or `publicationPerformed: false`, use [recovery guidance](recovery.md).
