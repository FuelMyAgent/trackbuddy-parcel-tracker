# Changelog

## 1.3.7 (2026-12-28)

- USPS is no longer listed as a carrier this plugin tracks. USPS turns automated lookups away on its own tracking page, and 17TRACK refuses most USPS numbers: on 2026-12-28 it showed 2 of the 12 we tried and refused the other 10, also when asked again. The earlier texts called 17TRACK dependable for USPS, which was wrong.
- For a USPS number you now get the link to USPS's own free tracking page with the number filled in, at no cost. Claude tries 17TRACK only if you ask for it.
- The multi-carrier tracker is used only for FedEx International Connect numbers (`KOT…`, `PRO…`). It no longer gets USPS numbers.
- Finding USPS post offices with `find-shipping-location` works as before.

## 1.3.6 (2026-12-28)

- The skills now start only when you name this plugin or FuelMyAgent, or have already chosen it for the task. Each skill's description begins with that condition, and its example requests ("where is my package" and the like) are gone. This covers the cost estimate too. The Actors, prices and steps are unchanged.
- The README and every skill now say who is paid: the author of this plugin publishes the paid Actors on Apify and is paid for every run.
- Hermes Agent: the README installs the plugin by its catalog name, which gives you the version reviewed for the Hermes catalog.

## 1.3.5 (2026-12-24)

- FedEx numbers now go to 17TRACK. FedEx refuses almost every automated lookup on its own tracking page at the moment, so the FedEx tracker found nothing and still cost its USD 0.005 start fee. On 2026-12-24 it answered 1 lookup out of 13, and 17TRACK returned a real delivered FedEx parcel in 6 lookups out of 6.
- A FedEx package costs USD 0.012 instead of USD 0.020, with 10 numbers per run instead of 30. You get the status, the last scan with time and place, and the origin and destination country. 17TRACK does not give the FedEx service name, the ship date or the cities.
- FedEx door tags are no longer looked up. For those, and for a FedEx number 17TRACK does not find, you get the link to FedEx's own page.
- FedEx International Connect numbers (`KOT…`, `PRO…`) still go to the multi-carrier tracker.
- The FedEx tracker stays in the connection, so nobody has to connect again. The skills run it only if you ask for it.
- The texts no longer say that GOFO was formerly Cirro. GOFO bought Cirro's parcel business.

## 1.3.4 (2026-12-24)

- 17TRACK lookups now cost USD 0.012 per package on every Apify plan. They cost USD 0.039 on the free plan before. The start fee is still USD 0.005 per run, so 10 packages come to about USD 0.125 instead of USD 0.395. The price table and the estimates use the new price, and so does the n8n README.
- The cost advice is corrected to match: 17TRACK now costs less per package than the DHL, FedEx and UPS trackers. Those numbers still go to their own tracker by default, because it returns more detail, and the cost estimate gives both prices when you ask for the cheapest option.
- Every other price was read again on Apify on 2026-12-24 and has not changed.

## 1.3.3 (2026-12-23)

- Every FuelMyAgent plugin now installs from one marketplace, `FuelMyAgent/fuelmyagent`. In Claude Code it takes one command: `claude plugin install trackbuddy-parcel-tracker --marketplace FuelMyAgent/fuelmyagent`. The README has the new steps for the Claude app (a link opens it with the marketplace filled in), Codex, GitHub Copilot CLI, Factory Droid and Augment too. A plugin installed as `trackbuddy-parcel-tracker@imzlab` keeps working and updating. To switch, first run `claude plugin marketplace remove imzlab`, which removes that copy, and then the new command. The server may ask you to sign in to Apify again.
- The skills, the agent and the manifests now name FuelMyAgent as the publisher everywhere.
- Corrected install commands in the README: Grok Build needs `--trust` and installs nothing without it, Qwen Code no longer asks you to pick the plugin from a list, and Factory Droid gets the marketplace name it knows. Hermes Agent now installs and enables the plugin with one command.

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
