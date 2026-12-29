# MANGEL AI video API contract

GitHub Pages serves static files only. Deploy a backend separately; never put provider API keys in browser code.

## GET /api/me
Return the signed-in user's remaining free daily credits, e.g. `{"credits_remaining":3}`.

## POST /api/generate
Accept multipart form fields: `prompt`, `mode` (text/image), `ratio`, `quality`, `duration`, and optional `image` (required in image mode). On success return `{"video_url":"https://..."}`; on failure return JSON `{"error":"..."}` with an appropriate HTTP status.

## Security and free-tier rules
- Authenticate users and enforce daily credits on the server, not in browser storage.
- Keep API keys in server environment variables.
- Validate prompt length, image type/size, and returned video URLs.
- Add rate limits, abuse prevention, and content moderation.
- Use only a provider/model whose terms allow the planned free tier. Do not promise unlimited free generations without a genuinely free provider.
- GitHub Pages cannot host this API or run video models.
