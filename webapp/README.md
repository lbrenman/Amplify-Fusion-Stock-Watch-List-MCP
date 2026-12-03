# MCP Tool Console

A single-file web app (`index.html`) for calling the tools on any MCP server that speaks **Streamable HTTP**. You enter the server URL and API key in Settings, connect, pick a tool from the list, fill in a form generated from the tool's input schema, and run it.

No build step, no dependencies, no backend. It runs entirely in the browser.

## Features

- **Settings:** server URL, API key, auth header name and value prefix. Works with `Authorization: Bearer <key>` or custom headers like `x-api-key`.
- **Multiple saved servers:** switch between them from the chips at the top of Settings.
- **"Remember API key" toggle:** when it's off, the key lives only in memory for the current tab.
- **MCP handshake:** `initialize` → `notifications/initialized` → `tools/list` (follows `nextCursor` pagination) → `tools/call`.
- **Response formats:** reads both plain JSON and SSE (`text/event-stream`) responses, and carries `Mcp-Session-Id` and `MCP-Protocol-Version` on later calls.
- **Generated forms:** built from each tool's `inputSchema`.
  - string → text field
  - number / integer → number field
  - boolean → checkbox
  - enum → dropdown
  - array / object → JSON text box
  - Required fields are marked with `*`, and schema descriptions appear as hints.
- **"Edit arguments as JSON":** an override for when you want to send exact arguments.
- **Results view:**
  - **Result:** JSON text is pretty-printed, and the first array of objects is shown as a table (handy for the watchlist). Image results are rendered, and `structuredContent` is shown when present.
  - **Raw JSON:** the complete `tools/call` result.
  - **Log:** the last 60 JSON-RPC requests and responses with HTTP status.
  - **Copy:** copies the raw result (or the log, when that tab is open).
- **Run time and errors:** shows how long each call took, and marks `isError` results in red.
- **Layout:** mobile-friendly (44px tap targets, 16px inputs so iOS doesn't zoom), with automatic light and dark mode.

## Hosting

Serve `index.html` from anywhere that serves static files over HTTPS:

- GitHub Pages: commit it to a repo and enable Pages.
- Fly.io, Render, Netlify, or a Codespace forwarded port.
- Locally: `npx serve .` or `python3 -m http.server 8080`.

On iPhone, open the hosted URL in Safari and use **Share → Add to Home Screen** to get an app-like icon.

> Opening the file straight from the Files app won't work well. Browsers treat `file://` pages as having a `null` origin, and most servers reject that under CORS.

## CORS requirements (important)

The browser calls your MCP server directly, so the server (or the gateway in front of it) must allow cross-origin requests from wherever you host the page:

```
Access-Control-Allow-Origin: https://your-host.example        (or *)
Access-Control-Allow-Methods: POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Accept, Authorization, x-api-key, Mcp-Session-Id, MCP-Protocol-Version
Access-Control-Expose-Headers: Mcp-Session-Id
```

- If `Mcp-Session-Id` isn't in `Expose-Headers`, the page can't read the session ID. Stateless servers will still work; servers that require a session will fail after `initialize`.
- A blocked request shows as **"Network/CORS error"** in the result. The **Log** tab shows the last request that was sent.

## Usage

1. Tap **⚙︎ Settings** and fill in:
   - **Name:** for example, *Stock Watchlist*.
   - **MCP server URL:** the full endpoint.
   - **API key.**
   - **Auth header / Value prefix:** the default is `Authorization` + `Bearer ` (with the trailing space). For a custom key header, use `x-api-key` and an empty prefix.
2. Tap **Save**. The page connects and lists the tools.
3. Pick a tool, fill in its arguments, and tap **Run tool**.
4. Use **Reconnect** if the server restarts or the session expires.

## Security notes

- When "Remember API key" is on, keys are stored in this browser's `localStorage` for the page's origin. Anyone who can use that browser profile can read them. Turn the toggle off on shared devices.
- Keys are never put in the URL or sent anywhere except to the MCP server you configured.

## Limits

- Tools only. This page doesn't browse resources or prompts, and it doesn't handle server-initiated requests such as sampling or elicitation.
- No OAuth sign-in flow. Use an API key or a token you already have.
- Each tool call waits for the complete response. Progress notifications streamed before the final result are ignored, apart from showing up in the Log tab.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app: HTML, CSS and JavaScript |
| `README.md` | This file |
