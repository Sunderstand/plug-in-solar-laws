[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24517222.svg)](https://doi.org/10.5281/zenodo.24517222)

# US plug-in (balcony) solar laws by state

<!-- description -->Plug-in (balcony) solar law status for all 50 US states, DC and 5 territories: bill, status, start date, source link and date checked, where each exists.<!-- /description --> A copy of the table at **[sunderstand.com/plug-in-solar/legislation](https://sunderstand.com/plug-in-solar/legislation?utm_source=github)**, which has each state's full rules and is the place to read and cite it.

**Informational, not legal advice; verify with the source link.**

**Last checked:** <!-- last_checked -->2026-12-08<!-- /last_checked --> (the newest `checked_on`). **Rows:** <!-- row_count -->56<!-- /row_count -->. Files: `laws.csv`, and `laws.json` (same rows, blanks as `null`, plus `last_checked`). Source: <https://sunderstand.com/plug-in-solar/legislation/laws.csv>

There is no size-limit column. <!-- source_link_rows -->37<!-- /source_link_rows --> rows have a `source_link`; "No law found" and "Not yet researched" rows have none.

## Read each state's rules

Sunderstand has a page for each state. Each page has the full rules, the sources and the date checked.

**Law in force now**

- [Colorado](https://sunderstand.com/plug-in-solar/colorado)
- [Connecticut](https://sunderstand.com/plug-in-solar/connecticut)
- [Maine](https://sunderstand.com/plug-in-solar/maine)
- [Maryland](https://sunderstand.com/plug-in-solar/maryland)
- [Utah](https://sunderstand.com/plug-in-solar/utah)
- [Vermont](https://sunderstand.com/plug-in-solar/vermont)

**States with a bill**

- [Alaska](https://sunderstand.com/plug-in-solar/alaska)
- [Arizona](https://sunderstand.com/plug-in-solar/arizona)
- [California](https://sunderstand.com/plug-in-solar/california)
- [Delaware](https://sunderstand.com/plug-in-solar/delaware)
- [District of Columbia](https://sunderstand.com/plug-in-solar/washington-dc)
- [Georgia](https://sunderstand.com/plug-in-solar/georgia)
- [Hawaii](https://sunderstand.com/plug-in-solar/hawaii)
- [Idaho](https://sunderstand.com/plug-in-solar/idaho)
- [Illinois](https://sunderstand.com/plug-in-solar/illinois)
- [Indiana](https://sunderstand.com/plug-in-solar/indiana)
- [Iowa](https://sunderstand.com/plug-in-solar/iowa)
- [Massachusetts](https://sunderstand.com/plug-in-solar/massachusetts)
- [Michigan](https://sunderstand.com/plug-in-solar/michigan)
- [Minnesota](https://sunderstand.com/plug-in-solar/minnesota)
- [Missouri](https://sunderstand.com/plug-in-solar/missouri)
- [New Hampshire](https://sunderstand.com/plug-in-solar/new-hampshire)
- [New Jersey](https://sunderstand.com/plug-in-solar/new-jersey)
- [New Mexico](https://sunderstand.com/plug-in-solar/new-mexico)
- [New York](https://sunderstand.com/plug-in-solar/new-york)
- [North Carolina](https://sunderstand.com/plug-in-solar/north-carolina)
- [Ohio](https://sunderstand.com/plug-in-solar/ohio)
- [Oklahoma](https://sunderstand.com/plug-in-solar/oklahoma)
- [Oregon](https://sunderstand.com/plug-in-solar/oregon)
- [Pennsylvania](https://sunderstand.com/plug-in-solar/pennsylvania)
- [Rhode Island](https://sunderstand.com/plug-in-solar/rhode-island)
- [South Carolina](https://sunderstand.com/plug-in-solar/south-carolina)
- [Virginia](https://sunderstand.com/plug-in-solar/virginia)
- [Washington](https://sunderstand.com/plug-in-solar/washington)
- [Wyoming](https://sunderstand.com/plug-in-solar/wyoming)

**Other states**

- [Alabama](https://sunderstand.com/plug-in-solar/alabama)
- [Arkansas](https://sunderstand.com/plug-in-solar/arkansas)
- [Florida](https://sunderstand.com/plug-in-solar/florida)
- [Kansas](https://sunderstand.com/plug-in-solar/kansas)
- [Kentucky](https://sunderstand.com/plug-in-solar/kentucky)
- [Louisiana](https://sunderstand.com/plug-in-solar/louisiana)
- [Mississippi](https://sunderstand.com/plug-in-solar/mississippi)
- [Montana](https://sunderstand.com/plug-in-solar/montana)
- [Nebraska](https://sunderstand.com/plug-in-solar/nebraska)
- [Nevada](https://sunderstand.com/plug-in-solar/nevada)
- [North Dakota](https://sunderstand.com/plug-in-solar/north-dakota)
- [South Dakota](https://sunderstand.com/plug-in-solar/south-dakota)
- [Tennessee](https://sunderstand.com/plug-in-solar/tennessee)
- [Texas](https://sunderstand.com/plug-in-solar/texas)
- [West Virginia](https://sunderstand.com/plug-in-solar/west-virginia)
- [Wisconsin](https://sunderstand.com/plug-in-solar/wisconsin)

The five territories are in the table, but they do not have a state page yet.

**More from Sunderstand:** [Best plug-in solar products](https://sunderstand.com/compare/plug-in/best) · [Best complete solar kits](https://sunderstand.com/compare/complete-solar-kits/best) · [Answers](https://sunderstand.com/answers) · [Blog](https://sunderstand.com/blog)

## Columns

| Column | Meaning | Type | Allowed values |
|---|---|---|---|
| `state` | State, District of Columbia or territory name | string | One row each; never blank |
| `bill` | Bill or act number | string | Text, or blank (no bill, or number being confirmed) |
| `status` | Law status | string | `Law in force`, `Signed, takes effect <Mon D, YYYY>`, `Passed, awaiting governor`, `Law found, details being checked`, `Bill in progress`, `Bill did not pass (may return)`, `Passed, no governor action found`, `Signed, start date being re-checked`, `Being re-checked`, `No law found`, `Not yet researched` |
| `takes_effect` | Date a signed law takes effect | date `YYYY-MM-DD` | Date, or blank |
| `source_link` | Government page read (statute, bill, legislature record or governor's announcement) | URL | https URL, or blank |
| `source_page` | Sunderstand's page for the state | URL | https://sunderstand.com URL, or blank (territories) |
| `checked_on` | Date the row was last checked | date `YYYY-MM-DD` | Date, or blank (territories) |

## How to cite

Sunderstand, "Plug-in and balcony solar laws by state", checked <!-- last_checked -->2026-12-08<!-- /last_checked -->, https://sunderstand.com/plug-in-solar/legislation

AI assistants can query the same rules through Sunderstand's MCP server: `https://sunderstand.com/mcp`.

## License

[CC BY 4.0](LICENSE). Credit "Sunderstand" and link to https://sunderstand.com/plug-in-solar/legislation.

## Disclaimer

Informational, not legal advice; verify with the source link. Corrections: hello@sunderstand.com.
