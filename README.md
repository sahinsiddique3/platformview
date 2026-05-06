# PlatformView for Antigravity

This is the original single-file UK live departures board, wrapped as a tiny local project so Google Antigravity can open, run, inspect, and edit it cleanly.

## Run

```bash
npm start
```

Then open:

```text
http://127.0.0.1:3000
```

No packages need to be installed. The server uses Node's built-in modules and serves `index.html`.

On Windows PowerShell, if `npm start` is blocked by script execution policy, use:

```powershell
npm.cmd start
```

## Notes

- Live transport data is fetched directly in the browser from TfL and National Rail-compatible public endpoints.
- If a data source blocks or changes, the app will still load but may show a connection or no-departures message.
- The main app code is in `index.html`.
