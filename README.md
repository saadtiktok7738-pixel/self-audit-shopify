# self-audit-shopify (Shopify theme section)

Where do my photos show up?

A self-audit page: search with your own photo and see what is public.

This is the Shopify theme section version of that page. It shows the face search widget and ai and deepfake detector widget from FaceSeek, so visitors can try the check without leaving.

API reference for the hosted FaceSeek search I mention in the docs: https://www.faceseek.online/resources#api

## Get it running

- Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- Create a page and pick the `face-check` template.
- Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## The snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Notes

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

- Shopify may block third-party scripts on checkout pages; keep this on a normal page.
- Theme app extensions are the long-term route; this is the quick theme-section way.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

---
Written for a real page, kept deliberately small. MIT licensed.
