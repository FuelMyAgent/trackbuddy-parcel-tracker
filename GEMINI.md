# Package Tracker: DHL, FedEx, UPS & 17TRACK

This extension tracks parcels and Maersk containers, and finds USPS, UPS and FedEx locations near a US ZIP code, with FuelMyAgent's Actors on Apify. The full instructions live in the extension's skills. The extension brings the `package-tracking` MCP server, which gives each Actor its own tool; another connected Apify server that offers `call-actor` works too, as each skill's "How to start an Actor" section says. Activate the matching skill before you start any Actor:

- `track-package`: one or more tracking numbers from any carrier, including Aramex and Pakistani couriers (TCS, Leopards, Pakistan Post and others).
- `track-container`: Maersk container, bill of lading or booking numbers.
- `bulk-tracking-report`: a list or CSV of numbers, as an exceptions-first report.
- `delivery-exceptions`: late, failed, held or returned parcels and customer replies.
- `find-shipping-location`: USPS, UPS and FedEx counters and drop-off points near a US ZIP code.
- `tracking-cost-estimate`: the Apify cost of a batch before running it.

Every Actor run, through its own tool or `call-actor`, is a paid run on the user's own Apify account. Follow the skill's cost rules: estimate from the price table in its references, ask before large batches and before the first location search, and never quote a cost from a run's usage figures. Wait for each run to finish, account for every requested item, and never invent a result.

If the tracking tools are missing, the server is not signed in yet: ask the user to run `/mcp auth package-tracking` and approve Apify's sign-in page in the browser.

Commands: `/track-report`, `/track`. Subagent for unattended runs that leave a report on disk: `tracking-auditor`.
