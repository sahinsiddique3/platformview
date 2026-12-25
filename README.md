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

## Maintainer and contributions

PlatformView is maintained by Sahin Siddique. Contributions, bug reports and improvements to the live departure experience are welcome through GitHub issues and pull requests.

## License and third-party data

The original project code and documentation owned by Sahin Siddique are available under the [MIT License](LICENSE). The license does not grant rights to third-party transport data, brands, trademarks, fonts, or external services.

- **Transport for London (TfL):** Powered by TfL Open Data. See the [Transport Data Service terms](https://tfl.gov.uk/corporate/terms-and-conditions/transport-data-service).
- **National Rail:** Live rail data is supplied through third-party National Rail-compatible departure APIs (Huxley and davwheat). See [National Rail's developer information](https://www.nationalrail.co.uk/developers/) and [data feed terms](https://opendata.nationalrail.co.uk/terms). Third-party data and service terms continue to apply.
- **Fonts:** Google Fonts are loaded remotely (Share Tech Mono and Oswald) under their respective licenses.
- Station names, codes, live data and third-party branding remain subject to their respective rights and terms. PlatformView is an independent project, not an official TfL or National Rail service.

Live data availability and accuracy depend on external providers. Verify travel details with the relevant transport operator.
