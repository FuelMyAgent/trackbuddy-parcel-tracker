# Changelog

## 1.3.2 (2026-12-17)

- The repository moved to the FuelMyAgent organization: https://github.com/FuelMyAgent/trackbuddy-parcel-tracker. GitHub redirects the old afzalbuilds address, so existing installs and clones keep working. The install commands in the README now use `FuelMyAgent/trackbuddy-parcel-tracker`. The marketplace name is unchanged, so the install id is still `trackbuddy-parcel-tracker@imzlab`.
- The author and contact in every manifest are now FuelMyAgent, info@fuelmyagent.com and https://fuelmyagent.com, and the privacy, terms and support links point to fuelmyagent.com.

## 1.3.1 (2026-12-16)

- The `find-shipping-location` skill now says that the location Actor is published by the plugin's author, who is paid per run, and that the carriers' own location finders are free.
- Before the first location search in a conversation, even a five-location one, the skill shows the estimated cost and waits for the user's yes. A request such as "post office near me" no longer starts a paid search on its own.

## 1.3.0 (2026-12-11)

- Added three trackers: Aramex, Aramex Australia and New Zealand (formerly Fastway), and Pakistani couriers (TCS, Leopards, M&P, Trax, Blue-Ex, PostEx, Call Courier, Pakistan Post, DEX and Speedaf).
- Added the `find-shipping-location` skill: USPS, UPS and FedEx counters, drop-off and pickup points near a US ZIP code, with hours and distance.
- Checked every Actor's inputs, limits and prices against its live Apify listing. UPS now returns the dated scan history, ship date, service and destination; Maersk takes 100 numbers per run on every plan; the multi-carrier tracker returns UPS status only, so UPS numbers always go to the UPS tracker.
- Skills now point at shared reference files with explicit relative paths.
- If the plugin was connected before this version, disconnect and reconnect the `package-tracking` server once so the new tools appear.

## 1.2.0 (2026-11-16)

- Packaged for OpenAI Codex, Gemini CLI, GitHub Copilot and OpenCode.
- Added n8n workflow templates for package tracking.

## 1.1.1 (2026-11-13)

- Lookup costs are quoted from the price table, not from a run's usage figures.
- Corrected the Hermes Agent sign-in steps.

## 1.1.0 (2026-11-13)

- Added Amazon Shipping, GOFO, SPX Express and Maersk container trackers.
- Packaged for Grok and Hermes Agent.

## 1.0.1 (2026-11-06)

- Version bump for a fresh directory check.

## 1.0.0 (2026-11-04)

- First release: DHL, FedEx, UPS, USPS and 17TRACK tracking.
